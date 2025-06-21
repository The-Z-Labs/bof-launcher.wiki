# z-beac0n Implant architecture

[z-beac0n](https://github.com/The-Z-Labs/bof-launcher/tree/main/examples/implant) is an example of software implant written with [bof-launcher](https://github.com/The-Z-Labs/bof-launcher) library, conceptually it looks like this:

![z-beac0n-arch](https://github.com/user-attachments/assets/da2a7b68-a246-4a01-bcf1-f051caf702cc)

Software implants based on `bof-launcher` library are characterized by open and very flexible architecture that allows one for practically endless possibilities when building his implant. This is especially important during various adversary simulations engagements because:

- allows to precisely simulate given adversary: his tools and behavior,
- provides "species variety" which is a big advantage while evading detection measures.

That being said the `z-beac0n` implant is comprised of only two small components:

-  `BOF 0` an initial BOF file that will be launched right after implant starts. Provided [z-beac0n core](https://github.com/The-Z-Labs/bof-launcher/blob/main/bofs/src/z-beac0n-core.zig) BOF is a reference implementation of `BOF zero`;
- statically compiled [bof-launcher library](https://github.com/The-Z-Labs/bof-launcher/blob/main/bof-launcher/src/bof_launcher_api.h);

Every additional capability that is required is provided by additional BOFs that are managed by the `BOF0` using `bof-launcher` API. [Our BOF collection](https://github.com/The-Z-Labs/bof-launcher/tree/main/bofs) already contains number of high quality, ready to use BOFs.

# z-beac0n Implant files and artifacts

By default `z-beac0n` implant is compiled to stageless form:

![z-beac0n-stageless(1)](https://github.com/user-attachments/assets/fb65e421-8531-444b-9288-33218dbe1b6f)

It's components are available in `example/implant` directory:

- [shellcode.zig](https://github.com/The-Z-Labs/bof-launcher/blob/main/examples/implant/src/shellcode.zig) - initial code that will run and load additional parts of the implant,
- [main.zig](https://github.com/The-Z-Labs/bof-launcher/blob/main/examples/implant/src/main.zig) - ELF executable that will be loaded by the shellcode,
- [z-beac0n core BOF](https://github.com/The-Z-Labs/bof-launcher/blob/main/bofs/src/z-beac0n-core.zig) - `BOF 0` that will orchestrate implant's operations.

Building artifacts will be available in `zig-out/bin/` directory:

```
# ELF executable
z-beac0n_lin_x64

# PIC shellcode
z-beac0n_lin_x64.bin
``` 

It is possible to build the implant to a staged form, as conceptually shown below:

![z-beac0n-staged](https://github.com/user-attachments/assets/8daf6e8a-9d14-4a2d-8ff1-092021ac42fb)

