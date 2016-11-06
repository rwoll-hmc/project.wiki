# Design notebook entry

## Last week's critique

One focus of Tiffany's critique was the audience of my project; although, I had
alluded to this in my project decription, it was helpful to be explicitly asked
since I spent more time thinking about it especially in relation to how the
user will interact with my DSL. Overall, the DSL is aimed at users who are
comfortable with stage directions and the vocabulary used in theaters. While
this may pose a slight obstacle when someone from outside of the domain looks
at something written in my DSL, I will resolve this by adding a vocabulary list
that is relevant to the keywords in my DSL; the idea is that the syntax and
overall feel of the languge will be very accessible, so once a user learns
the theater vocabulary, the rest will feel natural. I had considered making my
langugae more verbose to mitigate this issue, but I think it is natural for my
DSL to rely on words from its domain.

At this point I don't see myself incorporating Celtx in any way to my project;
while it provides guidance on the standard components of a script (which was
helpful in determining what the structure of my AST for a "script" was), Celtx as a
product is contained in a Web App that I don't foresee integrating with. If I
get to the point in my project where I can add a visual interface, I will find
inspiration from Celtx in the presentation layer, but it will be fundamentally
different.

Last week, I was not ready to concretly describe the input and output beyound
the "dream demo", however, in this weeks [[Design and Implementation entry|Design-and-Implementation]]
I provide more details. The short answer, however, is the input by the user
will be a digitzed script file, a cue sheet where they have used my external
DSL to define all the cues, and then the output will be either a text file that
contains contextual lines with the cue that should be near it or an interactive
CLI program where the user can step through the cues which will show parts of
the script "highlighted" and the next cue.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
