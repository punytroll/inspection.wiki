It seems as if a rewrite of the _inspection_ project is lurking just around the corner. The project has come to an impasse because I have been combining and interlacing different approaches to describing file formats.

# Conceptual possibilites

Describing file formats is **the** constitutive idea and foundation of the _inspection_ project. Persistently stored file format descriptions are the driving force of the project and thus the way they are formulated principally informs and shapes its architecture. It is therefore imperative to get this as clean and conceptually sound as possible!

### Describing file formats can be done in two different ways:

1. The first approach is a procedural one. An automated file reading system would be given an ordered list of step-by-step instructions about where to go and what to read and what to calculate. By following these instructions, from top to bottom, every piece of relevant information would be read from the file. Additional data in the file that is not reached by following these instructions, would be of no interest for the system.

2. The second approach is a declarative one. An automated file reading system would be given a structural description of the contents of the file, one field after the other, ordered and possibly hierarchically structured, as they would appear in the file. Any additional "in-between" data, even if deemed irrelevant, would still need to be described in the file format description if only to allow controlled ignoring.

# How did we get here?

Intrinsically, reading a file is a sequential process. It is performed by a computer and by its very nature must be performed step by step. The intuitive way of the procedural method, makes it so tempting to follow this path. This is how any programmer would start implementing a reader for a new file format. "First things first, then seconds ..."! The procedural description automatically includes all knowledge about dependencies between different parts of the file. If, for example, the description contains instructions for reading an integer and then reading as many integers again, it is clear how to read this array without thinking about the dependency between these two fields - it is implicitly given by the order of instructions. If ever the instructions were to reference a value that had not been read or calculated by a previous operation, it would be fair to call the file format description erroneous.

That is, how _inspection_ started. By analysing a particular file specification and considering the data dependencies therein, I created a sequence of steps that had to be performed. These steps lent themselves naturally to being written down as functions and thus, currently, the _inspection_ kernel does nothing more than executing a series of functions thereby stepping through the structure of the input file.

It is the intent of the _inspection_ project to make the structure of a file visible by presenting the hierarchy of fields to the user - either on the command line or, later maybe, in a graphical interface. However, a procedural description of a file format is inherently "flat": in itself, it doesn't convey information about the structure or hierarchy. This necessitates an **additional** description alongside, side-by-side, or interlacing the procedural description.

Fortunately, functions **can** convey hierarchy by way of the function call graph. Calling another function then takes on the meaning of adding a sub field to the one that is currently being processed. This is still a quite natural and easy to understand solution and it is what is currently being done: using only one tool, we can represent the hierarchical structure of the file as well as the interdependencies of the data fields. Both descriptions are given in the same document (one code file) with one tool (functions) and, unfortunately, quite often, their interests conflict!

# Feature for the future

Another feature that I really want in the _inspection_ project, is the ability to open a huge file (i.e. a video file) and have the system present a cursory glance over the file content by presenting the top-level fields in the hierarchy. Only by "opening" these top-level fields would the user be able to drill down into the details of the file, right down to the bits. It would be unreasonable to the point of unusable, to read the whole file with **every** detail, represent the complete hierarchical structure in memory, and only **then** allow the user any interaction. In time as well as in memory, this approach gets out of hand beyond just a few megabytes of data.

The only way to make this possible is to transform the procedural description into some form that allows skipping parts. I call this sparse parsing, because even though it is meant to skim over a lot of data, it still needs to process some data as well. Positions and lengths need to be read or calculated, and special markers may need to be scanned for. However, having a procedural description of a file format interlaced with a description of the resulting hierarchy, it would take a lot of analysis, to find out how to "skip" data ranges and find those top-level fields. I haven't started implementing ideads for this but I always dreaded going forward on this idea, because it seems to difficult.

# The alternative

Starting from a structural file format description, it is the responsibility of the automated file reading system, to detect dependencies between these fields and generate an execution plan. It should also be possible to degenerate this general execution plan to the **fastest** execution plan, which just finds the positions and lengths of the top-level fields. And if it is possible to **degenerate** a general plan to a fastest plan, it should certainly be possible to **generate** the fastest plan on the fly.

# Execution plan

But what is an execution plan? Currently, the execution plan is implicitly given by the file format description that is basically structural information about sequences and nestings of fields. Implicitly, this description is giving rise to the procedural information, merely by treating the structural pieces as atomic blocks of execution that are processed from top to bottom, regardless of any nesting.

But this is a failed approach, I realize now, simply because it is built on the assumption, that data inside a file is ordered logically from file beginning to file end. When this logical order is broken, it becomes necessary to seek to different positions in the file to retrieve and/or calculate values needed to seek to other positions in the file. Thus, this approach MUST sacrifice its structural basis and employ tricks to prioritize the reading order over the structural description.

What is really needed is a simple, linear execution plan. Not linear and simple as in a one dimensional list of steps to follow, because file formats generally are not that easy. Rather, a sort of "program", that can be followed, top to bottom, telling an execution engine where to seek in the file, what to read and what to calculate. It will require conditional execution and loops, because that is how files are built. It will require variables, because the calculation of a new seek position may depend on a number of input values, which need to be referenced by the program.
