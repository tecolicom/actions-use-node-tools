## v1.2

- use only the major version of node for cache key

## v1.1

- use OS release (ID, VERSION_ID) and architecture instead of kernel
  information in the cache key hash, because hosted runners boot
  various kernels.  Existing caches are rebuilt once.
- show `uname -mrsv` output

## v1.0

- Initial release
