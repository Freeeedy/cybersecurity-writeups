# HTB - Hunting License
**Category:** Reverse Engineering  
**Format:** ELF 64-bit  
**Architecture:** x86-64  
**Flag:** `HTB{l1c3ns3_4cquir3d-hunt1ng_t1m3!}`
## 1. Initial reconnaissance
Start by identifying the executable:
```
file license
```
Output:
```
ELF 64-bit LSB executable, x86-64,
dynamically linked, not stripped
```
Useful commands:
```
strings license
ldd license
nm -n license
checksec --file=license
```
- `file` – identifies the executable format and architecture.
- `strings` – extracts readable strings.
- `ldd` – displays linked libraries.
- `nm` – lists symbols and their addresses.
- `checksec` – checks binary security protections.

The program uses `libreadline.so.8` to read user input.
## 2. Finding main()
Because the executable is not stripped, function names are available.
```
nm -n license | grep " main$"
```
Output:
```
0000000000401172 T main
```
**Main address:** `0x401172`
Important: Include the `0x` prefix when entering hexadecimal addresses if the challenge expects it.
## 3. Understanding the program
Opening the binary in Ghidra and decompiling `exam()` reveals the password verification logic.

There are three password checks:
1. Direct string comparison.
2. Reversed string comparison.
3. XOR-decoded string comparison.
### Password 1 – Plaintext in strings
Using `strings`, we can find the first password directly in the executable:
```
strings license
```
Among the output, we find:
```
PasswordNumeroUno
```
The password is stored in plaintext, so no additional decoding or reversing is necessary.
**Password:**
```
PasswordNumeroUno
```
### Password 2 – Reversing a string
The interesting part:
```
reverse(local_1c, t, 0xb);
```
The program reverses the contents of `t` and stores the result in `local_1c`.

Using `strings` we find:
```
0wTdr0wss4P
```
This is the reversed form of the actual password.

To reverse it yourself:
```
s = "0wTdr0wss4P"
print(s[::-1])
```
**Actual password:**
```
P4ssw0rdTw0
```
Remember: the challenge asks for both the stored reversed string and the actual password at different stages.
### Password 3 – XOR encoding
This was the most interesting part of the challenge.

In the `exam()` function, we find:
```
xor(local_38, t2, 0x11, 0x13);
```
This tells us:
- `local_38` – destination buffer.
- `t2` – encoded data.
- `0x11` – number of bytes (17).
- `0x13` – XOR key.

Now we need to understand the `xor()` function itself.

Ghidra decompilation:
```
void xor(long param_1, long param_2,
         ulong param_3, byte param_4)
{
    int local_c;

    for (local_c = 0;
         (ulong)(long)local_c < param_3;
         local_c++)
    {
        *(byte *)(param_1 + local_c) =
            *(byte *)(param_2 + local_c) ^ param_4;
    }
}
```
The important operation is:
```
destination[i] = source[i] ^ key;
```
Every byte is XORed with the same key.
#### Understanding XOR
XOR has an important property:

[  
A \oplus B = C  
]

[  
C \oplus B = A  
]

This means XOR is reversible. Applying the same key again recovers the original data.
#### Inspecting the encoded bytes
The `strings` output showed:
```
G{zawR}wUz}r
```
However, this wasn't the entire encoded data.

Using GDB:
```
gdb -q ./license
```
Inspect the 17 bytes at the address of `t2`:
```
x/17bx 0x404070
```
Output:
```
47 7b 7a 61 77 52 7d 77
55 7a 7d 72 7f 32 32 32
13
```
This is why relying exclusively on `strings` can be misleading: non-printable bytes aren't displayed as ordinary strings.
#### Recovering the password
We can reproduce the XOR operation in Python:
```
t2 = bytes.fromhex(
    "47 7b 7a 61 77 52 7d 77 "
    "55 7a 7d 72 7f 32 32 32 13"
)
password = bytes(b ^ 0x13 for b in t2)
print(password.decode())
```
**Result:**
```
ThirdAndFinal!!!
```
## 4. Final answers

| Question                 | Answer            |
| ------------------------ | ----------------- |
| File format              | ELF               |
| Architecture             | x86-64            |
| Input library            | libreadline.so.8  |
| Main address             | 0x401172          |
| Calls to puts in main    | 5                 |
| First password           | PasswordNumeroUno |
| Reversed second password | 0wTdr0wss4P       |
| Actual second password   | P4ssw0rdTw0       |
| XOR key                  | 0x13              |
| Third password           | ThirdAndFinal!!!  |

**Flag:**
```
HTB{l1c3ns3_4cquir3d-hunt1ng_t1m3!}
```
## 5. Personal notes – XOR in future challenges
Things I want to remember when encountering XOR obfuscation:
1. **Look for XOR operations in Ghidra.** Search for `^` in decompiled code or `xor` in assembly.
2. **Understand the function arguments.** Identify the source buffer, destination buffer, length and key.
3. **Don't trust** `**strings**` **alone.** It only displays readable sequences. Encoded data can contain non-printable bytes.
4. **Inspect memory in GDB.** Use `x/16bx ADDRESS` to inspect raw bytes.
5. **Reproduce the operation in Python.** `byte ^ key` is enough for single-byte XOR.
### Useful commands to remember
```
# Identify executable
file license

# Find readable strings
strings license

# Find linked libraries
ldd license

# Find function addresses
nm -n license

# Disassemble a function
objdump -d -M intel --disassemble=main license

# Inspect bytes in GDB
x/17bx ADDRESS
```
