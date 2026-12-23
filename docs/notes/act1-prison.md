# Act 1, the prison: places, prompts and the first fights

Measured in `sp_prison_p` with the port's control channel, in engine units (x, y). `tools/combat_route.py` of the port
plays this stretch.

## The way

- The opening ends with Marcus in cover near (-760, 1190). To the yard: (-922, 1124), (-1002, 1420), (-1123, 1936), the
  jammed door at (-1252, 2325).
- Beyond the door, through the cell room to the yard: (-1253, 2637), (-1669, 2727), (-1752, 3104), (-1377, 3350),
  (-1034, 3530), and cover at (-1034, 3640), where the first drones engage.
- The yard holds four drones: two near (-1470, 4830) and (-1630, 4550), and two on the balcony near (-3195, 5550 to
  5850), about 600 units higher.
- After that fight Dom walks to about (-1447, 6504) and radios "Six-Four, we are moving to your location". Cover and a
  wall block the straight way to him from the yard.
- Walking on toward Dom starts the door breach: three drones, in cover near (-1098, 8198), (-1036, 7579), (-1703, 7592)
  and (-2190, 7675), move between those spots.

Checkpoints: the yard's respawns Marcus at (-1606, 2573); `WarCheckpoint_3` of `SP_Prison_S05_Scripting` in cover at
(-2308, 7920).

## Prompts

- A tutorial prompt holds Marcus until its button is held under it, and comes up some seconds after its trigger. The
  game's clocks run on meanwhile.
- "Choose path" stands at (-317, 1106); LT takes the combat path.
- The points-of-interest prompt (Y), near (-1017, 1360), held him in one run and not in later ones.
- At the jammed door the objectives prompt (LB) follows about 20 seconds of radio talk. The kick (X) is offered only
  after LB is released, and an X pressed while the objectives are still closing is lost.
- In the yard's first cover the cover prompt (A) holds the trigger. The revive prompt, when a squad mate is down,
  ignores stick and trigger until A.
- After death "Objective Failed" has Load Last Checkpoint selected; A takes it.

## Cover and fighting

- A mantle is crossed with the stick toward the far side: A takes cover, A again crosses.
- A pressed while the view faces away from a slot's cover slides Marcus up to 300 units on to cover in the view's
  direction. Turning to the slot's yaw first takes the slot's own cover.
- D-pad right held the rifle, down the pistol. RB reloads.
- Six-round Lancer bursts from 1,100 units or more took 0 to 22 health from a drone, against 31 to 60 at 700. A drone
  that charged went from 684 to 148 units in 3 seconds and took 112 of Marcus's health in one hit at 295.
