# Build Notes — Cross-Compiled C Application and Shared Library

## 1. Toolchain

- **Toolchain:** Bootlin AArch64 glibc toolchain
- **Compiler prefix:** `aarch64-linux-`
- **Target architecture:** AArch64 (64-bit ARM Linux)

## 2. Build

The project was built using GNU Make with the Bootlin cross-compilation toolchain.

The following commands were used:

```bash
export PATH="$PWD/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

The build produces two artifacts:

- `hello` — AArch64 executable.
- `libmessage.so` — AArch64 shared library.

The library object is compiled with `-fPIC` (position-independent code), allowing it to be loaded at different virtual memory addresses. 
This is required for a shared library build.

## 3. Architecture Verification

Both artifacts were inspected using the `file` command:

```bash
file hello
file libmessage.so
```

Outputs:

```text
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, 
interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped

libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, 
with debug_info, not stripped
```

The output from file for both files are AArch64 ELF binaries, 
showing that they were cross-compiled for the target architecture rather than the x86_64 development host.

## 4. Inspect Dynamic Linkage

### 4.1 Which NEEDED entry in hello records its dependency on your library?

Command:

```bash
aarch64-linux-readelf -d hello | rg NEEDED
```

Output:

```text
0x0000000000000001 (NEEDED) Shared library: [libmessage.so]
```

The `NEEDED` entry in the dynamic section records `libmessage.so` as a runtime dependency of the `hello` executable.

### 4.2 Where is print_message undefined, and where is it defined?

To inspect the symbol in the executable:

```bash
aarch64-linux-readelf -Ws hello | rg print_message
```

The output contains:

```text
6: 0000000000000000 0 FUNC GLOBAL DEFAULT UND print_message
```

The `UND` section index indicates that `print_message` is undefined in `hello`. It references 
this function but does not contain the `print_message` implementation.

To inspect the shared library:

```bash
aarch64-linux-readelf -Ws libmessage.so | rg print_message
```

The output contains:

```text
8: 00000000000005e0 12 FUNC GLOBAL DEFAULT 11 print_message
```

The section index `11` shows `print_message` is defined in the shared library.

The `hello` executable contains an unresolved external reference to `print_message`, 
which is resolved at runtime using the implementation provided by `libmessage.so`.

### 4.3 Which library supplies the C output routine used by message.c?

Command:

```bash
aarch64-linux-readelf -d libmessage.so | rg NEEDED
```

Output:

```text
0x0000000000000001 (NEEDED) Shared library: [libc.so.6]
```

The shared library depends on `libc.so.6` (glibc).

To inspect the output routine symbol:

```bash
aarch64-linux-readelf -Ws libmessage.so | rg "main|printf|puts"
```

Output:

```text
6: 0000000000000000 0 FUNC GLOBAL DEFAULT UND puts@GLIBC_2.17 (2)
65: 0000000000000000 0 FUNC GLOBAL DEFAULT UND puts@GLIBC_2.17
```

The undefined `puts` symbol indicates that the shared library uses the `puts()` function supplied by glibc.

The source code uses `printf()`, but the compiler optimized the call into `puts()` because the output is a 
constant string ending in a newline.

### 4.4 How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?

The executable is linked with the following linker option in the Makefile:

```makefile
LDFLAGS = -Wl,-rpath,'$$ORIGIN'
```

This embeds an `$ORIGIN` based runtime search path in the executable.

At runtime, the dynamic loader expands `$ORIGIN` to the directory containing the executable. It then searches that directory for `libmessage.so`.

This allows `hello` and `libmessage.so` to be copied into the same directory on another machine without requiring an absolute host-specific library path or manually setting `LD_LIBRARY_PATH`.

The runtime search path can be verified with:

```bash
aarch64-linux-readelf -d hello | rg 'RPATH|RUNPATH'
```
```text
0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

## 5. Runtime Verification (Optional Hardware)

**Target:** Raspberry Pi (RPI) 4B running 64-bit Debian GNU/Linux 11 (bullseye).

The following files were copied to the RPI 4B via scp:

- `hello`
- `libmessage.so`
- Bootlin runtime libraries, installed under `/opt/bootlin-runtime/lib`

The target's installed glibc version was 2.31, while the cross-compiled executable required GLIBC symbol versions 2.17 and 2.34. 
The target's system runtime could not satisfy all the executable's runtime requirements:

On Target:

```bash
ldd hello 
```

Output:

```text
./hello: /lib/aarch64-linux-gnu/libc.so.6: version `GLIBC_2.34' not found (required by ./hello)
	linux-vdso.so.1 (0x0000007f89ffa000)
	libmessage.so => not found
	libc.so.6 => /lib/aarch64-linux-gnu/libc.so.6 (0x0000007f89e54000)
	/lib/ld-linux-aarch64.so.1 (0x0000007f89fca000)
```
To resolve this issue, the program was executed using the Bootlin dynamic loader and runtime:

```bash
/opt/bootlin-runtime/lib/ld-linux-aarch64.so.1 \
  --library-path "/opt/bootlin-runtime/lib:$PWD" ./hello
```

Output:

```text
Hello from a shared library!
```

The program executed successfully using the supplied Bootlin runtime rather than Debian 11's older system glibc.
