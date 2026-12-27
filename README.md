<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="SALUS" width="262">
  </picture>
</p>

# A smoke detector for an AI agent's mind.

SALUS watches how an agent is doing and brings back the right memories before anyone asks.

<br>

<a href="#01-try-it"><img src="assets/readme/run-the-check.svg" alt="Run the check" height="64"></a>

<sub>v0.3.1 · Needs Python 3.13 or newer. Nothing else to install.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Try it](#01-try-it)** | See it work in one command |
| **[02 How it works](#02-how-it-works)** | Understand what it watches |
| **[03 Use your agent](#03-use-your-agent)** | Point it at your own agent |
| **[04 Troubleshooting](#04-troubleshooting)** | Fix a failed check |
| **[05 Reference](#05-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Try it

**1. Get the code**

```bash
git clone https://github.com/JosephOIbrahim/SALUS.git
cd SALUS
```

<br>

**2. Run the check**

```bash
python verify/success_signature.py
```

You should see five `YES` lines, then `5/5 — v1 SHIPPED`.

<br>

**3. Watch a demo agent**

```bash
python examples/instrumented_agent.py
```

Its attention starts to scatter. SALUS notices at step 142 and calls for its goals.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 How it works

You know the moment. You're deep in something and your brain asks, "Why am I reading this?" Then it hands you the goal you started with. **SALUS does that for an agent.**

<br>

```mermaid
flowchart TD
    accTitle: How SALUS wakes a memory
    accDescr: Your agent works. SALUS reads its vitals and compares them to calm levels. When one crosses the line, SALUS brings back matching memories, and your agent carries on.
    A["Your agent<br/>works"] --> B["Vitals<br/>read"]
    B --> C["Compared<br/>with calm"]
    C --> D["Memories<br/>brought back"]
    D --> E["Your agent<br/>carries on"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is SALUS. Gray is your agent.</sub>

<br>

| When this happens | It means |
|:---|:---|
| **Attention scatters** | The agent is jumping between too many things |
| **Beliefs go stale** | Something it relies on hasn't been checked in a while |
| **Work piles up** | Memories are arriving faster than they are filed |

<br>

**It only reads.** After every wake, it proves that nothing in memory changed.

**It doesn't nag.** One nudge per episode, then it waits for things to settle.

**It replays exactly.** The same log gives the same result, byte for byte.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Use your agent

Your agent writes a log of what it does with its memory. SALUS reads that log.

<br>

**1.** Write the log in the **[wire format](docs/WIRE_FORMAT.md)**. The [demo agent](examples/instrumented_agent.py) shows how.

**2.** Check it:

```bash
python tools/validate_log.py path/to/your-log.jsonl
```

**3.** Run a mission. Start from one of the two in `harness/missions/`. To use your own log, copy one and change its `ops_log` and limits:

```bash
python harness/runner.py harness/missions/clip_three.json
```

<br>

Results go in `harness/runs/`. You can delete them, because every run can be repeated.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Troubleshooting

| What you see | What to do |
|:---|:---|
| **`ModuleNotFoundError: salus`** | Run the command from the top folder of the repo |
| **`NO` on line 2** | Read the wake count it prints. No wake means the trigger is too high, and too many or too early means it is too low. Check `entropy_min_band` and `scattered_start` in the mission file |
| **`NO` on line 3** | Something random got in, such as a clock or a new package. See [the design rules](DESIGN.md) |

<br>

**[Report a problem](https://github.com/JosephOIbrahim/SALUS/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every command, diagram and folder |
| **[Case study](docs/CASE_STUDY.md)** | One wake in a real session |
| **[Blueprint](BLUEPRINT.md)** | The source of truth for the design |
| **[Operator card](OPERATOR_CARD.md)** | One page for running it |
| **[Changelog](CHANGELOG.md)** | What changed in each version |

<br>

### License

**[Apache 2.0](LICENSE).** Patent applications are pending on parts of this work. Section 3 of the license is the patent license you get with this code, on the terms written there. See also the [notice](NOTICE.md).
