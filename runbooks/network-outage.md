# Runbook: network or internet outage

Applies to anything from one dead wall port to the whole property losing connectivity.

## Symptoms

- One device or one room offline; a whole floor offline; or everything offline.
- Devices get an address but cannot reach anything, which usually points at the gateway or DNS.
- Internet down but internal systems still work, which points at the ISP or the firewall.
- Slow everywhere, with packet loss, which points at a loop, a saturated uplink or a failing cable.

## First ten minutes

1. **Draw the boundary.** Which areas, which device types, which VLANs? Test from a wired port and
   a wireless client in different parts of the building.
2. **Check the obvious physical layer first:** power to the rack, UPS status, uplink LEDs, a cable
   someone kicked, a switch that is rebooting.
3. **Check the ISP** if internal traffic works and only the internet is down. Log the circuit
   reference and the time you called. Note whether the backup link came up on its own.
4. **Check for a loop** if the whole network is slow or flapping: a patch lead plugged into two
   wall ports is the classic hotel cause.
5. **Tell the affected departments what is down and what still works.** Reception without internet
   is very different from reception without the PMS.

## Diagnose, in this order

- Physical: power, link lights, cable, port.
- Switch: is the port up, in the right VLAN, not err-disabled, not blocked by spanning tree?
- Addressing: does the device have a lease? Is the DHCP pool exhausted?
- Gateway and firewall: reachable, licence valid, session table not full, no rule change.
- DNS: can you resolve a known name? DNS failures look exactly like "the internet is down".
- Upstream: ISP circuit, modem, backup link.

## Do not

- Do not reboot the core switch during business hours unless there is no other option, and tell
  front office first if you do.
- Do not disable spanning tree or storm control to "make it work". Find the loop.
- Do not change firewall rules to test a theory and leave them changed.

## Fallback

If the internet is down and the property has a backup router or a mobile link, switch over, then
tell front office that card payments may be affected and let them decide how to handle guests.
Guest-facing decisions are management's, not IT's.

## Verify before you close

- [ ] Wired and wireless clients in the affected areas reach internal systems and the internet.
- [ ] The PMS, the cameras, the phones and the TVs are all back, not just the laptop you tested on.
- [ ] No port left in an error state, and no temporary rule left in the firewall.

## Afterwards

Note the cause, the time to detect, the time to fix, and whether monitoring would have caught it
sooner. If a single cable caused a property-wide outage, that is a design problem worth raising.
