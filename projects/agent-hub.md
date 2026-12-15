# Agent Hub | Human-led multi-agent development

Agent Hub is where I assign and review work from four AI coding assistants in separate containers. I set scope and acceptance criteria, and I decide what gets merged or installed. Separate branches keep one experiment from silently becoming another worker's baseline.

## Architecture

```mermaid
flowchart LR
    A["Jacob: scope and acceptance criteria"] --> B["Agent Hub: assignments and status"]
    B --> C["Isolated Codex workers"]
    B --> D["Isolated Claude Code workers"]
    C --> E["Branch, tests and checkpoint"]
    D --> E
    E --> F["Human review and release decision"]
```

## Evaluating the workflow

Track time from assignment to reviewed result, time lost to usage limits, and whether work needed another pass. Compare similar tasks before and during the trial. A higher allowance matters if it reduces stalls or helps finish reviewed work at the same standard.

## Three-month objectives

- **Mobile first:** Test the agent-mention flow on a phone. Selecting an agent currently drops the keyboard; reopening it can lag or push the composer too high. Use that reproducible flow to guide the mobile redesign and gateway work.
- **Recover predictable stoppages:** Inventory which CLI prompts interrupt work. Automate known, safe recovery steps. Leave approval, authentication, and unfamiliar prompts to a person rather than clearing them blindly or launching duplicate work.

