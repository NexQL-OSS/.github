# Security policy

This is the default policy for every NexQL-OSS repository that does not have its own `SECURITY.md`. A repository's own policy wins over this one.

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue or discussion for them.

1. **GitHub private report.** On the repository, open the **Security** tab and choose **Report a vulnerability**. This is the best route where it is turned on.
2. **Email.** If the repository has no such button, write to [support@astrx.dev](mailto:support@astrx.dev) with "Security" in the subject.

Include what you found, the version or commit, steps to reproduce, and what an attacker could do with it. Remove real passwords, connection strings and tokens from anything you send.

We aim to reply within a few working days, tell you whether we can reproduce the problem, and credit you in the fix if you want that. Please give us a reasonable time to ship a fix before you publish details.

## What counts

Anything that lets someone read or change data they should not reach, run code on a user's machine, or learn a stored credential. For NexQL tools this includes a way around read-only mode, around the SQL policy checks, or around column masking.

Problems in a dependency should go to that project first. Tell us as well if NexQL ships the affected version.
