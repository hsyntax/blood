# Bloodlet

Bloodlet is a scripting subset of Blood. Scripts use Blood syntax and compile
ahead of time. Your application embeds the VM in `pkg/vm` and runs the resulting
bytecode without a compiler.

## Example scripts

Each script below is a separate program with a zero-argument entry. The
[compiler tests](../../compiler/drive/vm_probe_tests.blood) compare their
results with Blood's evaluator.

This pricing rule adds a flat fee to a line item and returns `510`.

```blood
namespace app;

priv fn calculate(price: u64, quantity: u64) -> u64 {
    price * quantity + 10
}

pub fn entry() -> u64 {
    calculate(100, 5)
}
```

This script formats matching and differing values, returning `"<right>[same>"`.

```blood
namespace app;

priv fn wrap(a: str, b: str) -> str {
    let out = if a == b {
        std.text.concat("[", "same")
    } else {
        std.text.concat("<", b)
    }
    std.text.push(mut out, ">")
    out
}

pub fn entry() -> str {
    let tail = wrap("x", "x")
    if std.text.len(tail) == 6 {
        std.text.concat(wrap("left", "right"), tail)
    } else {
        std.text.concat("wrong ", "length")
    }
}
```

The [standalone example](../../bench/standalone-vm/host.blood) also runs the
equivalent of `greet(record["names"][0])` and prints `Hello, Ada!`. It uses the
bytecode API directly because the source converter does not yet support
collections or host imports.

## Embedding Bloodlet

Add `Dep { name: "vm", caps: [] }` to your package's dependencies. The runtime
uses the standard library and requires no system capabilities.

Load a module once and reuse it. The loader owns the decoded instructions and
strings, so you can release the input buffer immediately. Each execution starts
at the zero-argument entry with fresh registers and limits.

```blood
priv fn evaluate(bytes: [u8]) -> vm.Value fails { vm.Fault } {
    let program = vm.load(bytes)?
    program.execute(10_000)?
}
```

## Calling the host

Use `execute_with` to pass your own state and a set of functions. For example,
the [example host](../../bench/standalone-vm/host.blood) offers one function
that takes a string and returns a string.

```blood
priv fn greeting() -> vm.Import {
    vm.Import { name: "greet", params: [.Text], result: .Text }
}

priv fn run(bytes: [u8], mut host: Greeter) -> vm.Value fails { vm.Fault } {
    let program = vm.load(bytes)?
    program.execute_with(mut host, vm.Limits { steps: 10_000, values: 65_536 })?
}
```

Implement `vm.Host.signature` to return the declaration for a name, or `.None`
to deny it. The VM checks every declared import before the entry can run.
`vm.Host.call` receives only arguments matching the declaration. The VM checks
the result after the call, so host state changes can persist even when the
result fails validation. A call may change the host's own state. The trait
declares no system effects.

Values can be unsigned 64-bit integers, booleans, UTF-8 strings, heterogeneous
lists or string-keyed dictionaries. Signatures check the outer kind of each
value. A host expecting a list of strings must check the elements itself.
Length counts bytes for strings and entries for collections. Append and insert
produce a new collection, leaving the input unchanged. A missing key or an
out-of-range index traps.

## Producing bytecode

The [offline converter](../../compiler/drive/vm_probe_lower.blood) accepts a
subset of linked Blood programs using integers, booleans and strings. Collections
and host imports are available directly in bytecode. The converter does not
translate arbitrary `Vec`, `Map` or native function calls.

For a small program, use `vm.header` and `vm.text` with the opcodes defined in
[wire.blood](wire.blood). This example returns the result of `greet("Ada")`.

```blood
priv fn example() -> std.bytes.Bytes fails { vm.Fault } {
    let b = std.bytes.Bytes.new()
    vm.header(mut b, 1, 0, [greeting()])?
    b.push_bytes([0, 1, 1]) // No parameters, one register, one block.
    vm.text(mut b, 0, "Ada")?
    b.push_bytes([vm.OP_HOST, 0, 0, 1, 0]) // Destination, import, count, argument.
    b.push_bytes([vm.OP_RET, 0])
    b
}
```

The format is experimental. Version 2 starts with `BVM` and a version byte.
Counts, register numbers and zero-based indices occupy a byte. String literals
use a little-endian 32-bit byte length. Integer literals use eight little-endian
bytes. Each function lists its parameter, register and block counts. Each block
ends with a return, jump, branch or trap. The [loader](module.blood) checks the
entire stream, including dead blocks, operand indices, call arities and UTF-8.
Register initialization and value kinds are checked at execution time.

## Limits and trust

Use trusted modules and hosts. The VM is not a security sandbox. A module may
contain up to 1 MiB of bytecode and 65,536 instructions. Calls share a budget
and can nest 64 frames deep. Values can nest 32 levels deep.

The default limits are one million instructions and 1,048,576 value units per
run. Producing or copying a value costs one unit per node plus the byte lengths
of strings and keys. These units do not measure actual memory or CPU time.
For example, a string comparison can scan many bytes and the VM cannot bound
the work of a host callback.

See the [standalone build](../../bench/standalone-vm.md) for test, conversion
and release commands.
