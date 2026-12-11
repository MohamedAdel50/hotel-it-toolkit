# Runbook: property management system down or slow

Applies when front office cannot check a guest in or out, post a charge, or open the system at all.

## Symptoms

- The PMS client does not open, or opens and hangs.
- Login fails for everyone, or only for some users or one workstation.
- Errors about the database connection, the licence, or a service that is not running.
- Check-in or posting takes minutes, or the screen freezes and comes back.

## Impact and who to tell

Front office stops being able to take money or assign rooms, so this is the highest priority
system in the building. Tell the front office manager immediately, and the IT manager if the
problem is not cleared in the first ten minutes.

## First ten minutes

1. **Find the edge of the problem.** One workstation, one department, or everyone? Ask two people
   in different areas before you touch anything. The answer decides everything that follows.
2. **If it is one workstation:** test another machine with the same login. If that works, the
   problem is the client, the network point or the printer driver on that machine, not the server.
3. **If it is everyone:** check whether the server is reachable, whether the database service is
   running, whether the disk is full, and whether the licence service is up.
4. **Write down the time you started and what you saw.** Screenshot the error before you clear it.
5. **Call the vendor** with the contract reference, the exact error text, the time it started and
   what changed in the last hour. Do not wait for a fix to appear by itself.

## Diagnose, in this order

- Network path to the server: can you reach the server by name and by address?
- Server resources: CPU, memory, disk space, disk queue, and whether a backup job is still running.
- Services: database, application, licence, interface services. Restart a single failed service,
  not the server.
- Database: is it accepting connections? Is there a long-running query or a lock?
- Recent changes: an update, a firewall rule, a password change, a certificate that expired.
- Interfaces: a stuck POS or door-lock interface can hold the whole system.

## Do not

- Do not reboot the database server, restore a backup, or reinstall anything without the vendor on
  the line or explicit approval. A wrong restore during a busy check-in is far worse than a slow
  system.
- Do not change two things at once.
- Do not tell front office it is fixed until you have watched a real check-in and a real posting.

## Fallback while it is down

Follow the property's approved downtime procedure. It normally covers paper registration, manual
posting to a downtime log, and how those records are entered once the system is back. Use the
procedure that management has signed off, not an improvised one.

## Verify before you close

- [ ] A real check-in, a real check-out and a real charge, done with front office watching.
- [ ] Interfaces caught up: POS, door locks, call accounting. No queue left behind.
- [ ] Night audit will run tonight. Confirm it, or run it early with the vendor's guidance.
- [ ] Any manual records from the downtime are entered and reconciled.

## Afterwards

Write a short note: when it started, when it ended, what the cause was, what you changed, and what
would prevent it next time. Give it to your manager the same day, while the details are fresh.
