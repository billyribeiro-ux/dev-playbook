# Prompt-grade standards

Tight, opinionated, paste-ready versions of the long-form standards. Written to be loaded into an AI agent's context (or pasted into a prompt) as the source of truth for building a system, with no narrative or "why" sections.

## Use these when

- You're starting a new project and want the AI to implement auth / payments / checkout / observability without re-deriving decisions.
- You want to fit four standards + a `CLAUDE.md` + actual working code in one context window.
- You want the AI to stop asking clarifying questions and just build.

## Use the long form (`../auth/`, `../payments/`, etc.) when

- A human is reviewing or debating a rule.
- You're auditing a real production codebase against the standard.
- You want to know *why* a rule exists (failure modes, audit IDs, provenance).

## How they relate

Each prompt file is a tightened version of the corresponding long-form doc:

| Prompt file | Long-form source |
|---|---|
| `auth.md` | `../auth/AUTH_AND_SESSION_STANDARD.md` |
| `payments.md` | `../payments/PAYMENTS_ARCHITECTURE_STANDARD.md` |
| `checkout.md` | `../checkout/CHECKOUT_AND_CART_STANDARD.md` |
| `observability.md` | `../observability/OBSERVABILITY_STANDARD.md` |

When a long-form doc updates, the prompt version updates too. Versions are tracked in the root `README.md`.

## Structure of each prompt file

Every prompt file follows the same shape:

1. **Rules** — numbered, non-negotiable, one line each.
2. **Schema** — SQL only, no commentary.
3. **Code patterns** — copy-pasteable Rust + TypeScript snippets for the genuinely non-obvious bits (extractors, JWT helpers, webhook signature verifier, OAuth cookie helper, etc).
4. **Endpoint contracts** — pseudocode steps, in order, for every required endpoint.
5. **Forbidden** — bulleted list of patterns that look reasonable but are bugs.
6. **Done when** — pasteable checklist for "is this implementation correct."

Total length target: ≤ 300 lines per file. Together with a per-project `CLAUDE.md` (~150 lines), all four standards + project context fit in ~1500 lines, leaving ample room for code generation.

## How to use these in a real project

In the new project's `CLAUDE.md`, reference them like this:

```markdown
## Standards (authoritative)

- Auth: @dev-playbook/prompts/auth.md
- Payments: @dev-playbook/prompts/payments.md
- Checkout: @dev-playbook/prompts/checkout.md
- Observability: @dev-playbook/prompts/observability.md
```

Then fill in the project-specific blanks (stack versions, plan tiers, trial length, etc.) in the rest of the `CLAUDE.md`. See the root `CLAUDE.md` template in this repo for the structure.
