Critique by: Tiffany Fong

Lots of good progress here! I especially like how you are minimizing the syntax so users don't need to memorize what all the special symbols mean. I do have one question. Will you require users to specify cue numbers? If so, I would suggest removing the curly braces so there are as few special symbols as possible.

Current:
```
#LX {123.000} STBY "Optional comment....."
```

Suggestion:
```
#LX 123.000 STBY "Optional comment....."
```

Side note: how many significant digits must a cue number have?

In class, I mentioned that there is currently no way to distinguish duplicate lines. One suggestion was to add a parameter for the first/second/etc. occurrence of a duplicate line (or line number in the play, if it exists). Even so, the user might forget to specify which occurrence to use, so there should still be error-handling.

Suggestion:
```
(line) @CECIL:"...Harvey Mudd College was founded..." (2)
```

> What is the minimum amount of feature implementation you would like to see to get a better sense of the project?

I think parsing `#LX {123.000} GO   "Optional comment....."` and putting it in the prompt book is most important. Next would be `(line) @CECIL:"...Harvey Mudd College was founded..."`. However, there seems to be a lot of "systems" work in finding the correct line (and duplicates). If the play has line numbers, it might be easier to make your DSL work for line numbers (`(line) 223`) first and then figure out the characters and dialogue. 


> Do you have any suggestions on refactoring the parser to use an `Either` datatype for better error passing?

Apparently Scala has [Either](http://www.scala-lang.org/api/2.9.3/scala/Either.html) data types, too. In Scala's example, it looks like you try to do something, but if it fails, return a different data type. I don't use `Either` in my DSL since Scala parsers conveniently have a `failure(message: String)` method... Idk how Haskell works, but maybe you can see if you have specific keywords, but if not, return a different data type (maybe an ERROR class with a string message) or fail the parser right there.

