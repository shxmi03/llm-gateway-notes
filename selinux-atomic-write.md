# SELinux breaks atomic config writes (and how to fix it)

## Symptom

On an Oracle Linux host (SELinux enabled), my web UI's "atomic config write"
tests started failing — but only in CI/shard runs, not when I ran the single
test locally. The writer is supposed to do:

```python
tmp = write_temp_file(...)
os.replace(tmp, target)   # atomic swap
```

The tests expected `os.replace` to raise `OSError` when I monkey-patched it to
fail. It didn't raise. So the failure path was never exercised, and the tests
were effectively dead.

## Root cause

The writer decides between an *atomic* `os.replace` and an *in-place* write based
on whether the target has extended attributes:

```python
def _has_extended_attributes(path):
    try:
        return bool(os.listxattr(path))
    except OSError:
        return False
```

On SELinux, **every file carries `security.selinux`**. So `listxattr` is never
empty → the function always returns `True` → the writer **always takes the
in-place path** and never calls `os.replace`. The atomic-replace contract was
silently broken on every SELinux box.

## The fix

Only user/trusted xattrs (and POSIX ACLs) are actually discarded by an inode
swap. `security.*` is reapplied by the kernel, so it must not force in-place.

```python
def _has_extended_attributes(path):
    try:
        names = os.listxattr(path)
    except OSError as exc:
        if exc.errno in (errno.ENOSYS, errno.ENOTSUP):
            return False
        raise
    user_attrs = [
        n for n in names
        if n.startswith("user.")
        or n.startswith("trusted.")
        or n.startswith("system.posix_acl_")
    ]
    return bool(user_attrs)
```

Now `security.selinux` is ignored (atomic swap works again), while real
user xattrs and POSIX ACLs (`system.posix_acl_access`) still force in-place so
they're preserved.

## How I found it

```python
import os, tempfile, pathlib
d = pathlib.Path(tempfile.mkdtemp()); f = d / "x.txt"; f.write_bytes(b"hi")
print(os.listxattr(f))   # -> ['security.selinux']  on Oracle Linux
```

One line. Took longer to believe than to find.
