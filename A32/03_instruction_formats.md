# A32 Instruction formats

All A32 instructions are 32 bits wide. Bits are numbered from 31, the most significant bit, to 0, the least significant bit. The primary `opcode` always occupies bits `31:26`.

A format only defines the position and width of each encoded field. The definition of an instruction specifies how its register and immediate fields are used. Fields named `reserved` and any register or immediate bits not used by the selected instruction must be zero. An encoding in which any required-zero bit is set is illegal.

## No operand (N)

Used by `NOP` and `RET`.

![No-operand instruction format](imgs/n.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `31:26` | Primary opcode |
| `reserved` | `25:0` | Reserved bits |

## Register (R)

Used by instructions whose operands are all registers.

![Register instruction format](imgs/r.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `31:26` | Primary opcode |
| `rd` | `25:21` | Register field, normally the destination |
| `rs1` | `20:16` | First source-register field |
| `rs2` | `15:11` | Second source-register field |
| `reserved` | `10:2` | Reserved bits |
| `func` | `1:0` | Secondary operation selector |

## Register-immediate (RI)

Used by `LI`, `LIH`, and `CMPI`.

![Register-immediate instruction format](imgs/ri.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `31:26` | Primary opcode |
| `rd` | `25:21` | Register field |
| `imm21` | `20:0` | Immediate field |

For `LIH`, `imm21[15:0]` forms the `imm16` operand and `imm21[20:16]` must be zero.

## Register-register-immediate (RRI)

Used by arithmetic-immediate, logic-immediate, immediate shift, load, and store instructions.

![Register-register-immediate instruction format](imgs/rri.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `31:26` | Primary opcode |
| `rd` | `25:21` | Register field, normally the destination |
| `rs` | `20:16` | Source or base-register field |
| `imm16` | `15:0` | Immediate field |

## Immediate (I)

Used by `JMP`, `CALL`, and conditional branches.

![Immediate instruction format](imgs/i.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `31:26` | Primary opcode |
| `imm26` | `25:0` | Immediate field |

`opcode`, `func`, and instruction register-field assignments are listed in [04_instruction_encoding.md](04_instruction_encoding.md). The interpretation of every immediate field is defined in [02_instruction_set.md](02_instruction_set.md).
