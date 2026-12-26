# Router Hardening Lab (Cisco Packet Tracer)

## Objective
To secure administrative access to a router, so that only someone with the correct password can log in and make changes.

## What I Secured

| Access point | What it is | Protection |
|---|---|---|
| Console | Direct cable connection to the router | Line password |
| AUX | Backup port, traditionally used for dial-in access | Line password |
| VTY | Virtual lines for remote logins, such as Telnet | Line password |
| Privileged EXEC mode | The admin level of the router | Enable secret |

## Verification
I tried logging in through the access points, including a Telnet session from a PC, and confirmed that wrong passwords were rejected.

## Screenshots

### Password configuration
![Password configuration](screenshots/configuration.png)

### Console login test
![Console login test](screenshots/console-test.png)

### Telnet login test
![Telnet login test](screenshots/telnet-test.png)

### Enable secret in the running configuration
![Enable secret in running config](screenshots/enable-secret.png)

## What I Learned
`enable secret` stores the password as a **hash**, a scrambled value that is not meant to be turned back into the original. `enable password` leaves it readable in the configuration. Always use `enable secret` to protect privileged mode.

