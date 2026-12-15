# Soupboard and SoupLM | A keyboard that runs locally

Soupboard is an Android keyboard that needs to fix real typos without changing names or acronyms I meant to type. SoupLM tests small on-device language models rather than sending text to a server.

## Architecture

```mermaid
flowchart LR
    A["Android input method"] --> B["Local text context"]
    B --> C["Baseline scoring"]
    B --> D["On-device model scoring"]
    C --> E["Suggestion and correction rules"]
    D --> E
    E --> F["Suggestions or committed text"]
```

## Investigation and live demo

Test suggestions against the same held-out text, score false corrections on clean text, and measure latency on the phone. One development-set experiment increased correction precision from 89.3% to 95.0%, but reduced typos fixed from 47.3% to 44.0%. That is a tradeoff to test further, not evidence the change should ship. The live demo shows a useful suggestion, a corrected typo, and a name the keyboard leaves alone.

## Milestones

- Established a baseline and ran a held-out prediction evaluation. In that run, the 5M model scored 0.69 percentage points above Chime 2 on top-three prediction. This does not establish faster typing or better autocorrect.
- Installed a keyboard integration build on my test phone. On-device timing remained a separate check.

## Three-month objectives

- **Desktop autocorrect:** Start on Windows with a local input layer that corrects text as I type across supported apps. Design it to leave password fields and shortcuts alone and not store or upload what I type. Linux is a follow-on demo if ready.
- **One visual system:** Make Soupboard follow SoupOS appearance changes, so they feel like parts of the same product.
- **Japanese typing:** Build a Japanese model and have a daily user try it in normal use. The long-term test is whether they can switch from a flagship keyboard without missing essential functionality.

[How I will compare autocorrect and measure the trial](../trial.md)
