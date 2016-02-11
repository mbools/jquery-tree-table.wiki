I'm writing a Meteor app that requires a table with a tree structure in one column. Meteor is highly data reactive and there was a distinct possibility that the table's content would change. One solution would be to ignore any general solution and just use Meteor templates. This was unsatisfying since there are a lot of applications for a good table tree solution.

Looking at existing solutions, none really did what I wanted. Hence this solution.

Admittedly tying it to JQuery means users have to use JQuery, but I figure that JQuery's ubiquity makes for a _much_ broader user-base than Meteor, at the moment :)