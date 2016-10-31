# Project description

## Motivation

This project&mdash;tentatively named **> Prompt** *("greater prompt")*&mdash;aims
to be a proof of concept for a Domain Specific Language (DSL) that replaces the
loosely structured and arduous task of describing theatrical cues and their
accompanying locations in a theater prompt book's script.

After stage managing several large productions with many individual cue sheets
being provided by different lighting designers, sound designers, projection
designers, and scenic designers, I began brainstorming an alternate way to
capture this information. Paired with a digitized script, > Prompt would
serve to unify this process and make it more efficient.

### What's a Prompt Book?

For live theater productions, stage managers produce and use a *prompt book*
that includes actor blocking<sup>1</sup>, lighting, sound, and scenic cues<sup>2</sup>.

Wikipedia nicely describes the essence of a prompt book:

> The prompt book, also called transcript, the bible or sometimes simply
> "the book," is the copy of a production script that contains the information
> necessary to create a theatrical production from the ground up. It is a
> compilation of all blocking, business, light, speech and sound cues, lists of
> properties, drawings of the set, contact information for the cast and crew,
> and any other relevant information that might be necessary to help the
> production run smoothly and nicely.

While there are many important components of the prompt book, this project
aims to help stage manager's digitze their cue notes making them searchable,
summarizable, and editable for not only the stage manager, but the rest of the
production team&mdash;including the designers who may alter cues many times
before deciding on a final position for the cue. In the below picture, on
the right side, you can see how these cues are traditionally recorded: in pencil
on paper in the margin of the script:

![Prompt Book Example](https://lifeinthethe8tre.files.wordpress.com/2015/07/img_4634.jpg)

During a production, *each* of the designers will create cue sheets that
look something like:

| Cue # | Page # | Cue Name/Description | Location                 |
|-------|--------|----------------------|--------------------------|
| 0.5   | 0      | House to Half        | after House closes       |
| 0.75  | 0      | Blackout             | 5 second follow          |
| …     | …      | …                    | …                        |
| 247.0 | 86     | Blackout             | Audrey: "…all was well." |      

For a standard production there will likely exist such a cue sheet independently
for scenic transitions, lights, and sound. The stage manager merges all the cues
into the prompt book's script and works with the designers to move their exact
position around as the designers watch the production rehearse.

Not only is this inconvenient, but it can create a disconnect between what the
designer thinks the cue is and what finally ends up in the prompt book; as they
adjust cues, if they are not careful to update their respective cue sheets, the
individual cues may be out of sync.

### Why > Prompt?

By creating a digital and semantic way to describe the cues, individual "cue sheets"
could be automatically merged into a digital script and allow for edits to be
propogated to/from the prompt book layout and the individual cue sheets. With
a fully developed system, cues could be edited in realtime by multiple people
and be searchable. There would be no need to flip through the script to see where
that cue at line "…all was well" occurs or what it says. During a rehearsal, if
a designer says take it back to cue 47, the stage manager would instantly be able
to find the page saving time and page flipping. In an ideal world, a nice GUI
would allow the stage manager and production team to easily interact with the
script and generate individualized cue sheets.

Although there is no standardized cue format, *most* designers will have a
procedural way of describing the common details of a cue (number, page, desciption,
and location), so it seems appropriate to formalize this into a DSL that could
efficiently capture this information in standarized way and be more useable
and extensible for goals like cue sheet generation, distribution, syncing and
prompt book layouting as well as searching.

## Language domain

\> Prompt aims to help stage managers and production designers in the **live
theater domain** and more specifically in the task of cue description,
prompt book, and cue sheet generation. A domain, when compared to its recorded
counterparts&mdash;television and video&mdash;that lacks any tools for doing so
beyond pencil and paper or annotating PDFs with clunky software.

Cue generation and description is a vital component of live theater. The work done
with cue sheets and prompt books effects all people and aspects of a production.
It is essential in mainting the artisitic integretity of traditional shows by
allowing designer visions to be reliably and methodically executed from performance
to performance.

Because the cue description language when implemented will require a digitized
version of the script to produce more meaningful output, current script writing
software such as [Celtx](https://www.celtx.com/index.html) will be used to
influence the valid components of a script (i.e. acts, scenes, stage direction,
parentheticals, dialogue, etc.)

## Language design

\> Prompt's overall design will aim to be a near-natural language that maximizes
cue precision while minimizing overspecification.

The user should be able to **describe a variety of cue types** (e.g. lighting,
sound, projection, as well as custom cue types) and **specify** with varying degrees
of exactness **where the cue lives** in the script (e.g. top of a page, at a specific
line or word, etc.). The user should also be able to **assign each cue a number
and state**: many times stage managers will right in a *standby* for cue X as well
as a *GO* call for cue X. There should also be the ability to **group cues to go
at once**; for example, if one wanted to cue lights and sound at the same time.
The cue notation should allow for comments/notes; however, it should always be
preferred to express patterns within the languge itself. In other words, since
calling a cue with a visual prompt is a common pattern, it would be best to express
this with a language keyword as opposed to simply leaving this in a comment.

This DSL fits under the computational model of a **data interpretation** since the
language simply describes the positions and relationship of cues to one another.
When a program runs, each cue will be grouped with other cues that it should
be called with and produce a master cue sheet as well as several breakdown
versions that divide the cues into individual cue sheets for each department.

As it attempts to group cues together, it may find a user has duplicated cue
numbers or put a *standby* for a cue after a *go* for that cue which would be
incorrect and create an error. The user would realize this through textual messages
specifying the cue number and conflicting situation. In a final version in which
a GUI exists, it would simply highlight the faulty cues.

The langugae will be designed in such a way, where you could write something
along the lines of "Cue X goes when Kelly says '…let's go' in Act I, Scene 2"
and at runtime the exact location could be resolved by searching through the
script; this could create ambiguous definitions in which the compiler would
complain and prompt the user to resolve the ambiguity. Although some may see this
as a flaw in the langugae design, I think "placement inference" would be a useful
feature since it (1) creates a more natural sounding cue description and (2)
reduces the need to overspecify.

It should be easy to describe cues and create custom "departments", but be difficult
enough to define custom departments that people are encouraged to keep it focused.
It should be impossible to describe blocking notes of the actors in this language.
It should be easy to reorder and renumber cues. Perhaps this happens through not
allowing the user to specify numbers, but having them generated at runtime similarly
to how Markdown numbers ordered lists.
