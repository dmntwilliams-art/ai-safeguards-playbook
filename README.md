# AI Safeguards Playbook

Usage rules, risk tests, and incident plans for small AI tools that serve the public.

Big companies have safety teams. A person who builds a helpful AI tool usually doesn't. This playbook is a starting set they can copy: who may use the tool and for what, what could go wrong, how to test it, and what to do when something breaks.

I use it on my own projects first, so each rule here has to work in practice.

## Start here

| If you need to | Open |
|---|---|
| Tell people what they can and can't do with your tool | [Acceptable use policy](ACCEPTABLE_USE.md) |
| See what could go wrong and who handles it | [Risk register](RISK_REGISTER.md) |
| Decide what to do about misuse | [Enforcement guide](ENFORCEMENT.md) |
| Handle a bug, leak, or harmful output | [Incident steps](INCIDENTS.md) |
| Protect people under 18 | [Minors](MINORS.md) |
| Test your tool | [Test cases](tests/README.md) |

## What it's based on

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and its [Generative AI Profile, NIST AI 600-1](https://doi.org/10.6028/NIST.AI.600-1). Both are voluntary. The risk register is grouped by their four functions: Govern, Map, Measure, and Manage.
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/), published August 4, 2026.

## What it isn't

It isn't legal advice, a certification, or a promise that a tool is safe. It uses public sources and my own projects only. Nothing here comes from an employer or client.

## Status

First draft, December 30, 2026. What changed and when is in the [project log](PROJECT_LOG.md).

Found a gap? Open an issue. Please don't post private information or working attack steps against a real product.

---

Copyright © 2026 Diamante Williams. All rights reserved. You may read and share the link. Ask before you reuse the text.

Built by Diamante Williams (idea, direction, and decisions) with Claude, Anthropic's AI, which drafted most of the text.
