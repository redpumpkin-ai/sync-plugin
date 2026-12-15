# sync-incident background

Read this when you need the exact tool shapes or the reason for a rule.

- `list_incidents({ status?, project?, limit 1-50 (default 20), cursor? })` returns `incidents[{ id, title, status, urgency, affectedService, summary, project, ticket, openedAt, updatedAt, url }]`, `nextCursor`, `truncated`. Statuses: INVESTIGATING, RCA_RUNNING, RCA_REVIEW, TICKET_CREATED, RESOLVED, DISMISSED. `project` is an id, key or exact name.
- `get_investigation({ incidentId })` returns the incident header, `summary`, `confidence`, `evidenceRefs[{ type, label, url }]`, `limitations[]`, `rca` (`executiveSummary`, `primaryHypothesis`, `alternativeHypotheses[]`, `recommendedActions[]`, or null), the latest `remediation` (`version`, `title`, `summary`, `status`, `riskLevel`, `actionType`, or null), `ticket`, `url`, `truncated`. Long texts are clipped and lists capped at 10, and `truncated` says so.
- Both tools need the `alerts:update` permission and are read-only.
- Approve or dismiss happens in the Sync web app only. Creating a ticket from an incident also needs a person's approval there.
- `organization` in `get_profile` exists only on newer Sync servers. When it is missing, do not mention organizations.
- Sync tools may carry a client prefix (e.g. `mcp__sync__list_incidents`); this skill uses bare names.
