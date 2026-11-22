# Signals and layouts

- Build stops on the right-hand side in the direction of travel.
- **Parked wagons block their signal block.** A train never enters a block with parked wagons. So:
  - Wagons must never stand in the path of trains coming from the network – give every parking track its own block.
  - Where a train couples to wagons across a signal, place its stop a few tiles before the signal and switch on
    *move up to waiting wagons*: it moves up slowly, ignoring the signal.
  - A shunting locomotive needs a free block 16 tiles before the end of the wagons.
- At junctions: chain signal where trains enter, rail signal where they leave – in both directions on tracks used
  both ways.
- Dead-end tracks (loading tracks, turnaround) work well for shunting: wagons are always pushed in.

## Transfer yard (from the large network scenario)

Mainline trains are always pulled and need only one locomotive at the front. At the transfer yard the train leaves
its wagons at **Arrival** (*Only leave wagons*), moves up to **Departure** (*Have wagons attached from behind*) and
waits there. The shunting locomotive attaches the wagons provided to its rear, then the train leaves pulling them.

Signals on the arrival track: one block for the shunting locomotive's approach, one for the left wagons, one for the
waiting train – so the locomotive always stops in a free block 16 tiles before the wagons or the train and moves up
from there.
