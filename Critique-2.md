Critique by: Farhan

This critique, I'll focus on the syntax that you came up with in the Design and Implementation assignment.  Overall, I really like the syntax that you'd come up with.  My first impressions are that it's very organized and human-readable.  

As someone who is completely unfamiliar with theatre cues and theatre in general, I very quickly picked up on what the language was trying to specify and state.  Furthermore, it feels like it is not a language that is catered only to programmers. I would think that this would be easily understandable by someone working in theatre that had no programming experience, though this could be a biased opinion since I do have a programming background.  

What I really like about this syntax is the order in which things are defined.  I like that characters and departments are declared at the very top, and labeled clearly since these are used in almost every line of the code, making the code very unambiguous.  For example, having `#LX - Lighting` defined explicitly makes the rest of the code very clear.

Something I would improve is the `|` character, and the `->` arrow at the start of every line.  It seems that these don't provide any semantic value or don't really contribute anything to a reader's understanding of the program.  You mention that the `|` character is to indicate cues that will be executed at the same time.  However, it seems that all cues attached to a particular prompt are inherently executed simultaneously.  So, having whitespace instead of the `|->` would probably remove unnecessary characters from the language and effort on the user's end.

Another thing we talked about is whether users should be forced to specify cue numbers for each cue.  Instead of having `{--   }` for some cues, having `{Some number}` would be easier to implement and less confusing for people referencing cues.  By forcing a user to specify the cue numbers, it's no extra work for you to assign numbers and there's no potential ambiguity from cues being numbered differently for different people.

Otherwise, I like the syntax a lot!  Having some of this implemented in code this week would be a good goal for this week.  