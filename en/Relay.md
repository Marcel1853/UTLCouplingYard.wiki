# Relay

Let trains run only part of the way and hand the wagons over.

1. Give a wagon yard a **relay number** (station window), e.g. 1.
2. Wire the signal **Relay** with value 1 to the train stop of a requester (or provider).
3. Deliveries to it then stop at that wagon yard after loading: the train leaves its wagons there and its locomotives
   return to their depot. **The delivery stays with the wagons.**
4. The next train that picks up the wagons at a wagon yard takes the delivery on to the requester.
