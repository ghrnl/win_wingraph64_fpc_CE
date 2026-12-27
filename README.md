# Wingraph 64-bit for fpc/DelphiCE 

This is a port of Stefan Berinde's Wingraph unit for fpc/Delphi7 (32 bit) to fpc/DelphiCE (64 bit).  
Original source is here: https://math.ubbcluj.ro/~sberinde/wingraph/

Target OS: Windows (32/64 bits).

The wingraph unit is especially handy for vector graphics but it has an OpenGL interface as well.

# Demo programs
Most original demo programs will run "as is" except demo.pas itself.
Console.pas also needs a change: in var str: shortstring: change that to string.

# Testing
I mainly relied on the demo programs.
Compilers:
- fpc 3.2.2
- Delphi CE 12 Athens, Delphi CE 13 Florence

Most demo programs (if not all) will also run in 32 bits with these units.

# Known limitations
Console.pas (DelphiCE): too much character spacing.

# Credits
To Stefan Berinde for his well-written wingraph unit.
