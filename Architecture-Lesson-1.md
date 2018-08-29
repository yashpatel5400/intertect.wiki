# Introduction

Welcome to the first lesson! The goal of this lesson to familiarize you with assembly language, and have you write a basic emulator for the MIPS I instruction set. This might sound quite complicated now, but taken one step at a time, it’s surprisingly straightforward. The upside to assembly language is that each instruction is quite simple. The downside is that you need a lot of them to do anything. We've populated the Assembly editor with a program that will test all parts of the instruction set. Feel free to edit the assembly and see how it changes the behavior of the program.

# Assembly Language

# MIPS Registers
The MIPS architecture contains 32 general purpose registers. The name might make you wonder if there are special purpose registers and you'd be correct. There are also two registers for integer multiplication and division, as well as another 32 for floating point arithmetic. You won't be implementing multiplication, division, or floating point instructions in this lesson since they add significant operating complexity.

The general purpose registers are organized as follows

- `0` (`$zero`)
- `1` (`$at`)
- `2-3` (`$v0-$v1`)
- `4-7` (`$a0-$a3`)
- `8-15` (`$t0-t7`)
- `16-23` (`$s0-$s7`)
- `24-25` (`$t8-$t9`)
- `26-27` (`$k0-$k1`)
- `28` (`gp`)
- `29` (`sp`)
- `30` (`fp`)
- `31` (`ra`)

All of these conventions are just that: conventions. There aren't any built-in requirement about how each of the registers is supposed to be used except for `$zero` since it's hardwired to `0` and `$ra` since it's modified by Jump * And Link instructions. For these lessons we will treat registers 2-27 as exactly the same, and all other registers as their conventions dictate.

# The MIPS Instruction Set

## Arithmetic

### Add (`add $rd, $rs, $rt`)
Add the values contained in `rs` and `rt`, saving the result into `rd`

### Add Unsigned (`addu`)
### Add Immediate (`addi`)
### Add Immediate Unsigned (`addiu`)
### Subtract (`sub`)
### Subtract Unsigned (`subu`)


## Logic

### And (`and`)
### And Immediate (`andi`)
### Or (`or`)
### Or Immediate (`ori`)
### Nor (`nor`)
### Xor (`xor`)
### Xor Immediate (`xori`)
### Shift Left Logical (`sll`)
### Shift Right Logical (`srl`)
### Shift Right Arithmetic (`sra`)

## Control Flow

### Branch On Equal (`beq`)
### Branch Less Than (`blt`)
### Branch Greater Than (`bgt`)
### Jump (`j`)
### Jump And Link (`jal`)
### Jump Register (`jr`)


## Memory / Registers

### Load Byte Unsigned (`lbu`)
### Load Halfword Unsigned (`lhu`)
### Load Word (`lw`)
### Load Upper Immediate (`lui`)
### Load Immediate (`li`)
Note: This could be interesting not to demonstrate, but rather to show how pseudo-instructions work since it's impossible to have a 32 bit immediate value

### Store Byte (`sb`)
### Store Halfword (`sh`)
### Store Word (`sw`)


## Comparison

### Set Less Than (`slt`)
### Set Less Than Immediate (`slti`)
### Set Less Than Unsigned (`sltu`)
### Set Less Than Immediate Unsigned (`sltiu`)


## Special

### No Operation (`noop`)