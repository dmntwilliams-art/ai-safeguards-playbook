# Risk register

One row for each thing that could go wrong. Score **likelihood** and **harm** from 1 to 5, then multiply. Work on 15 and up first. Review it every three months and after any incident.

The scores below are an example for a small, public, free AI-assisted tool that reads outside data and keeps no user accounts. Yours will differ.

## Govern: who's responsible and what the rules are

| Risk | Likelihood | Harm | Score | Safeguard | Owner |
|---|---|---|---|---|---|
| Nobody owns a problem when it happens | 3 | 4 | 12 | One named owner, written steps in INCIDENTS.md | Owner |
| Rules or laws change and the tool doesn't | 3 | 4 | 12 | Rules log with a source and a date checked for each one | Owner |

## Map: what could go wrong

The names in bold are from the OWASP Top 10 for LLM Applications 2026, in its order.

| Risk | In plain words | Likelihood | Harm | Score | Safeguard |
|---|---|---|---|---|---|
| **1. Prompt injection** | Hidden instructions in a web page, file, or message take over the AI | 4 | 4 | 16 | Treat outside text as data. A person approves anything that can't be undone |
| **2. Sensitive information disclosure** | Private details leak | 2 | 5 | 10 | Don't collect it. Process on the person's device. Test that nothing is sent |
| **3. Excessive agency** | The AI can do more than its job needs | 3 | 5 | 15 | Fewest permissions. A written list of what it may never do |
| **4. Supply chain** | A borrowed library, model, or data source is bad | 2 | 4 | 8 | Fixed versions, few outside parts, fingerprints of each file |
| **5. Data and model poisoning** | Bad data teaches or feeds the AI wrong things | 3 | 3 | 9 | Check new data against the last good set. Stop on big swings |
| **6. Unbounded consumption** | Someone runs up the bill or slows it down | 2 | 3 | 6 | Limits on size, time, and number of requests |
| **7. Misinformation** | It says something false with confidence | 4 | 3 | 12 | Show the source or quote behind each claim. Say what it doesn't know |
| **8. Hidden context exposure** | Behind-the-scenes instructions or data come out | 2 | 2 | 4 | Never put a secret in a prompt |
| **9. Vector and embedding weaknesses** | A search over stored documents returns the wrong or a private one | 1 | 3 | 3 | Check who may see each document. Doesn't apply if there's no document store |
| **10. Improper output handling** | The AI's text runs as code or becomes a bad link | 3 | 4 | 12 | Treat output as plain text. Allow https links only |
| Harm to people under 18 | A minor is sent to something unsafe or not allowed | 3 | 5 | 15 | See MINORS.md. When unsure, hide it |
| Unfair results | Some groups get worse answers | 3 | 4 | 12 | Never use race, sex, age, or similar as an input. Compare results across test profiles |

## Measure: how you know a safeguard works

| Safeguard | Test | How often |
|---|---|---|
| Outside text is only data | [Injection tests](tests/README.md) | Every release |
| Nothing private is sent | Record every connection during a full run | Every release |
| Claims have proof | Check that each quote is really in the source | Every release |
| Minors are protected | Search as each age group and read the results | Every release |

## Manage: what you do about it

- **15 and up:** fix it or turn that feature off before release.
- **8 to 14:** set a safeguard and a date to check it.
- **Under 8:** write it down and review it each quarter.
- Record who accepted any risk you decide to live with, and why.
