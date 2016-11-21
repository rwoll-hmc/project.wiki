*Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?*

To evaluate the design or my language I have had peers attempt to rewrite cues
that were in prompt book into the syntax of my language. In other words,
I had them write the program that would produce the result they were looking at.

From observing people attempt to write the programs it appears as if it is straight
forward and intuitive with the syntax. In the iteration of my language with character
delimiters (read: not whitespace), it seemed that people with previous experience with
programming had an easier time writing the program, but once it was converted to be
whitespace sensitive, it was easy for all.

Previous experience with writing cues the traditional way did not seem to have an impact
on the test user's ability to easily write a program.

---

*What works well? What are you particularly pleased with?*

In all honesty, I'm pleased with the final syntax I chose. It is both easy to write and read&mdash;a tricky
combo to get correct. It's ease for both programmers and beginners is welcomed and essential to the success
of the project.

---

*What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?*


The parser could be improved to include specific errors of what went wrong and where it went wrong. Currently, it only says that something went wrong. By adding errors, it could make the user's experience much better when they
are composing cue sheets&mdash;especially for the first time.

---

*Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?*

Unfortunately, I've relied mostly on manual testing, but hope to get some unit tests written as
I implement more of the project. Based on user feedback, I decided to make the language whitespace sensitive.

---

*Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?*

Converting the parser to be whitespace sensitive and implement error handling correctly is proving to
be difficult since I did not end up using a parsing library. Originally, I did not want to require the user
to manually number cues, but trying to figure out the workflow for auto generated numbering made me rethink
this choice. Ultimately, I decided that it was better to only allow for custom numbering since designers
have various schemes they use to number each cue and it is nice to give cues a canonical number to refer
to from iteration to iteration.

---

*What's left to accomplish before the end of the project?*

Although I have very much settled on a syntax, much of the promised functionality is not in its final state. In the next few weeks, I will complete the parser to support the full spec and add the backend to support the language so it can produce the git-diff-like view of the script in which a cue appears after a snippet of text that gives it context.

---

*If you worked as a pair, describe how you have divided your labor and whether that division has worked well.*

Not applicable.