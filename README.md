# Hotel IT Toolkit

[![CI](https://github.com/MohamedAdel50/hotel-it-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedAdel50/hotel-it-toolkit/actions/workflows/ci.yml)

Checklists and runbooks for the day-to-day IT work behind a hotel: the property management
system, the network, the cameras, the phones, the TVs and the backups.

These are generic templates. There is no property name, no real hostname or IP address, no
credential, and no guest or staff data in this repository. Copy what you need into your own
working document and keep the copy with your property's details private.

## What is inside

| File | Covers | Use it |
| --- | --- | --- |
| [`checklists/daily.md`](checklists/daily.md) | Morning and evening checks across every system | Start and end of every shift |
| [`checklists/weekly.md`](checklists/weekly.md) | Checks that catch slow drift before it becomes an outage | Once a week, same day |
| [`checklists/monthly.md`](checklists/monthly.md) | Maintenance, restore tests, access review | Once a month |
| [`checklists/new-device-onboarding.md`](checklists/new-device-onboarding.md) | Adding a camera, phone, TV or access point properly | Before anything new joins the network |
| [`runbooks/pms-outage.md`](runbooks/pms-outage.md) | Property management system down or slow | Front office cannot check in, out or post charges |
| [`runbooks/network-outage.md`](runbooks/network-outage.md) | Network or internet down, one port or the whole property | The moment a device or floor loses connectivity |
| [`runbooks/cctv-nvr-failure.md`](runbooks/cctv-nvr-failure.md) | Camera or recorder failure | A camera is missing or the recorder stops recording |

## How to use it

1. Read the checklist once before your first shift with it, then work through it top to bottom.
   A checklist you skip half of is worse than no checklist.
2. Anything that fails goes into the daily report, with the time, the system and who is handling it.
3. The runbooks are written for the first ten minutes. Read the whole runbook once while
   everything is calm, so you are not reading it for the first time during an outage.
4. Change the templates to match your property. Add the system names, the vendor support numbers
   and the escalation contacts in your own private copy, never in this repository.

## Rules that apply to every checklist here

- **Do not reboot what you do not understand.** A reboot clears the symptom and destroys the
  evidence you need to find the cause.
- **Record before you fix.** A timestamp and a screenshot taken before a change are worth more
  than a perfect memory afterwards.
- **One change at a time.** Two changes at once and you learn nothing from the result.
- **Say what you know and what you do not.** "The recorder is back, I am still checking why it
  stopped" is a better update than silence or a guess.

## Licence

MIT. See [LICENSE](LICENSE).
