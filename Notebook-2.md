# Design notebook entry

## Last week's critique

Farhan's feedback regarding syntax was very helpful. As they pointed out, 
the `|->` and `$` symbols are unnecessary and cumbersome for the user. Instead,
it may be better to make my language whitespace sensitive removing the need for
the cumbersome delimeters. In the future, I will incorporate this project if I have
time, but for now will leave the delimters since it makes parsing easier for the
time being. In the future, if the change is made, it's simply a change with
the parsing layer.

## Description

During this past week I spent my time implementing the beginning of the parser
and refactoring my AST to fit better with the language design. Originally, I thought
I was going to use a parser generator library, but after beginning the work with a parser
combinator this week, I will remain on this path.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Getting a runnable program is of utmost importance. In the coming week,
I'm going to leave behind features in favor of creating something that can
be run end to end.

**What questions do you have for your critique partners? How can they best help
you?**

What is the minimum amount of feature implementation you would like to see to get
a better sense of the project?

Do you have any suggestions on refactoring the parser to use an `Either` datatype
for better error passing?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

- 2.5 class hours
- 3 out of class hours figuring out the parser (tried to add Either data types
instead if maybes to encapsulate errors)
