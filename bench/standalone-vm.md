# Standalone Blood VM footprint

The Linux x86-64 [example application](standalone-vm/cli.blood) built to
**99,448 bytes** after stripping. That includes the [VM](../pkg/vm/README.md),
the command-line adapter, a [typed host function](standalone-vm/host.blood)
and a built-in demo. This measures a complete dynamically linked executable.
It excludes shared libraries and says nothing about peak memory or startup time.

With empty stdin the 77-byte demo builds a dictionary containing a list of names,
fetches the first name and calls `greet`. It prints `Hello, Ada!`. With a
module on stdin the application runs that module instead. A file trace with an
empty environment showed only the executable, loader configuration and libc.
No compiler, source checkout or Blood store was needed to run it.

## Build without compiler sources

From the checkout root, copy the two packages into their own workspace. The
build uses an installed Blood toolchain with its bundled standard library.

```sh
mkdir -p target/vm-integration/pkg/vm target/vm-integration/app
cp pkg/vm/*.blood target/vm-integration/pkg/vm/
cp bench/standalone-vm/*.blood target/vm-integration/app/
cd target/vm-integration
echo 'Workspace { members: ["pkg/vm", "app"] }' > workspace.blood
blood load --stage-only .
blood test --dev --engine native pkg/vm/
blood check pkg/vm/ app/
blood lint pkg/vm/ app/
blood build --release --opt z --lto full --strip-blame vm_example.main -o vm-example
strip -o vm-example.stripped vm-example
wc -c vm-example.stripped
env -i /usr/bin/strace -e trace=%file -o vm-example.trace ./vm-example.stripped </dev/null
```

The example prints scalar results and summarizes collections by size. Exit
codes 1 through 7 indicate I/O error, invalid bytecode, resource limit, trap,
type mismatch, missing import and host failure, respectively.

## Convert a Blood program offline

The [compiler test](../compiler/drive/vm_probe_tests.blood) uses the ordinary
Blood frontend to compile a fixture that calls `calculate(100, 5)` and returns
`100 * 5 + 10`. The test writes the linked Blood intermediate representation
(BIR) as hex. The [converter](../compiler/drive/vm_probe_lower.blood) reads
trusted BIR from the same compiler version. Run these commands from the
checkout root after building the standalone example.

```sh
blood test --dev --engine native --show-output compiler/drive/vm_probe_tests.blood > target/vm-integration/compiler-test.log
awk '$1 == "vm-fixture" {print $2}' target/vm-integration/compiler-test.log | xxd -r -p > target/vm-integration/calculate.bir
blood build --dev blood.vm_probe.convert -o target/vm-integration/convert
cd target/vm-integration
./convert < calculate.bir > calculate.bvm
wc -c calculate.bir calculate.bvm
env -i ./vm-example.stripped < calculate.bvm
```

The 533-byte BIR fixture converted to a 67-byte module and printed `510`.
The converter handles pure zero-argument entries
returning `u64`, `bool` or `str`, direct calls, control flow, arithmetic and
selected string operations. It rejects unsupported operations in reachable
functions. The demo uses the bytecode API directly for collections and host
calls. The standalone VM never parses source code.

## Measurement context

Base checkout `021e330`, Blood 0.0.19 (#80f128c8), Linux x86-64, AMD EPYC-Milan,
Clang and LLD 18.1.3, GNU strip 2.42. The internal `--strip-blame` option omits
native source location details.

The original linked BIR runner measured 1,242,560 bytes. Disabling reflection
in a disposable checkout brought it to 1,201,664 bytes. The first compact
scalar runner measured 69,048 bytes. Those experiments used the same release
flags. The compact VM supports a smaller language subset and uses a different
wire format. Its footprint reflects both changes. The current bytecode format
is version 2. Regenerate modules when moving from the scalar experiment.
