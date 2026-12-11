# Runbook: camera or recorder failure

Applies when a camera disappears, the recorder stops recording, or footage cannot be played back.

## Symptoms

- A camera shows offline, black, frozen on one timestamp, or badly out of focus.
- The recorder is on but not recording on one or more channels.
- Playback fails, or the timeline has gaps.
- The recorder beeps, or shows a disk error.

## First ten minutes

1. **Confirm what is actually lost.** Live view and recording are different failures: a camera can
   be live and not recording. Check the channel status and the record indicator.
2. **Check power and PoE.** A camera that lost power is usually a switch port, an injector or a
   budget problem after new devices were added.
3. **Check the recorder:** power, disk health, free space, and whether it is in an error state.
4. **Check the clock.** A recorder with the wrong time destroys the value of its own footage.
5. **Tell security and management which cameras are affected and for how long.** Do not leave them
   assuming the area is covered.

## If an incident is involved

Footage can be overwritten in hours, so this takes priority over repair.

- Export the relevant footage immediately to a separate drive, with the time range and the camera
  names written on it.
- Note who exported it, when, from which recorder, and who now holds it.
- Do not delete, format or reorganise anything on the recorder.
- Requests from police or lawyers go to management. IT provides the export, management decides who
  receives it.

## Diagnose, in this order

- Camera: power, link light at the switch, PoE budget, cable, lens, and whether it responds to ping.
- Switch port: up, correct VLAN, not err-disabled, error counters clean.
- Recorder: channel enabled, recording schedule intact, stream settings unchanged.
- Storage: disk status, RAID state, free space, retention set too short by mistake.
- Network: bandwidth saturation can drop streams without any device showing as offline.

## Do not

- Do not format or rebuild the recorder's storage without exporting anything that might matter.
- Do not lower resolution or frame rate to buy space without recording that decision and telling
  management.
- Do not move a camera's coverage to fix a different complaint without a record of the change.

## Verify before you close

- [ ] Live view works, and the channel shows as recording.
- [ ] Playback of the last hour works on that channel.
- [ ] The timestamp is correct and matches the other cameras.
- [ ] Retention and free space are back to normal.

## Afterwards

Record the cause, the downtime per camera, and whether the area was covered by another camera.
If a camera was down for days without anyone noticing, the daily check needs fixing, not just the
camera.
