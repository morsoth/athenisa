# A16 Instruction encoding

| Instruction | `opcode` | `func` | Instruction format |
| --- | --- | --- | --- |
| `NOP` | `00000` | - | N |
| `MOV` | `00001` | `00` | R |
| `ADD` | `00001` | `01` | R |
| `SUB` | `00001` | `10` | R |
| `CMP` | `00001` | `11` | R |
| `AND` | `00010` | `00` | R |
| `OR` | `00010` | `01` | R |
| `XOR` | `00010` | `10` | R |
| `NOT` | `00010` | `11` | R |
| `SLL` | `00011` | `00` | R |
| `SRL` | `00011` | `01` | R |
| `SRA` | `00011` | `10` | R |
| `SLLI` | `00100` | - | RRI |
| `SRLI` | `00101` | - | RRI |
| `SRAI` | `00110` | - | RRI |
| `LI` | `00111` | - | RI |
| `LIH` | `01000` | - | RI |
| `JMP` | `01001` | - | I |
| `BEQ` | `01010` | - | I |
| `BNE` | `01011` | - | I |
| `BLT` | `01100` | - | I |
| `BGE` | `01101` | - | I |
| `BLTU` | `01110` | - | I |
| `BGEU` | `01111` | - | I |
| `CALL` | `10000` | - | I |
| `RET` | `10001` | - | N |
| `JMPR` | `10010` | `00` | R |
| `CALLR` | `10010` | `01` | R |
| `PUSH` | `10010` | `10` | R |
| `POP` | `10010` | `11` | R |
| Reserved | `10011` | - | - |
| `LDW` | `10100` | - | RRI |
| `STW` | `10101` | - | RRI |
| `LDB` | `10110` | - | RRI |
| `STB` | `10111` | - | RRI |
| `ADDI` | `11000` | - | RI |
| `CMPI` | `11001` | - | RI |
| `ANDI` | `11010` | - | RI |
| `ORI` | `11011` | - | RI |
| `XORI` | `11100` | - | RI |
| Reserved | `11101` | - | - |
| Reserved | `1111x` | - | - |

## Register field encoding

The following tables map the semantic operand names used in the instruction set to the physical register fields of each format. `0` means that the field is unused and must be encoded as zero.

### R format

| Instructions | `rd` | `rs1` | `rs2` |
| --- | :-: | :-: | :-: |
| `MOV`, `NOT` | `rd` | `rs` | `0` |
| `ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA` | `rd` | `rs1` | `rs2` |
| `CMP` | `0` | `rs1` | `rs2` |
| `JMPR`, `CALLR`, `PUSH` | `0` | `rs` | `0` |
| `POP` | `rd` | `0` | `0` |

### RI format

| Instructions | `rd` |
| --- | :-: |
| `LI`, `LIH`, `ADDI`, `ANDI`, `ORI`, `XORI` | `rd` |
| `CMPI` | `rs` |

### RRI format

| Instructions | `rd` | `rs` |
| --- | :-: | :-: |
| `SLLI`, `SRLI`, `SRAI` | `rd` | `rs` |
| `LDW`, `LDB` | `rd` | `rb` |
| `STW`, `STB` | `rs` | `rb` |
