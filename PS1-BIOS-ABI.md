# PS1 BIOS - Advanced Binary Interface (ABI)

## Overview

This document is about the ABI (Advanced Binary Interface) and not the API (Advanced Programming Interface). This means it talks about registers and assembly language, and not about function signatures or high level function behaviors.

The PS1 BIOS is an undocumented private library used exclusively by Sony's PS1 Developer Libraries that shipped with the official Sony PS1 development kits. It was never exposed to game developers and so the API is largely ad-hoc and not meeting any rigorous standard typical of BIOS APIs today.

## The Call Table

Calls into BIOS libraries were done via trampolines provided by the developer libraries. The trampolines set up `$t1` with the value of the function, and then jumped to a fixed address in system memory, either `0xa0`, `0xb0`, or `0xc0`, which themselves were simply trampolines to the actual table-lookup functions:

```
0000A0:3C080000 lui          $t0,0x0000
0000A4:250805C4 addiu        $t0,$t0,0x5c4
0000A8:01000008 jr           $t0
0000AC:00000000 nop

0000B0:3C080000 lui          $t0,0x0000
0000B4:250805E0 addiu        $t0,$t0,0x5e0
0000B8:01000008 jr           $t0
0000BC:00000000 nop

0000C0:3C080000 lui          $t0,0x0000
0000C4:25080600 addiu        $t0,$t0,0x600
0000C8:01000008 jr           $t0
```

The lookup table functions:
```
0005C4:24080200 addiu        $t0,$zr,0x200  <-- table address is a fixed offset from entry point of this function
0005C8:00094880 sll          $t1,$t1,2      <-- $t1 = function ID provided by caller
0005CC:01094020 add          $t0,$t0,$t1
0005D0:8D080000 lw           $t0,0($t0)     <-- load function pointer
0005D4:00000000 nop
0005D8:01000008 jr           $t0            <-- INVOKE!
0005DC:00000000 nop

// Same thing, for the B0 functions
0005E0:3C080000 lui          $t0,0x0000
0005E4:25080874 addiu        $t0,$t0,0x874
0005E8:00094880 sll          $t1,$t1,2
0005EC:01094020 add          $t0,$t0,$t1
0005F0:8D080000 lw           $t0,0($t0)
0005F4:00000000 nop
0005F8:01000008 jr           $t0
0005FC:00000000 nop

// Same thing, for the C0 functions
000600:3C080000 lui          $t0,0x0000
000604:25080674 addiu        $t0,$t0,0x674
000608:00094880 sll          $t1,$t1,2
00060C:01094020 add          $t0,$t0,$t1
000610:8D080000 lw           $t0,0($t0)
000614:00000000 nop
000618:01000008 jr           $t0
00061C:00000000 nop
```

## Invoking a BIOS Function

Thus the code flow for invoking a PS1 BIOS function call typically looks like this:

```
// Some Sony PS1 Library attempting to call a BIOS function.
// (remember, game developer code almost never calls these directly!)

076E34:0C020761 jal          081d84    <-- target is a thunk (see below)
076E38:00000000 nop
```

Below are a few trampolines, each one corresponds to some exposed BIOS API function. There are hundreds of these.

```
081D60:00000000 nop
081D64:240A00B0 addiu        $t2,$zr,0xb0
081D68:01400008 jr           $t2
081D6C:24090015 addiu        $t1,$zr,0x15

081D70:00000000 nop
081D74:240A00B0 addiu        $t2,$zr,0xb0
081D78:01400008 jr           $t2
081D7C:24090016 addiu        $t1,$zr,0x16

// Our trampoline of interest is here
// It's invoking 0xB0 table with function ID=0x17

081D80:00000000 nop
081D84:240A00B0 addiu        $t2,$zr,0xb0    <-- function tables are located at a0, b0, and c0
081D88:01400008 jr           $t2
081D8C:24090017 addiu        $t1,$zr,0x17    <-- function to call from table b0

081D90:00000000 nop
081D94:240A00B0 addiu        $t2,$zr,0xb0
081D98:01400008 jr           $t2
081D9C:24090018 addiu        $t1,$zr,0x18

081DA0:00000000 nop
081DA4:240A00B0 addiu        $t2,$zr,0xb0
081DA8:01400008 jr           $t2
081DAC:24090019 addiu        $t1,$zr,0x19

// SYSCALL style API invocation (these are handled differently)
081DB0:00000000 nop
081DB4:24040001 addiu        $a0,$zr,1
081DB8:0000000C syscall 0x0                     <-- syscall style BIOS API
081DBC:03E00008 jr           $ra

081DC0:00000000 nop
081DC4:24040002 addiu        $a0,$zr,2
081DC8:0000000C syscall 0x0
081DCC:03E00008 jr           $ra
```