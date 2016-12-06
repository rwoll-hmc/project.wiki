Critique by: Tiffany Fong

This project looks very impressive! I really like how there is a lot of functionality packed into one DSL, and yet a non-Haskell person can easily use it. 

In class, you said you wanted to clean the command-line interface, add documentation, and implement pretty printers for this week. But you have lots of future (more time-consuming) ideas, and it might be good to document that somewhere so you don't forget in the future.

> After looking through the README, are you able to get the project up and running?

Yes, thanks for including instructions on how to install cabal and haskell.

> What do you think about the types of errors? Are the constructors self-explanatory as I claim?

Most of the errors are reasonable and specific enough to be helpful to the user. 
I would suggest changing some names: `NoMatchError` to `NoMatchCueError` and `AmbiguousError` to `AmbiguousCueError`. The error names are long anyway, so adding a few characters won't hurt.

I thought that `UndeclaredCharacterError` and `UnknownTargetCharacterError` were the same, unless character names permute through different scripts. But I inferred that one program run handles one script/prompt book, so an unknown character looks like an undeclared character to me.

What makes something "out of order"? I think these "out of order or XXX" errors should be separated into two errors so that they're more specific.


> What do you think of the LaTeX output?

Although I can run the program successfully, I'm having trouble with the LaTeX output. 

I don't like how all the LaTeX is on one line, and I think that's why my LaTeX editor is complaining (buffer error).
