Depending on where you look, different pipeline stages do different
things. There is agreement on 90% of the stages, but where branches and
jumps are performed changes depending on where you look. I'm using
*Computer Organization and Design* as my reference since I trust it, and
everyone else is wrong.

There are five stages of the pipeline:

1.  Instruction Fetch (Fetch/IF)
2.  Instruction Decode (Decode/ID)
3.  Execute (EX)
4.  Memory (MEM)
5.  Writeback (WB)

From these we get the 4 latches:

1.  IF/ID
2.  ID/EX
3.  EX/MEM
4.  MEM/WB

These are the standard names for them and should be self-explanatory.
I'll use these names going forward.

Successive latches will generally carry less information that the
previous ones because control lines become unimportant once they are
used.

# Fetch

In the fetch stage, the instruction is fetched from the L1 instruction
cache (I-cache). In a real processor, there is logic to handle cache
misses and stalling appropriately, but in our case it's simply a matter
of reading 4 bytes from memory instantaneously.

The instruction is placed wholesale into the IF/ID latch.

# Decode

In the decode stage, the instruction is parsed and control lines set
appropriately. It also set the input lines of the register file so the
necessary register values spill out onto the read lines.

The control lines and register file read lines are saved into the ID/EX
latch.

However, if there is a branch or jump instruction, it is executed here
and the PC updated. In this case, no results are produced and the
remaining latches remain empty (or, more accurately, are filled such
that the rest of the pipeline performs nops).

Aside: The control lines are fed directly into MUXes that route data
appropriately for each operation. In this way, the rest of the processor
after the decode stage can be thought of as being "dumb." Any decisions
about execution were made in the decode stage (discounting forwarding
and hazard detection).

# Execute

This is the stage where the vast majority of computation happens. The
ALU contains the majority of computation hardware so any non-trivial
computation must happen here. Branches are somewhat of an exception to
this but their computational requirements are relatively low and the
gains in pipeline efficiency were worth the duplication.

  - Memory addresses are computed for loads and stores.
  - All R and I format instructions (except `jr`, `beq`, and loads and
    stores) are executed.

Any results are stored in the EX/MEM latch.

The ALU performs all of these operations without knowing what the data
is for. Calculating memory addresses is just addition; The decision
about what to do with the data was made during the Decode stage.

# Memory

During the memory stage, all memory accesses are resolved. At this
point, it is just loads and stores.

The result of a load operation is stored in the MEM/WB latch.

# Writeback

During the writeback stage, register values are written back into the
register file.
