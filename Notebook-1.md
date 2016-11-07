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

While thinking about my "ideal demo" I jumped ahead of myself and stated conflating
the presentation layer DSL and the actual implementation. Since I'd like to eventually
create a web app and am familiar with JavaScript and Node.js, I invested quite a
bit of time this week in trying to get FlowType to work for my purposes. (FlowType
is a layer on top of JavaScript that allows you to type-annotate your JS.) After
using it to try to code up the AST for my project and some experiments with its,
typing system, I have decided that it would be best for me to go back to using
Haskell AST I had started. I think my comfort with the langugae will help serve
my goals in this project well in which I want to create a working prototype
that I could come back to later. Realisticlly, reflecting on my timeline, creating
a web app, is likely outside the scope of this project; perhaps what I will do
is have all the backend done by Haskell and then serialize it into a format that
I could layout nicely in a web page&mdash;it won't be interactive as I imagined,
but I think its the safer use of my time.

This week, I've also spent time examining my old prompt books and cue sheets
from designers to try to determine the basic features I will need beyond what I
had originally thought about to allow them to be expressive.
(More details: [[Design and Implementation entry|Design-and-Implementation]])
One thing I noticied, is designers really like specific cue numbers formatted
in unique ways. For instance, some designers will use the first two digits
of their cue number to correspond the page number and then the latter parts to
correspon to the percentage of the way down the page the cue should roughly
appear. Since this was not someting, I had originally though about it was a good
excersize and use of time to look through the books. Another thing I noticed is
that prompt books will rarely list the cues that are on timed follows if they
are in regards to lighting since it would simply be preprogrammed and not called.
With this in mind, I will plan to add different options for including/excluding
cues from summaries.

This week I also began looking into a parsing library to use for my project. I
originally thought I would write my own, but using a library will (1) force me
to learn a new technology and method (parser generators vs. parser combinators)
and (2) help me avoid reimplementing the wheel on a time crunch. After playing
with Parsec, I decided to experiment with the [Alex/Happy](https://leanpub.com/alexandhappy/read)
library which takes the generational approach. After dertermining the grammar for
my langugae, I'm confident that this solution will be a suitable choice for the
project. Getting the syntax right with the regex will likely be challenging, but
doable.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Settling on a syntax and trying to implement it is of utmost importance at this
point. I have spent time researching and thinking but have not made as much
concrete progress as I would have liked.

I was trying to get FlowType working in a more strict manner than I think it was
meant to and this stifled my progress.

**What questions do you have for your critique partners? How can they best help
you?**

After taking a look at the syntax in the [[Design and Implementation|Design-and-Implementation]]
what are your thoughts? Is it too complicated or is it visually parseable by
a human. The idea is to force the syntax to reflect the overall structure.

What parsing libraries have you used? Do you have any tips for using parser
generators?

In this next week, I would like some help with syntax decisions and determining
if the verbosity outweighs convenience in the name of readability.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

+ ~2.5 hours class time working on critiques and ASTs with FlowType
+ ~2 hours more expermental FlowType and attempting to get JavaScript parsing libraries
+ ~1 hours with Haskell experimentation including looking through different parsing
    libraries
+ ~1 hour looking through example prompt books for cues
+ ~1 hour brainstorming syntax ideas
+ ~2 hours documenting and generating feedback

In the coming week, I think I will plan to spend more of my time making concrete
progress versus research and brainstorming. I think both of these are important,
but in order to meet the milestones this is imperative.
