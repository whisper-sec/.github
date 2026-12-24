# Security Policy

This is the default security policy for the public repositories of Whisper Security
(viaGraph B.V.). An individual repository may ship its own `SECURITY.md` with
project-specific detail; where it does, that file takes precedence for that repository.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately in either
of these ways:

1. Use the "Report a vulnerability" button in the Security tab of the repository. This
   opens a private advisory that only you and our maintainers can see.
2. Email **security@whisper.security**.

Include enough detail to reproduce the issue: the version or commit you tested, the steps,
and the impact you saw. We will acknowledge your report, work with you on a fix and a
disclosure timeline, and credit you if you wish. Our full policy, including scope and safe
harbour for good-faith research, is at <https://www.whisper.security/security/disclosure-policy>.

## What to expect

We acknowledge reports within 3 working days and give you our assessment within 10 working
days. We aim to fix critical issues within 30 days, high-severity issues within 60 days, and
medium- and low-severity issues within 90 days, counted from triage.

## Verifying signed releases

Release binaries of the `whisper` CLI are published as signed, checksummed artifacts.
Each carries a SHA-256 checksum and a detached PGP signature made with the AS219419
release key (public key at <https://as219419.net/>). The full verification steps live in
the CLI's own policy: <https://github.com/whisper-sec/whisper-cli/blob/main/SECURITY.md>.

## Supported versions

Security fixes target the latest published release of each project. Please upgrade to the
most recent version before reporting an issue.
