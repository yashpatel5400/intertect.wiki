# Introduction

Welcome to the first lesson! The goal of this lesson to familiarize you with assembly language, and have you write a basic emulator for the MIPS I instruction set. This might sound quite complicated now, but taken one step at a time, it’s surprisingly straightforward. The upside to assembly language is that each instruction is quite simple. The downside is that you need a lot of them to do anything. We;ve populated the Assembly editor with a program that will test all parts of the instruction set. Feel free to edit the assembly and see how it changes the behavior of the program.

# Assembly Language

# The MIPS Instruction Set

## Arithmetic

### Add (`add %r1, %r2`)
### Add Unsigned (`addu`)
### Add Immediate (`addi`)
### Add Immediate Unsigned (`addiu`)
### Subtract (`sub`)
### Subtract Unsigned (`subu`)
### Multiply (`mult`)
### Multiply (`multu`)
### Divide (`div`)
### Divide Unsigned (`divu`)


## Logic

### And (`and`)
### And Immediate (`andi`)
### Or (`or`)
### Or Immediate (`ori`)
### Nor (`nor`)
### Xor (`xor`)
### Xor Immediate (`xori`)
### Shift Left Logical (`sll`)
### Shift Left Logical Variable (`sllv`)
### Shift Right Logical (`srl`)
### Shift Right Logical Variable (`srlv`)
### Shift Right Arithmetic (`sra`)
### Shift Right Arithmetic (`srav`)

## Control Flow

### Branch On Equal (`beq`)
### Branch Less Than (`blt`)
### Branch Greater Than (`bgt`)
### Branch Less Than or Equal (`ble`)
### Branch Greater Than or Equal (`bge`)
### Branch Greater Than Or Equal To Zero (`bgez`)
### Branch Greater Than Or Equal To Zero And Link (`bgezal`)
### Jump (`j`)
### Jump And Link (`jal`)
### Jump Register (`jr`)
### Jump And Link Register (`jalr`)


## Memory / Registers

### Load Byte Unsigned (`lbu`)
### Load Halfword Unsigned (`lhu`)
### Load Word (`lw`)
### Load Upper Immediate (`lui`)
### Load Immediate (`li`)
### Store Byte (`sb`)
### Store Halfword (`sh`)
### Store Word (`sw`)
### Move (`move`)
### Move From HI (`mfhi`)
### Move From Low (`mflo`)


## Comparison

### Set Less Than (`slt`)
### Set Less Than Immediate (`slti`)
### Set Less Than Unsigned (`sltu`)
### Set Less Than Immediate Unsigned (`sltiu`)


## Special

### Load Linked (`ll`)
### Store Conditional (`sc`)
### No Operation (`noop`)