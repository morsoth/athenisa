# A16 Instruction formats

All A16 instructions are 16 bits wide. Bits are numbered from 15, the most significant bit, to 0, the least significant bit. The primary `opcode` always occupies bits `15:11`.

A format only defines the position and width of each encoded field. The definition of an instruction specifies how its register and immediate fields are used. Fields named `reserved` and any register or immediate bits not used by the selected instruction must be zero. An encoding in which any required-zero bit is set is illegal.

## No operand (N)

Used by `NOP` and `RET`.

![No-operand instruction format](imgs/n.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `15:11` | Primary opcode |
| `reserved` | `10:0` | Reserved bits |

## Register (R)

Used by instructions whose operands are all registers.

![Register instruction format](imgs/r.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `15:11` | Primary opcode |
| `rd` | `10:8` | Register field, normally the destination |
| `rs1` | `7:5` | First source-register field |
| `rs2` | `4:2` | Second source-register field |
| `func` | `1:0` | Secondary operation selector |

## Register-immediate (RI)

Used by `LI`, `LIH`, `ADDI`, `CMPI`, `ANDI`, `ORI`, and `XORI`.

![Register-immediate instruction format](imgs/ri.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `15:11` | Primary opcode |
| `rd` | `10:8` | Register field |
| `imm8` | `7:0` | Immediate field |

## Register-register-immediate (RRI)

Used by immediate shift, load, and store instructions.

![Register-register-immediate instruction format](imgs/rri.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `15:11` | Primary opcode |
| `rd` | `10:8` | Register field, normally the destination |
| `rs` | `7:5` | Source or base-register field |
| `imm5` | `4:0` | Immediate field |

For `SLLI`, `SRLI`, and `SRAI`, `imm5[3:0]` forms the `imm4` operand and `imm5[4]` must be zero.

## Immediate (I)

Used by `JMP`, `CALL`, and conditional branches.

![Immediate instruction format](imgs/i.png)

| Field | Bits | Description |
| --- | --- | --- |
| `opcode` | `15:11` | Primary opcode |
| `imm11` | `10:0` | Immediate field |

`opcode`, `func`, and instruction register-field assignments are listed in [04_instruction_encoding.md](04_instruction_encoding.md). The interpretation of every immediate field is defined in [02_instruction_set.md](02_instruction_set.md).
