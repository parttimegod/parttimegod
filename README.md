## Emirhan Bahçacı

I work as a court clerk in Antalya, Türkiye, and I'm an econometrician by
training. I build tools in Python and SQL, mostly for two kinds of problem:
documents full of personal data, and time series that are easy to misread.

I don't type most of the code. I run several AI coding agents, give each one
a written brief, and check what comes back before it is merged.
agent-bridge-mcp exists because that way of working kept failing in the same
few ways.

### What I've built

**[agent-bridge-mcp](https://github.com/parttimegod/agent-bridge-mcp)** lets
one agent plan the work and hand it to Codex, Antigravity, a second Claude
account or its own sub-agents. Each writer gets
its own git worktree and a command that proves the task is done, and a second
model family can review the result before I merge it. Its log on my machine
holds about 850 delegation entries since 18 November. The README lists what went
wrong along the way.

**[evds-mcp](https://github.com/parttimegod/evds-mcp)** gives a model access
to the Central Bank of Türkiye's data. Compared as they are, the dollar rate
and the consumer price index correlate at 0.98 over 2015 to 2026. The server
tests for stationarity first, and on differenced data the same pair comes out
at 0.15.

**[kvkk-maskeleme](https://github.com/parttimegod/kvkk-maskeleme)** masks ID
numbers, IBANs and phone numbers in Turkish documents. It verifies check
digits, so an 11-digit number that fails the check is not treated as an ID,
and it scans its own output again for the patterns it supports.

**[saas-revenue-warehouse](https://github.com/parttimegod/saas-revenue-warehouse)**
models subscription revenue in PostgreSQL and dbt. Its sample data has a
month where revenue stays at $270 while an $80 customer joins, $50 is
cancelled and $30 is downgraded. The models keep those movements apart.

**[stealth-browser-mcp](https://github.com/parttimegod/stealth-browser-mcp)**
lets an agent browse with the real Edge or Chrome on my machine. When a site
shows a CAPTCHA or a bot challenge, it says so and hands the window to me.

### Working with me

I'm looking for remote work in AI engineering (agent workflows, internal
tools) or in data and analytics engineering. I'm in UTC+3.
