# Introduction

Data General Assembler is an assembler for the Data General Nova and Eclipse family of 16-bit minicomputers. It is designed to provide compatibility with historic instruction encodings, while providing modern conveniences enabled with modern compute power.

At present, it is compatible with the following architectures:
1. Nova 1/2
1. Nova 3
1. Nova 4
1. Eclipse S/140

Differences in encodings between these systems is handled based on the command line flags passed to the assembler.

This manual documents how to structure assembly programs, to be used by Data General Assembler. It is not a CPU reference - for that use the reference manuals for the CPU of interest - [Eclipse S/140](https://bitsavers.org/pdf/dg/eclipse/014-000642-02_S140_PgmrRef_Apr81.pdf).

This manual also doesn't seek to be a tutorial on how to program a Data General machine. We have included some architectural details on the programming model, as a reference to the user, but teaching the user how to write software for the Nova or Eclipse line of computers is beyond the scope of this wiki. If you are using this assembler, chances are you'll be able to teach yourself using the reference manuals anyway.