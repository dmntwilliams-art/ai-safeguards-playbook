# Incident steps

For a bug, a leak, misuse, or a harmful answer. Same steps every time.

| Level | Examples | Start within |
|---|---|---|
| Urgent | Private information exposed, attack code runs, a minor is put at risk, someone took over an account | 1 hour of finding it |
| High | The tool is down or freezes, or gives dangerous wrong answers | Same day |
| Normal | Something is wrong, but the tool is usable | 1 week |

1. **Notice.** Automatic checks, user reports, and your own testing. Write down the time and what you saw.
2. **Contain.** Put the last good version back or turn the feature off. Do this before looking for the cause.
3. **Save the evidence.** Version, logs, screenshots, and times.
4. **Find the cause.** Make it happen again somewhere safe.
5. **Fix it.** Smallest change that works.
6. **Prove it.** Add a test that fails without the fix. Run all the others.
7. **Tell people** if it affected them. Say what happened, what you did, and what they should do. Ask a lawyer about legal deadlines when private information is involved.
8. **Learn.** Write five lines: what happened, why, what caught it, what should have, and what changed.

## What can run on its own

| Safe to automate | A person decides |
|---|---|
| Running tests on a schedule | Changing a safety rule, an age limit, or a privacy promise |
| Comparing the live tool with the approved copy | Telling the public about an incident |
| Putting the last good version back | Ending someone's access for good |
| Fixing a small bug when every test passes afterward | Accepting a risk |

An automated fix may never loosen a test so that it passes.

## A real example

During a safety test of one of my own projects, planted bad data froze a page. The data itself wasn't the cause. The page redrew itself forever whenever a list was empty, which a regular visitor could have hit too. The fix was one line. The test that found it now runs before every update.
