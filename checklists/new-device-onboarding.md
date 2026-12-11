# New device onboarding

For any camera, IP phone, TV, set-top box, access point or printer joining the network. Most
hotel network problems start with a device somebody plugged in and forgot to record.

## Before it goes on the network

- [ ] The purchase or replacement is approved and recorded.
- [ ] Serial number, model and MAC address recorded in the asset register.
- [ ] An address assigned from the IP plan, or a DHCP reservation made. Never pick a free-looking
      address by hand without checking the plan.
- [ ] A hostname chosen by the property's naming convention, so the device is identifiable later.
- [ ] The right VLAN chosen for the device type. Guest devices do not go on the management network.

## Physical install

- [ ] Switch port configured for the right VLAN, and PoE budget checked if the device is powered
      by the switch.
- [ ] Cable labelled at both ends.
- [ ] Link speed and duplex correct, and error counters clean after the device settles.
- [ ] Device mounted securely and, for cameras, aimed and focused before you leave the ladder.

## Configuration

- [ ] Default password changed. Default accounts that are not needed are disabled.
- [ ] Unused services turned off: telnet, unused web ports, discovery protocols you do not use.
- [ ] Firmware at an approved version.
- [ ] Time sync configured, so logs and footage timestamps line up with everything else.
- [ ] Device added to monitoring and to the device list used for reachability checks.

## Test before you sign it off

- [ ] Reachable from the management network.
- [ ] Working as intended: live view, call, channel, print.
- [ ] Survives a power cycle: unplug, wait, plug back in, confirm it comes back on its own.
- [ ] Recorded in the IP plan, the diagram, the asset register and the handover note.

## Retiring the old device

- [ ] Configuration wiped and the device removed from monitoring, DNS and DHCP.
- [ ] Licence or subscription released if the device carried one.
- [ ] Disposal recorded, with the serial number, so it cannot reappear on the network.
