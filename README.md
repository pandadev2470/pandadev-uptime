<!--
FILE: README.md
PURPOSE: What this repository is for.
-->
# pandadev-uptime

An outside check for [pandadev.io](https://pandadev.io) and [gamehubjs.com](https://www.gamehubjs.com). Every 15 minutes a GitHub Actions run checks that:

1. the site answers (`/api/health`), and
2. its scheduled jobs are running (`/api/health/jobs`).

The same run also checks that [www.gamehubjs.com](https://www.gamehubjs.com) answers (`/health`), in its own job so a failure names the site.

If either check fails after its retries, the run fails and GitHub emails the account owner. The repository is public so the checks use no paid Actions minutes; it holds no secrets. It is read-only: no secrets, no write permission, only `curl`. GitHub may pause the schedule after 60 days without activity; it emails first and one click turns it back on. The site runs normally whether or not this check runs.

<!--
END OF FILE
FILE NAME: README.md
Signed: PandaDev LLC
-->
