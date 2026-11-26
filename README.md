# InnSTANT uptime

Every 5 minutes `.github/workflows/uptime.yml` checks the public endpoints of
innstant.in, app., console. and the demo. When one fails it opens a `down`
issue assigned to the on-call person (one email per outage) and closes it when
everything answers again. `keepalive.yml` commits monthly so GitHub keeps the
schedule enabled. Public on purpose: Actions minutes are free for public
repositories, and nothing here is secret.

Run it by hand: Actions → uptime → Run workflow.
