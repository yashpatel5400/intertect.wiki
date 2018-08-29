## Introduction

Welcome to the Intertect course on Computer Architecture! Throughout this course you’ll learn about computer architecture by building an emulator for the MIPS I architecture. The MIPS family of architectures was created in the 1980s with MIPS I and has been updated continuously since then, with the last release coming in 2014. However, we are just going to focus on the original implementation because it serves as a wonderful introduction without becoming overly complex. That doesn't mean it's not functional, though. If you ever used a PlayStation or PlayStation 2, you've used this instruction set! 

There are a great many topics in computer architecture. Our focus will be mostly from the programmer side of things. We won’t be building the processor itself, but rather code that emulates the processor at progressively lower levels of abstraction. This will give you a strong overview of how processors generally work. There is much that is too complex for us to cover, but once you’ve completed this material, you should have the tools to integrate that knowledge yourself.

## Lessons
Don’t worry if you don’t understand this terminology just yet. We’ll explain everything you’ll need to know before beginning the coding portion of the lesson. The addendums will be self-contained explorations into more advanced topics in Computer Architecture that are too complex or ill-suited for visualizations. We will do our best to illustrate the concepts clearly in writing and in pictures.

- Lesson 1 - Assembly Interpreter
- Lesson 2 - Machine Language Interpreter
- Lesson 3 - Introduction to Pipelining
- Lesson 4 - Data Hazards
- Lesson 5 - Exceptions
- Lesson 6 - Memory Hierarchy and Caching
- Lesson 7 (maybe addendum) - Multi-core and Cache Coherence
- Addendum 1 (maybe lesson) - Floating Point
- Addendum 2 - Hyperthreading
- Addendum 3 - Out-of-order and Speculative Execution
- Addendum 4 - Superscalar Processors
- Addendum 5 - How Do Operating Systems Interact With Processors?
- Addendum 6 - Peripherals and DMA
- Addendum 7 - The Hardware
- Addendum 8 - Digital Logic
- Addendum 9 - GPUs
- Addendum 10 - Co-processors

## Terminology
Some of the more complex terminology will be explained more in-depth when we get to the lessons on those topics.

- Instruction Set Architecture (ISA) - The instructions that the processor is able to understand and execute. It also describes the semantics that you can expect if your code was running on a processor that implements the particular ISA. This means that multiple different processors can implement the same ISA in different ways. For example, nearly every computer that you interact with runs the x86 instruction set but could have processors from Intel or AMD, who implement x86 in somewhat different ways for performance. You can be assured that code built for x86 will run on either processor because of the guarantees of the x86 specification

- Processor - The actual piece of silicon that runs the instructions defined in the Instruction Set Architecture (ISA). Different processors will have different Processor Architectures which are just how the processor is implemented.

- Instruction - The indivisible unit of computation in a computer. An instruction might tell the processor to add two numbers, multiply two numbers, load data from memory, store data to memory, etc. They are stored as sequences of bits that are decoded and then executed by the processor.

- Reduced Instruction Set Computer (RISC) - A Reduced Instruction Set Computer is one that recognizes a minimal set of instructions. They will have all the instructions necessary to efficiently operate on any data they’re given. For example, a RISC processor would have loads, stores, branching, integer arithmetic, and floating point arithmetic instructions (along with a few more). While floating point instructions could be composed out of more basic instructions, the efficiency that you gain from having these implemented in the processor itself is huge, so they are included. Your phone almost certainly has a RISC processor in it because they tend to be smaller and more power-efficient

- Complex Instruction Set Computer (CISC) - A Complex Instruction Set Computer is one that recognizes a wide variety of instructions. x86 is the most common CISC architecture in the world today and it has extensions for multimedia applications, scientific computing, and loads more for very specific workloads. The upside to these is that they can sometimes be slightly faster than their RISC counterparts for these tasks because they have implemented the instructions in the silicon itself. These days, processors from Intel and AMD are actually RISC processors that have translation units in front of them that convert each complex x86 instruction into a series of much simpler instructions for the RISC processor to work with.
Register - A very small but very fast storage location (typically only 64 bits on modern computers) housed inside the processor that holds data the processor is actively working on. You can think of registers as the computer’s attention. If the data doesn’t exist, the processor isn’t generally going to operate on it. It first has to be read in from RAM. These are usually managed by the code running on the processor itself.

- Random Access Memory (RAM) - 99% of the time, when someone refers to computer memory, they are talking about RAM. This is the computer’s short-term storage. It keeps most of the data that it needs for the currently running programs in memory because it’s faster than on a disk or over the network. It’s multiple orders of magnitude slower than registers, so data is read from memory before working on it and then putting it back. It’s called Random Access memory because you are able to read from anywhere in memory simultaneously. This was back in the days of tape where access was linear; if you wanted random access you had to seek the tape over and over again, destroying performance.

- Cache - A cache is an area where the computer stores information that it thinks it will need again soon. It is arranged in a hierarchy such that each level is larger than the levels above it, but also slower. Caches work because data tends to be accessed in certain patterns. When data is accessed once, it tends to be accessed again (temporal locality), and often nearby data is accessed (spatial locality). Caching will be discussed in more depth in Lesson 6.

- Assembly Language - A human-readable version of the instructions the computer will be executing. For example, you might write something like `add %rd, %rs, %rt` to add the contents of `rs` to `rt`, saving the result into `rd`. This will be the focus of Lesson 1.

- Machine Language - The version of the instructions that the processor itself reads and executes. Each instruction is encoded as a series of binary digits which are decoded by the processor before being executed. We’ll talk about decoding more in Lesson 2.

- Pipeline - Instead of executing one instruction at a time, a processor generally executes many instructions in parallel using a pipeline. Instead of the entirety of an instruction being completely executed at once, it is broken up into chunks which are executed one after another. If one instruction is in Stage 2, another instruction can be in Stage 1, and yet another in Stage 3. The stages for MIPS are as follows: (Don’t worry if this doesn’t make sense yet. We’ll be going much more into depth in Lesson 3–5.)
  - Fetch - Read an instruction from memory
  - Decode - Figure out the function of the instruction and propagate this information forward to subsequent stages
  - Execute - Perform an arithmetic operation using the information contained within the instruction
  - Memory - Perform any necessary reads or writes to memory
  - Writeback - Write any results to their destination registers here
