# Language design and implementation overview

## Language design

For > Prompt, users will type the external DSL into a plain text file and then
run a command line tool with the file and the digitized script as input. If
there are errors or ambigous placement inferences (i.e. the cue with the user
specified parameters could not be placed deterministically into its location),
they will be printed out to the user or, if in interactive mode and the only
errors that exist are ambigous placement inferences, the user will be prompted
to enter additional information to resolve the issue. As output, the user will
see a git-like contextual view in which their cues from the input file appear
inline with the surrounding dialogue/action. In an ideal implementation of this
project, the command-line tool would be replaced with a purpose-built editor
hiding aways syntax and making it a more visual langugae.

At the center my implementation lays a digitized script that is roughly broken
up as follows:

```
Title
Acts
  Title
  Scenes
    Stage Direction
    [Dialogue | Parentheticals ]
```

where `Dialogue` has a `Speaker :: Character` and `word :: [String]` The cues
are stored in an analagous data structure (at a high-level).

In my langugae, there are no traditional control structures, but there are
grouping semantics. In the following block:

```
|-> #LX {123.000} STBY "Optional comment..."
|-> #SD {-      } GO   "Optional comment..."
|-> #BS {-      } GO   "Optional comment..."
```

the `|`s indicate that the three of these cues are all meant to be triggered at
the same time. Each cue or cue group is attached to a prompt delimited by the `$`:

```
$ (visual) "Curtain Raises"
```

The user can make these prompts specific (like specifyng a character's line
with the potential syntax of `$ (line) @CECIL:"...Harvey Mudd College was founded..."`)
or they can be visual cues.

The user can declare character variables to refer to in their comments or cues
with the `@` symbol; a character will be required to have a `(line)` type cue.
Custom Departments can be declared with the `#` symbol. Although this is the proposed
syntax, I'm interested in hearing what others have to say and I'm sure it will
evolve as I delve into the project more.

## Example computations

```
Characters:
  @SARAH
  @CECIL

Departments:
  #LX - Lighting
  #SD - Sound
  #BS - Backstage

Act 1:
  Scene 1:

    $ (visual) "Curtain Raises"
    |-> #LX {123.000} STBY "Optional comment....."
    |-> #SD {-      } GO   "Optional comment....."
    |-> #BS {-      } GO   "Optional comment....."

    $ (line) @CECIL:"...Harvey Mudd College was founded..."
    |-> #LX {-      } GO   "Optional comment....."

  Scene 2:

    $ (visual) @ATHENA:ENTR
    |-> #LX {-      } STBY

    $ (line) @CECIL:"...Pomona College was founded..."
    |-> #LX {-      } GO   "Optional comment....."

    $ (visual) @ATHENA:EXIT
    |-> #LX {-      } STBY
```

In the above example, the user has defined a play with chracters, departments,
and many cues. When the program runs, each cue gets resolved to precise place
in the digital script. Groups of cues will structurally reamin together&mdash;
the syntax illustrates this nicely&mdash;making it easy to process. As the
cues are being resolved to locations in the script, it may prompt the user
to specify more information or resolve a missing `GO`/`STBY` combo. The overall
computational model is that of data interpretaion.

The user specifies cues and their links&mdash;be it to other cues or rooted in
the script&mdash;and this information is eventually coupled with the script.

## Language implementation

After experimenting with several langugaes (Haskell, JavaScript with FlowType,
Scala, and Java), I've decided to go with Haskell since its typing system
is very well-suited for the style of this project.

I was originally planning on using JavaScript/Node.JS, but was unsatisfied with
the typing libraries and vanilla JavaScript suffers when it comes to refactorability.

Because I wanted the syntax to be easy to parse by a human, I've determined
an external DSL is required. (See the above example&mdash;I can't imagine that
as an internal langugae.) I will likely use the Alex/Happy parser generator
to handle parsing, use records and data types for my AST as well as the command
line functionality. If I get to a presentation layer, I will likely output my
program in a seriealized form that would be easy to work with in JavaScript&mdash;
time permitting.
