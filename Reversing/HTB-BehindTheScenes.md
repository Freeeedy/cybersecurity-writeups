# HTB - Behind the Scenes

**Category:** Reverse Engineering  
**Format:** ELF 64-bit  
**Architecture:** x86-64  
**Flag:** `HTB{Itz_0nLy_UD2}`

## Solution

I opened the binary in Ghidra and inspected the `.rodata` section.

The following data was displayed in Ghidra:

```text
0010201b 49              ??         49h    I
0010201c 74              ??         74h    t
0010201d 7a              ??         7Ah    z
0010201e 00              ??         00h
0010201f 5f              ??         5Fh    _
00102020 30              ??         30h    0
00102021 6e              ??         6Eh    n
00102022 00              ??         00h
00102023 4c              ??         4Ch    L
00102024 79              ??         79h    y
00102025 5f              ??         5Fh    _
00102026 00              ??         00h
00102027 55              ??         55h    U
00102028 44              ??         44h    D
00102029 32              ??         32h    2
0010202a 00              ??         00h
```

Concatenating the decoded ASCII characters while ignoring the null bytes (`00`) revealed the password:

```text
Itz_0nLy_UD2
```

I executed the binary with the recovered password:

```bash
./behindthescenes Itz_0nLy_UD2
```

The program returned the flag:

```text
HTB{Itz_0nLy_UD2}
```