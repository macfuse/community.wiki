## Known Issues

### Timeout error on Mac OS X 10.7 (NTFS-3G 2010.10.2 or earlier)

Because of a change in Mac OS X 10.7, `fuse_wait` (a tool distributed with NTFS-3G) displays a "15 seconds" timeout error every time a NTFS volume is mounted. A package containing a patched version of `fuse_wait` addressing this issue can be downloaded at https://github.com/bfleischer/fuse_wait/downloads.

Note: This is an unofficial release, which is intended as a workaround until a new official version of NTFS-3G is released.