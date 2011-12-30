## Known Issues

### Timeout error on Mac OS X 10.7 (NTFS-3G 2010.10.2 or earlier)

`fuse_wait` is a tool distributed with NTFS-3G for Mac OS X. It executes a specified MacFUSE/OSXFUSE mount program with all of its arguments and displays an error message in case the mount operation fails. Because of a change in Mac OS X 10.7, `fuse_wait` displays a timeout error every time a NTFS volume is mounted.

A package containing a patched version of `fuse_wait` fixing this issue can be downloaded at https://github.com/bfleischer/fuse_wait/downloads. More information about the fix including manual installation instructions can be found at https://github.com/bfleischer/fuse_wait.

Note: This is an unofficial patch, that is intended as a workaround until a new official version of NTFS-3G is released.