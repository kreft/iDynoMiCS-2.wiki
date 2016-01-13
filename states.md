
# naming convention

## predefined names
Hashtag states (#state) are used to assign a set of essential states. These
states are used deep in the inner workings of iDynoMiCS and *always* refer to
the same type of thing independent of what type of agent it is (for example the 
bounding box of an agent/object). If the hashtag state is not applicable for the
agent it does not need to be set (for example if the agent is not located or if 
the agent has no body, it also has no bounding box). You should never create a 
new state starting with the hashtag (#). You can find a list of these hashtag 
statenames bellow, notice that this list is subject to change while iDynoMiCS is 
in development.

## capitalization 
Write the first letters of words in state names with a capital letter with
exception of the first word ( stateNamesLikeThis ). similar to public variables
in iDynoMiCS code.

### rules
1. Only use #stateName for predefined hashtag states.
2. Write in camelback notation starting with a lowercase letter (stateName).

## hashtag statenames
| name | description |
| --- | --- |
| #body | the body object of an agent |
| #boundingSides | the side lengths of an objects bounding box (x,y,z) |
| #boundingLower | the 'lower' corner of the bounding box (x,y,z always smallest values). |

.. developing