# SCM Plan – Book Catalog Service

## Objectives
- **Traceability:** Every change is linked to a commit with a descriptive message.
- **Quality:** Feature branches are reviewed before merging into main.
- **Reliability:** The main branch always contains stable, tested code.

## Branching Strategy: Git Flow
We use Git Flow with the following branches:
- `main` — stable, production-ready code only
- `feat/*` — new features developed in isolation
- `fix/*` — bug fixes

**Justification:** Git Flow suits team projects because it isolates features
from stable code, making collaboration and code review straightforward.
