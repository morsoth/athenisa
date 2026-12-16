# A32 Instruction encoding

| Instruction | `opcode` | `func` | Instruction format |
| --- | --- | --- | --- |
| `NOP` | `000000` | - | N |
| `MOV` | `000001` | `00` | R |
| `ADD` | `000001` | `01` | R |
| `SUB` | `000001` | `10` | R |
| `CMP` | `000001` | `11` | R |
| `AND` | `000010` | `00` | R |
| `OR` | `000010` | `01` | R |
| `XOR` | `000010` | `10` | R |
| `NOT` | `000010` | `11` | R |
| `SLL` | `000011` | `00` | R |
| `SRL` | `000011` | `01` | R |
| `SRA` | `000011` | `10` | R |
| `SLLI` | `000100` | - | RRI |
| `SRLI` | `000101` | - | RRI |
| `SRAI` | `000110` | - | RRI |
| `LI` | `000111` | - | RI |
| `LIH` | `001000` | - | RI |
| `JMP` | `001001` | - | I |
| `BEQ` | `001010` | - | I |
| `BNE` | `001011` | - | I |
| `BLT` | `001100` | - | I |
| `BGE` | `001101` | - | I |
| `BLTU` | `001110` | - | I |
| `BGEU` | `001111` | - | I |
| `CALL` | `010000` | - | I |
| `RET` | `010001` | - | N |
| `JMPR` | `010010` | `00` | R |
| `CALLR` | `010010` | `01` | R |
| `PUSH` | `010010` | `10` | R |
| `POP` | `010010` | `11` | R |
| Reserved | `010011` | - | - |
| `LDW` | `010100` | - | RRI |
| `STW` | `010101` | - | RRI |
| `LDB` | `010110` | - | RRI |
| `STB` | `010111` | - | RRI |
| `ADDI` | `011000` | - | RRI |
| `CMPI` | `011001` | - | RI |
| `ANDI` | `011010` | - | RRI |
| `ORI` | `011011` | - | RRI |
| `XORI` | `011100` | - | RRI |
| Reserved | `011101` | - | - |
| Reserved | `01111x` | - | - |
| Reserved | `1xxxxx` | - | - |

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
| `LI`, `LIH` | `rd` |
| `CMPI` | `rs` |

### RRI format

| Instructions | `rd` | `rs` |
| --- | :-: | :-: |
| `ADDI`, `ANDI`, `ORI`, `XORI`, `SLLI`, `SRLI`, `SRAI` | `rd` | `rs` |
| `LDW`, `LDB` | `rd` | `rb` |
| `STW`, `STB` | `rs` | `rb` |
