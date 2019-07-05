AI action should be on base of goals, wages and risk calculation.

Goal should be divided on scenarios and small peaces goals.
Wage is a system of goal prioritize.
Risk allow to modify wage to decide of this what should be/shouldn't be done.

Small action goals are small possible actions:
 - bombard structure
 - bombard board
 - create squad of bombers
 - create squad of fighters
 - create mixed squad
 - not create squad (wait for some case)
 - attack enemy's squad

By using small action goals bigger scenario goals may take an action.
Scenario goals:
 - take control on selected structure (with some conditions. f.e. Fort/Bunker need to be bombarded before board move)
 - destroy selected structure
 - simulate attack and flee to take enemy squad/weak possible squad for another goal
 - eliminate as many as possible of bombers (bomber's hunter)
 - take control on Fort
 - take control on HQ
 - protect structure before controlling by enemy

Main goals:
 - Win as take control on HQ but it may be to weak enemy so much, that he couldn't take any of reasonable action


Some decisions:
 - protect squad of bombers with using fighters
 - use more than one bomber to put bigger damages
 - use more squads with smaller number of bombers to bigger range of attack
 - should be more offensive or defensive

The plan is:
 - create small action goals
 - put small actions on the list
 - prioritize the list (AI should do this in future by wages)
 - build some scenario goals as a list of action goals
 - build a list of small action goals but with connection to global goal

The vision

Should be an action keeper for AI.
Keeper should have a dedicated container for every AI player.
Keeper should listen on some game signals (events).
On base of game signal-event decision process and prioritize may be done.
Actions are defensive and offensive. Should be planned in parallel. So - one or more actions can be on the plan.
There should be the limit of possible actions.
Action should be assigned to goal.
AI should be some time impact - level of lazy, to not set up order to quick (be more human-able).
Some settings per AI. For example - danger of board distance from some important structures.

List of events
- Register enemy plane in sight.
- Register board status change.
- Timeout to generate some goals.