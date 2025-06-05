# Implant architecture

![z-beac0n-arch](https://github.com/user-attachments/assets/29ce5604-3eca-41a2-85c2-cc93947f71e5)

Software implants based on `bof-launcher` library are characterized by open and very flexible architecture that allows one for practically endless possibilities when building his implant. This is especially important during various adversary simulations engagements because:

- allows to precisely simulate given adversary and his modus operandi,
- provides "species variety" which is a big advantage while evading detection measures.

That being said the `z-beac0n` implant is comprised of following components:

- [BOF 0](../../bofs/src/z-beac0n-core.zig) (also known as `BOF0`);
- statically compiled [bof-launcher library](../../bof-launcher/src/bof_launcher_api.h);
- arbitrary number of additional BOFs launched and managed by the z-beac0n core BOF.
