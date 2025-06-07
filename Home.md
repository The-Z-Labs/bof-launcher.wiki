# z-beac0n Implant architecture

[z-beac0n](https://github.com/The-Z-Labs/bof-launcher/tree/main/examples/implant) is an example of software implant written with [bof-launcher](https://github.com/The-Z-Labs/bof-launcher) library, conceptually it looks like that:

![z-beac0n-arch](https://github.com/user-attachments/assets/da2a7b68-a246-4a01-bcf1-f051caf702cc)

Software implants based on `bof-launcher` library are characterized by open and very flexible architecture that allows one for practically endless possibilities when building his implant. This is especially important during various adversary simulations engagements because:

- allows to precisely simulate given adversary: his tools and behavior,
- provides "species variety" which is a big advantage while evading detection measures.

That being said the `z-beac0n` implant is comprised of only two small components:

-  `BOF 0` an initial BOF file that will be launched right after implant starts. Provided [z-beac0n core](https://github.com/The-Z-Labs/bof-launcher/blob/main/bofs/src/z-beac0n-core.zig) BOF is a reference implementation of `BOF zero`;
- statically compiled [bof-launcher library](https://github.com/The-Z-Labs/bof-launcher/blob/main/bof-launcher/src/bof_launcher_api.h);

Every additional capability that is required is provided by additional BOFs that are managed by the `BOF0` using `bof-launcher` API.

`z-beac0n` in stageless form:

![z-beac0n-stageless-implant](https://github.com/user-attachments/assets/1b173816-b68b-4210-9ae1-23bf197b7dc2)
