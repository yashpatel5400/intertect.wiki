# Introduction

Welcome to the first lesson! The goal of this lesson to familiarize you with assembly language, and have you write a basic emulator for the MIPS I instruction set. This might sound quite complicated now, but taken one step at a time, it’s surprisingly straightforward. The upside to assembly language is that each instruction is quite simple. The downside is that you need a lot of them to do anything. We;ve populated the Assembly editor with a program that will test all parts of the instruction set. Feel free to edit the assembly and see how it changes the behavior of the program.

# Assembly Language

# The MIPS Instruction Set

## Arithmetic

### Add (`add $rd, $rs, $rt`)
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