
# naming convention

## predefined names
1. You should never create a new state starting with the hashtag (#), since
(agent)states with a name that starts with the hashtag # are reserved for
specific states that should always be named identical because they may be used
in parts of iDynoMiCS that are not initiated with flexible state input variables.
You can find a list of these hashtag statenames bellow, notice that this list is
subject to change while iDynoMiCS is in development.

# hashtag statenames
| name | description |
| --- | --- |
| #body | the body object of an agent |
| #boundingSides | the side lengths of an objects bounding box (x,y,z) |
| #boundingLower | the 'lower' corner of the bounding box (x,y,z always smallest
values). |