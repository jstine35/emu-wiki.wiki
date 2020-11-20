# Detecting BIOS ABI Invocations Statically

Read first the section on [PS1 BIOS ABI](../PS1-BIOS-ABI) if not familiar with how the ABI and trampolines operate.

To statically detect all BIOS invocations, the initiating callsite must be identified from the PS1 ROM image. The identifying instruction(s) at the callsite consists only of a JAL instruction targeting a known trampoline.

To identify the JAL, the trampoline must be identified and then the address to the trampoline can be detected from the JAL itself.

#### Caveat: Relocatable Modules

Checking address target of JAL works well at runtime but will not be reliable as static analysis.

If a title is using relocatable modules (dynamic linking) then the JAL sites will be unidentifiable. PS1 games used a varity of custom executable formats since it predated the PRX standard. These consist of some masked MIPS sequence where JALs will either have their address stripped, or be NOP'd entirely, and then some separate data table provides address-offset patch information to link the JALs to some other module addresses.

Reverse-engineering these behaviors enough to perform static analysis would need to be done on a title-by-title basis.

## Identifying trampolines

In the following pattern, `$??` is commonly `$t2`, but can be any of the temporary registers in the MIPS ABI except `$t1`, which is used by the BIOS ABI to specify the function ID.

```
240A00B0 addiu        $??,$zr,0xb0    <-- function tables are located at a0, b0, and c0
01400008 jr           $??
24090017 addiu        $t1,$zr,0x17    <-- function to call from table b0
```

Pattern matching can be used to look for this sequence with a fairly low prevalence of false positives. The target addresses are fixed, which makes it easy to identify these sequences statically. Unfortunately these sequences often appear in dynamic modules for which the current base address cannot be known.

#### Presence doesn't reflect usage

And unfortunately just identifying the presence of these trampolines on a disc image has no bearing on if they're actually used or not. The entire BIOS worth of trampolines are usually linked into a game's binary, regardless if they invoke 3 or three dozen of them.

## Conclusion

At this time I do not see a pathway to effective static analysis except in the case of titles that do not utilize dynamic/relocatable code. The bad news is the vast majority of PS1 titles use relocatable code.