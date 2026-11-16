gAudit checks the security state of a Linux computer for people without special technical skills. It reads how the computer is set up and tells you what it found. It does not take over the work of other tools: it checks that the basics are in place and running, and points you to the right tool for the rest.

*This wiki describes gAudit 0.1.x. Anyone can edit it: if something here is hard to follow, please rewrite it.*

## Reading the results

<!-- What the shield, the rows and their symbols mean: warning, recommendation, OK, unknown, not supported. A green result means "no signs found", not "the computer is clean". -->

## Why gAudit does what it does

See [[Principles]] for the rules behind gAudit's choices, such as why it never installs a package it cannot check.

## The checks

- [[Updates]]: whether the computer gets updates, and where they come from
- [[Private Files|Private-Files]]: whether others can read your passwords, keys and the like
- [[Firewall]]: whether incoming traffic meets a firewall
- [[Flatpak]] and [[Snap]]: apps that are no longer kept up to date

## Something looks wrong?

<!-- Before opening an issue: check the page for the check in question, which explains how its rules apply to common cases. How to report a real mistake, and what to include. -->
