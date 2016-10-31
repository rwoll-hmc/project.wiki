# Project plan

## Language evaluation

To evaluate my langugae goals and accomplishments, I will rely on feedback
from stage managers and peers in the theater domain who are the target audience
for > Prompt as well as take a reflective approach: at every stage I will make
an effort to examine if my implementation aligns with my initial design plan
for the langugae or if I've simplified or allowde feature-creep to happen. Some
of this process will also rely on my critique partners judging how well the goal
and implementation align.

To ensure good code quality, I will write unit tests with every stage of the
project (in JUnit, HUnit, or Mocha depending on which langugae I choose) as well
as use automated code linters (HLint, Eslint, etc.) to ensure that the code meets
style standards. If I decide to use JavaScript/Node.js, I will use FlowType to
enforce writing easily refactorable code. (At the very least, I will use a standardized
commenting annotation library that systematically specifies types and a function
arguments.)

Since we will be using GitHub which supports hooks, I will set up a TravisCI
instance that will automatically run testers and linters to ensure compliance
with every push.

## Implementation plan

- Choose Host Languguage and Write Sample Program(s): Thursday, November 3 @ 11:59pm Pacific
- Language design and implementation overview: Sunday, November 6 @ 11:59pm Pacific.
- Partial Grammar for Language: Monday, November 7 @ 11:59pm Pacific
- Complete Digital script representation: Tuesday, November 8 @ 11:59pm Pacific
  - Since the DSL langugae implementation will rely on having a digital representation
    of a script, this is a crucial task.
- Support Generic Cue Types at Starts of Scenes: Thursday, November 10 @ 11:50pm Pacific
- Support Multiple Cue Types ("sby" and "go") and Allow for Linked Cues: Friday, November 11 @ 11:59pm Pacific
- Generate Summary Views based on Cues: Sunday, November 13 @ 11:59pm Pacific
  - This should be modeled after how a git diff looks: contextual part of the
    script along with the cue information.
- Fuzzy location description: Thursday, November 17th @ 11:59pm Pacific
  - Create implementation backing to allow user to specify location of the script
    through matching a part of a line, a scene, and act number.
- Create implementation to resolve vague "location inference": Saturday, November 19 @ 11:59pm Pacific.
- Preliminary evaluation: Sunday, November 20 @ 11:59pm Pacific.
- Add custom departments implementation: Thursday, November 24th @ 11:59 pm Pacific.
- GUI output if time allows: November 24th - December 1
- GUI resolution and langugae input: December 1 - December 9
- Final product: Friday, December 9 @ 11:59pm Pacific.
- Final product: Friday, December 9 @ 11:59pm Pacific.
- Final write-up: Friday, December 9 @ 11:59pm Pacific.
- Demo / Presentation: Wednesday, December 14, 2–5pm Pacific.

## Contingency plan

While attempting to do this, I imagine possibly needing to refactor code if
design changes in the langugae. This is both costly and frustrating, so I will
aim to have a thought out design whose implementation keeps refactoring in mind&mdash;refactoring
is inevitable as the project grows in scope. Although, I have dedicated the last
portion of time to complete a GUI, this can be seen as a "stretch" goal and may
be dropped if I have not implemented all the features of my languge yet. I think
this provides enough buffer to allow for some obstacles and points of getting
stuck.

No matter what langugae I choose, there will be somewhat of a learning curve to
getting external libraries to work which I imagine using. To avoid wasting time,
I will prefer libraries with good documentation or community forums.

If I notice myself not meeting my goals, I will reflect and determine whether
that is a lack of effort or technical challenge and adjust accordingly by alloting
more time for this project or re-structuring my goals if they are not well-scoped,
respectively.

In terms of getting feedback on the langugae from end-users, I imagine it being
a challenge due to people's availability, so I may have to rely on classmates
more than stage managers/designers than originally planned.

I know I am susceptible to feature-creep, so I will continuously monitor my
implementation vs. goals/design document to ensure they are not diverging and
adjust accordingly.
