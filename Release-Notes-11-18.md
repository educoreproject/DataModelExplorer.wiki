Sprint 5 (Nov 3 – Nov 17): new capabilities

Standards discovery

One public Standards view, no sign-in needed. Its tabs hold the Schema Viewer and the use case map.
The Standards Explorer opens on the table. The specification card sits above it, and the Diagram tab shows a data model map that the server draws from the graph.
A Meanings explorer at /explore/meanings that goes from hubs to domains to meanings, with values, an explainer and a definition of what a meaning is.
Explorer polish: table view by default, a full-width sticky detail panel and clearer wording.

Standards access for developers and AI agents

A standards query API and MCP tools, one tool per query. They return summary answers and are faster and lighter on memory.
Public pages can be read by AI agents: llms.txt, ai-catalog.json, an MCP declaration, JSON-LD and page titles on every public page.
EDUcore URIs (edc:) with a resolver endpoint and human-readable pages. The URIs now show in the explorer and in use cases.

Rosetta (standards translation)

Retrieval, plus judged drafts with a cost cap.
Free-form input, readable reports and a Download all option.
Open to visitors without signing in.

Trust and quality

A certification page with a certificate and quality report for each standard.
The graph is identified by its content (its “passport”) rather than its container name, and downloads follow that identity.
Security fixes: a SQL fix on the user table, sessions end when a password changes, non-text credentials are refused, and errors come back as JSON only.

Site and onboarding

A new Home page at /, replacing the old redirect to Use Cases. It explains what EDUcore is, has an explainer video and a where-to-start section, and includes a Bigin contact form.
Who We Are now includes David K. Moldoff.
The sidebar stays in place on screens 960 px wide and up.