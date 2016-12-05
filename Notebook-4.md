# Design notebook entry

## Last week's critique

In Farhan's critique last week, he mentioned that line numbers where there is
an error would likely be enough to help the user correct any issue given the 
conciseness of the language. In my realized implementation (to date) parse
errors are given at the line/column level (*thanks Parsec!*) and all other 
errors (like undeclared variables, duplicately declared variables, etc.) are
given at the block level. In a future implementation I would like to add line/column
numbers for these errors, but it would require a major refactor of the IR that 
I don't foresee being worth it at this point. As Farhan pointed out, each line is
short enough, so getting the user to look there with a thoughtful error message
should do.

As far as inputing the original script, currently it is compiled into the executable
with a sample. I'm working on script to scrape digitized scripts in XML/TEI format from
Folger, but I will likely only include some precompile versions at this point. For the
demo, I will be using a digitized version of Hamlet.

The executable is run over a users cue sheet in my DSLs syntax and then it outputs a LaTeX
version of the script with cue notes in the margins. The `.tex` file can easily be compiled
to get a PDF. My plan is to auto call `latexmk` on the outputted `.tex` file with a command-line
option to turn this auto generation off since it is possible that a system doesn't have LaTeX 
installed.

## Description

In the past week, I have dedicated a lot of time to this project and made major changes
highlighted below:

* __Refactored ASTs__: There are now two major IRs of the DSL. The first whose types are prefixed
  with `Cue` is the representation that has a 1-to-1 relationship with the user input. In other words,
  it allows for undeclared variables, duplicated variables, duplicated targets, etc. The second whose
  type are prefixed with `Prompt` uses `Map`s everywhere to reduce duplication. There is a function
  `transpile` that translates from the former to the latter. The former is used to embody the parsed
  input while the latter is used to encapsulate a serialized script both in it's original form along
  with the annotations derived from the DSL cuesheet.
* __Whitespace Sensitivity__: In order to force the user to write clean, concise cuesheets that
  can be read in raw form without compiling, I have opted to make the cuesheet DSL extremely
  whitespace sensitive down to spaces between words. I think this is definitely an interesting
  choice, but a good one. While it limits flexibility, it increases readability.
* __Comments__: Comments can only no appear at the cue level and not the cue group level.
* __Cue Numbering__: Cue numbering has been converted to only use integers. This I would say
  is likely a drawback, but can be reversed in a future iteration to use floats. The implementation
  gets a bit more complicated.
* __Errors__: I added many errors the language in addition to parse errors
   
  ```haskell
  NoMatchError                         -- | ^ User specified a cue that has no match in the script
  AmbiguousError                       -- | ^ User specified a cue that has more than 1 matches in the script
  DuplicateCharacterDeclaration        -- | ^ User defined a character twice
  DuplicateDepartmentDeclaration       -- | ^ User defined a department twice
  UndeclaredCharacterError             -- | ^ User tried to refer to an undeclared character
  UndeclaredDepartmentError            -- | ^ User tried to refer to an undeclared department
  UnkownTargetCharacterError           -- | ^ User tried to refer to a character that is not in the script
  OutOfOrderOrDuplicateActError        -- | ^ User added cues for an Act twice or in the incorrect order
  OutOfOrderOrDuplicateSceneError      -- | ^ User added cues for a Scene twice or in the incorrect order
  ```
* __Disambiguators__: If a user specifies a cue that has multiple possible targets, they 
  will use what is essentially a line number within the scene to disambiguate it; the syntax
  now allows an optional parenthesized integer after a cue group line to specify its location
  more precisely. The `AmbiguousErrror` is returned to the user independently of other cues 
  the define. I chose this globalization since it doesn't make sense for a cue sheet to be relative;
  if it was, inserting or deleting a cue could switch it's placement.
* __LaTeX Output__: The compiled form of a cuesheet and a script is an outputted LaTeX document
  with cues in the margin. They are color coded by `STBY`, `WARN`, `GO` for convenience.
* __Line Level Cue Desc.__: The DSL only allows a specification of a cue placed at the line level and
  not at the word/character level. This is a limitation of the implementation and not the DSL itself. The
  implementation would require a very involved data structure to annotate each word; it's doable, but
  outside the scope of this implementation.
* __Haddock Documentation__: All code now has 100% Haddock coverage so someone can hack on the underlining
  implementation.
* __`hfmt`__: All code is reformatted with `hfmt`/`hlint` to be more succinct and pretty.
* __`cabal` used instead of `make`__: Cabal is now used to install/build the project instead of make. This helps
  especially with dependency management and ease of setting up the program.
* __Continuous Integration__: Travis CI automatically runs unit tests with each code push.
* __Components Linked__: All components of the project, from parser to renderer are now linked and working
  in unison to provide a functional end-to-end experience.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

In the next few days, I need to clean up the CLI to allow for better options of
input/output destinations. Currently, this using a combination of `stdin` and
hardcoded destination files. Errors also need to have a pretty printer; although
the error constructors are fairly descriptive themselves, I would like to make
more friendly error messages to the user.

**What questions do you have for your critique partners? How can they best help
you?**

* After looking through the README, are you able to get the project up and running?
* What do you think about the types of errors? Are the constructors self-explanatory
  as I claim?
* What do you think of the LaTeX output?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

In the past week, I've spent __30 - 40 hours__ on this project. I essentially refactored
everything I had up to this point and added the remaining features as well as adding
testing infrastructure and cabal. 
