# Outside references — where to look in a gray area

Use these when this skill and the project code don't answer the question. Community skills are
contributions, not standards: take what fits, and never let them override an owner decision
recorded in this skill (for example our order plan → code → browser → approval → tests).

## Choosing approaches, tools and frameworks
| Source | Use it for |
|---|---|
| [ThoughtWorks Technology Radar](https://www.thoughtworks.com/radar) | Adopt / trial / assess / hold signals for techniques, tools, platforms, frameworks |
| [Stack Overflow Developer Survey](https://survey.stackoverflow.co/) / [State of JS](https://stateofjs.com/) | Adoption and satisfaction trends |
| [roadmap.sh](https://roadmap.sh/) | Overview of options per role and area |
| [ADR GitHub organisation](https://adr.github.io/) | Architecture Decision Record templates and practice |
| [C4 model](https://c4model.com/) | Describing the chosen architecture simply |
| GitHub (stars trend, release cadence, issues, security advisories) and the official docs | Maturity, community, security record of each candidate |

## Process and agent workflow
| Source | Take from it |
|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Brainstorm → written design → plan with exact files → systematic debugging → verify before "done" (skip its test-first rule; our tests come after approval) |
| [anthropics/skills](https://github.com/anthropics/skills) + [Skill authoring best practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices) | SKILL.md as a short index, details in `references/`, a precise description |
| [carlooss-pm/agents](https://github.com/carlooss-pm/agents) | A repo-level agent rules template |
| [Addy Osmani — AGENTS.md](https://addyosmani.com/agents/15-agents-md/) | What belongs in repo agent rules; scoped files per app in a monorepo |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills), [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Index of community skills for niche tasks |
| [saas-mvp-launcher](https://tessl.io/registry/skills/github/popey/claude-code-skills/saas-mvp-launcher), [saas-scaffolder](https://borghei.github.io/Claude-Skills/skills/engineering/saas-scaffolder.html), [saas-starter-skills](https://socket.dev/npm/package/saas-starter-skills) | MVP checklists and scaffolding ideas to compare — not a stack to adopt by default |

## Architecture and operations
| Source | Use it for |
|---|---|
| [12factor.net](https://12factor.net/) | Config, backing services, dev/prod parity, logs, disposability |
| The chosen framework's official docs | Always before guessing framework behaviour |

## Security
| Source | Use it for |
|---|---|
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Auth, sessions, access control, input validation, uploads, OAuth |
| [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Security requirements checklist |
| [OWASP Cloud Tenant Isolation](https://owasp.org/projects/cloud-tenant-isolation) | Tenant isolation threats |

## UI / UX / accessibility
| Source | Use it for |
|---|---|
| [GOV.UK Design System](https://design-system.service.gov.uk/) | Forms, labels, errors, patterns |
| [GOV.UK form structure](https://www.gov.uk/service-manual/design/form-structure) | Asking only what is needed |
| [Nielsen Norman Group](https://www.nngroup.com/articles/) | Placeholders vs labels, tables, dashboards, empty states |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) / [W3C WAI tutorials](https://www.w3.org/WAI/tutorials/) | Contrast, focus, forms, tables |
| Dribbble, Behance, Mobbin, real products | Inspiration step of the design gate |

## Reports and printing
| Source | Use it for |
|---|---|
| [Paged.js — table of contents](https://pagedjs.org/posts/build-a-table-of-contents-from-your-html) | Print CSS, page counters, contents from HTML |
| [UW–Madison report strategies](https://commguide.businesscommunication.wisc.edu/communicating-with-professional-audiences/report-strategies/) | Report structure, executive summary |
| [Pyramid principle (Deckary)](https://deckary.com/blog/pyramid-principle-consulting) | Action titles, answer first |
| [Board Intelligence — board packs](https://www.boardintelligence.com/5-simple-steps-to-board-pack-success) | Management reporting |
