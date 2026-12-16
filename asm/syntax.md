# AthenISA assembly syntax

This document defines the source-language rules shared by the A16 and A32 base architectures. Source files conventionally use the `.athe` extension.

Registers, instruction forms, encoded ranges, and pseudo-instructions are defined by the selected architecture profile:

- [A16 assembly reference](A16.md)
- [A32 assembly reference](A32.md)

Extensions are outside the scope of this document.

## Architecture selection

The source language has no architecture directive. The target base architecture is selected explicitly with the assembler's required `--arch` option:

```
athenisa-asm --arch a16 program.athe
athenisa-asm --arch a32 program.athe
```

The option determines the available registers and instructions, instruction and word widths, immediate ranges, address space, and pseudo-instruction expansions. Architecture names are case-insensitive.

## Source structure

An AthenISA source file is made of statements. Each non-empty line contains one statement, and the assembler reads them from top to bottom. There are five statement types:

| Statement | Example | Purpose |
| --- | --- | --- |
| Section | `.code` | Selects whether following statements describe code or data |
| Instruction | `ADD R1, R2, R3` | Requests an operation from the selected base architecture |
| Label | `loop:` | Gives a name to an instruction address |
| Constant | `limit: 10` | Gives a name to a numeric value |
| Data declaration | `.word values[4] 0` | Reserves and initializes typed data |

Blank lines and comments are ignored. A data declaration is the only statement that may continue onto another line.

## Sections

AthenISA source represents code and data with the `.code` and `.data` sections. Their placement is a convention of the reference assembler for simple bare-metal images, not a fixed memory layout required by the ISA.

| Section | Accepted statements | Placement |
| --- | --- | --- |
| `.code` | Instructions, labels, and constants | Begins at address `0` |
| `.data` | `.byte` and `.word` declarations | Follows the complete code region |

A section directive changes the active section for the statements that follow it. It must appear alone on its line and does not occupy memory:

```athe
.code
; Instructions, labels, and constants go here.

.data
; Data declarations go here.
```

By default the active section is `.code` when assembly begins. Programs that contain no data therefore do not need to write `.code` explicitly.

Sections may be selected any number of times. Each instruction is appended to the code region and each declaration is appended to the data region, regardless of how often the source alternates between them:

```athe
.code
NOP

.data
.byte value[1] 5

.code
RET
```

Code and data share one address space. The data region begins after all emitted instructions at the next address aligned to the selected architecture's word size. The assembler preserves this layout in one memory image rather than producing separate code and data images. A `.word` declaration is also aligned to the architecture's word boundary; any padding bytes are initialized to zero. A `.byte` declaration introduces no alignment padding.

Using a statement in the wrong section is an error.

## General syntax rules

### Comments

A semicolon starts a comment that continues to the end of the line:

```athe
; Full-line comment
LI R1, 42                 ; End-of-line comment
```

### Whitespace

Blank lines are ignored. Spaces and tabs separate tokens. Commas between instruction operands are optional, so these forms are equivalent:

```athe
ADD R1, R2, R3
ADD R1 R2 R3
ADD   R1,   R2,   R3
```

Commas are required between multiple data initializers:

```athe
.word vector[3] 1, 2, 3
```

### Case sensitivity

Instruction mnemonics, register names, section directives, data directives, and architecture names are case-insensitive:

```athe
Add r1, R2, r3
.WORD value[1] 5
```

Symbol names are case-sensitive. `loop`, `Loop`, and `LOOP` are three different symbols.

## Instructions

An instruction starts with a mnemonic that identifies an operation. Any values needed by that operation follow as operands:

```athe
LI R1, 42
```

The selected architecture reference defines which mnemonics, registers, operand forms, and values are accepted. Instruction behavior is defined by that architecture's specification.

## Numeric literals

Numeric values may be written in decimal, hexadecimal, or binary:

```athe
decimal: 42
hexadecimal: 0x2A
binary: 0b00101010
```

An optional `+` or `-` sign may precede a literal in any base:

```athe
positive: +10
negative: -0x4
```

Hexadecimal and binary prefixes may use either case (`0x`/`0X`, `0b`/`0B`). Numeric literals do not accept punctuation or digit separators such as `_`; hexadecimal digits `A` through `F` may of course be used. The punctuation used to group thousands in prose does not form part of the assembly syntax.

## Symbols

A symbol is a name associated with an integer value. Labels, constants, and data names all use the same symbol table, so a name cannot be defined more than once.

A symbol name must begin with an ASCII letter or `_`. Remaining characters may be ASCII letters, digits, or `_`.

```athe
_start:
limit_1: 15
.word vector[4] 0
```

Names such as `1loop`, `bad-name`, and `bad$name` are invalid.

Register names and instruction mnemonics are reserved and cannot be used as labels or constants.

### Labels

A name followed by `:` with no value defines a label. Its value is the byte address of the next emitted instruction:

```athe
loop:
    CMPI R1, 0
    BNE loop
```

Labels do not emit an instruction and may only be defined in `.code`. Their addresses include every real instruction emitted before them, including pseudo-instruction expansions.

A label must have its own line. The following form is not accepted:

```athe
loop: NOP
```

### Constants

A name followed by `:` and a value defines a constant:

```athe
limit: 15
mask: 0b11110000
```

Constants do not emit an instruction and may only be defined in `.code`. Their value may be an arithmetic expression:

```athe
element_size: 2
array_size: element_size * 16
```

Forward references are not supported in constant definitions.

## Expressions

An expression calculates an integer value during assembly. All profiles evaluate expressions as signed 64-bit integers. This is only the assembler's internal calculation range; A16 registers remain 16 bits wide and A32 registers remain 32 bits wide. A signed 32-bit intermediate would stop at `2.147.483.647`, so it could not represent valid A32 values such as address `0xFFFFFFFF` (`4.294.967.295`). Using signed 64-bit intermediates represents both those unsigned A32 values and negative immediates before each result is checked against its final destination.

Expressions are accepted in constant definitions, data sizes, data initializers, and data indexes. They are not accepted directly as instruction operands. To use the result of an expression as an instruction operand, first assign it to a constant or use the `name(index)` data-address syntax:

```athe
LI R1, 10 + 4             ; not accepted

value: 10 + 4
LI R1, value              ; accepted
```

Expressions may contain parentheses and the following operators:

| Precedence | Operators | Meaning |
| --- | --- | --- |
| Highest | unary `+`, unary `-` | Positive or negative value |
| Middle | `*`, `/`, `%` | Multiplication, integer division, remainder |
| Lowest | `+`, `-` | Addition, subtraction |

Operators at the same precedence are evaluated from left to right. Parentheses may override the normal order. Division truncates toward zero. Signed 64-bit overflow, division by zero, and remainder by zero are errors.

## Data declarations

A data declaration reserves and optionally initializes consecutive elements. It may only appear in `.data` and uses one of these forms:

```text
.byte name[size] values
.word name[size] values
```

| Directive | Element width | Alignment |
| --- | --- | --- |
| `.byte` | 1 byte | None |
| `.word` | Architecture word: 2 bytes in A16, 4 bytes in A32 | Architecture word boundary |

`name` defines a data symbol for the byte address of the first element. `size` specifies the number of elements, not a number of bytes. For example:

```athe
.data
.byte characters[3] 65, 66, 67
.word values[3] 10, 20, 30
```

Words are stored in little-endian byte order.

### Size

The size must be greater than zero. The complete data region must fit the selected architecture's address space. A size may be a literal or an expression:

```athe
.code
rows: 2
columns: 3

.data
.word matrix[rows * columns] 0
```

Forward references are not accepted in data sizes.

### Initialization

The `values` list determines the initial contents of the reserved elements:

| Initial values | Result |
| --- | --- |
| None | Every element is initialized to zero |
| One | The value is repeated in every element |
| Exactly `size` | Values are stored in source order |
| Any other count | Error |

```athe
.data
.byte empty[4]                    ; 0, 0, 0, 0
.byte filled[4] 7                 ; 7, 7, 7, 7
.word vector[4] 1, 2, 3, 4        ; 1, 2, 3, 4
```

Multiple initial values must be separated by commas. A list may continue on the following line when the previous line ends with a comma:

```athe
.word matrix[6] 0, 1, 2,
                3, 4, 5
```

Each initial value may be an expression containing literals or symbols. Initializers can refer to symbols defined later:

```athe
.word pointer[1] vector
.word vector[3] 10, 20, 30
```

A `.byte` initializer must be in the range `-128` to `255`. A negative value is stored in two's-complement form. The selected architecture reference defines the corresponding accepted range for `.word`.

### Addresses and indexes

Every declaration defines a data symbol whose value is the byte address of its first element. It represents an address, not the value stored at that address. The declaration type is retained only to scale indexes:

```text
name(index) = name + index * element_size
```

The element size is 1 for `.byte`, 2 for an A16 `.word`, and 4 for an A32 `.word`. This syntax calculates a byte address; it does not read memory:

```athe
.code
LDI R5, vector(3)
LDW R1, [R5]

.data
.word vector[4] 10, 20, 30, 40
```

The index is not restricted to the declared size, which permits calculations such as the address immediately after an array. The resulting address must fit the selected architecture's address space. The complete `name(index)` expression must remain contiguous when used as an instruction operand.

## Symbol references

A symbol may generally be used anywhere the assembler accepts a numeric value. Apart from the element size retained for data-index scaling, symbols are numeric and the assembler does not reject a code address used as data or a data address used as code.

There are two exceptions: data sizes may only reference constants, and `name(index)` requires `name` to be a data symbol.

Whether a symbol can be used before its definition depends on the context:

| Context | Forward reference | Example |
| --- | --- | --- |
| Instruction operand | Accepted | `JMP fwd_ref` |
| Data index | Accepted | `LDI R1, data(fwd_ref+1)` |
| Data initializer | Accepted | `.word data[1] fwd_ref` |
| Data size | Not accepted | `.word data[fwd_ref] 0` |
| Constant definition | Not accepted | `const: fwd_ref + 1` |

Instruction operands, data indexes, and data initializers are evaluated after the complete symbol table has been collected. Data sizes and constant expressions are evaluated while addresses are being calculated, so they may only use symbols already known at that point.

## Range errors

Every resolved value must fit the range required by its instruction field, data element, address space, or size. An out-of-range value is an error: the assembler does not truncate it or continue with only its low bits. Exact instruction and `.word` ranges are listed in the selected architecture reference.
