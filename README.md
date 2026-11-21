## Emirhan Bahçacı

Based in Antalya, Türkiye, with a background in econometrics. I work as a
court clerk and build Python and SQL tools for data analysis and document
processing. I build most of them by directing AI coding agents and checking
their work.

### [agent-bridge-mcp](https://github.com/parttimegod/agent-bridge-mcp)

An MCP server that lets one coding agent hand work to Codex CLI, Claude
Code, Antigravity and local models. It allows one writer per folder, ends
the process tree of a timed-out worker and reads each provider's quota
before it sends work there.

AI agents wrote the code under my direction. The field report covers the
first three days of use: 172 delegated runs, 88% finished, and what the
failures taught me.

### [evds-mcp](https://github.com/parttimegod/evds-mcp)

An MCP server for the Central Bank of Türkiye's statistical database.
It finds series codes, retrieves observations and checks stationarity
before comparing time series.

The optional PostgreSQL store keeps observation values and fetch records
together. Its tests cover repeated imports, missing periods and rollback
when part of a batch fails.

### [saas-revenue-warehouse](https://github.com/parttimegod/saas-revenue-warehouse)

Subscription revenue analysis in PostgreSQL and dbt. It separates new
customers, returns, upgrades, downgrades and cancellations, then builds
monthly revenue and cohort reports.

The sample data includes a customer with two subscriptions and another
who cancels and returns. Those cases matter: counting subscriptions as
customers inflates retention, and treating a return as acquisition
inflates new revenue. The larger demo uses generated data.

### [kvkk-maskeleme](https://github.com/parttimegod/kvkk-maskeleme)

Masks identifiers in Turkish documents using check-digit validation and
an optional local model for names and addresses. Replacement maps stay
local, and the output is checked again for remaining identifiers.

The README includes the evaluation dataset and its limitations.

Open to remote roles in AI engineering (agent workflows, internal tools),
data and analytics engineering.
