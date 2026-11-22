# Shunting

In the station window of a wagon yard, enter **Shunt wagons to:** the name of another wagon yard and choose **when**:
right away, when empty or when full.

Whenever wagons are left there, a free shunting locomotive

1. drives to a point 16 tiles before the end of the wagons (the end it can reach – not through the wagons' own
   signal block),
2. moves up slowly and couples,
3. brings them to the target – pushing, so dead-end tracks work; if needed it changes direction at the nearest
   **turnaround** first,
4. uncouples and returns to its **shunting depot**.

**Without "move up to waiting wagons"** the locomotive looks for a train stop facing the wagons (or the waiting
train) – placed like a handover on one track, so that it stops right at them – and couples there at once. Only where
there is no such stop, or a signal stands in between, it drives the last part itself at normal speed.

Several wagon yards may share a name (e.g. three tracks called "Loading track"): the locomotive takes a free one.

**Shunting locomotives** are normal trains with at least one locomotive facing each way (e.g. 1 + 1 or 2 + 2). They
only work within 400 tiles of the wagons, so each yard uses its own locomotives. UTL does not send them to refuel:
give them plenty of fuel or a "fuel low" interrupt.

## Example: like a real railway

- Mainline train leaves full wagons at **Arrival** (mode *only leave*, shunt to "Unloading track", right away).
- Shunting locomotive brings them to a free **Unloading track** (shunt to "Provision", when empty).
- When empty, it brings them to **Provision**; the next mainline train picks them up at **Departure** and pulls them
  away.

## Wagons per trip and queues

- **Wagons per shunting trip** (at the wagon yard where the wagons wait): the locomotive takes only that many wagons –
  the ones at its end – and fetches the rest on the next trips.
- **Add to standing wagons** (at the target): wagons are brought even if wagons already stand there, and coupled to
  their end. Together: a queue that is filled at the back and emptied N wagons at a time at the front – e.g. for
  loading directly from wagons into machines.

Both can be switched off in the map settings.

## Attaching wagons from behind

Mode **Have wagons attached from behind**: a train stops and waits. A shunting locomotive fetches wagons from the
wagon yard named in **Attach wagons from:**, pushes them up to the rear of the train and couples them. The train then
leaves pulling them – a mainline train with locomotives at the front only can take wagons this way. Can be switched
off in the map settings.
