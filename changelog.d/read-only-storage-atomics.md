+++
category = "bug-fixes"
area = "naga"
+++

Reject atomics in read-only storage buffers, such as `var<storage, read> a: atomic<u32>`, as the WGSL specification requires. Declare the variable as `var<storage, read_write>` instead.
