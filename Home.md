# z-beac0n Implant architecture

[z-beac0n](https://github.com/The-Z-Labs/bof-launcher/tree/main/examples/implant) is an example of software implant written with [bof-launcher](https://github.com/The-Z-Labs/bof-launcher) library.

![z-beac0n-implant](https://github.com/user-attachments/assets/ed7e8782-08df-4bb9-8167-f887702d0106)


Software implants based on `bof-launcher` library are characterized by open and very flexible architecture that allows one for practically endless possibilities when building his implant. This is especially important during various adversary simulations engagements because:

- allows to precisely simulate given adversary: his tools and behavior,
- provides "species variety" which is a big advantage while evading detection measures.

That being said the `z-beac0n` implant is comprised of only two small components:

-  `BOF 0` an initial BOF file that will be launched right after implant starts. Provided [z-beac0n core](https://github.com/The-Z-Labs/bof-launcher/blob/main/bofs/src/z-beac0n-core.zig) BOF is a reference implementation of `BOF zero`;
- statically compiled [bof-launcher library](https://github.com/The-Z-Labs/bof-launcher/blob/main/bof-launcher/src/bof_launcher_api.h);

Every additional capability that is required is provided by additional BOFs that are managed by the `BOF0` using `bof-launcher` API.

