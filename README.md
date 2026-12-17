# Awesome Skydive for Robotics

A **curated** guide to [OpenAI Skydive](https://openai.com/index/meet-skydive/) for robot manipulation. Rather than cataloging every repetitive tabletop clip, this guide selects distinct benchmarks, control interfaces, and representative demos to identify opportunities for future research.

- **Curated, not exhaustive.** Hundreds of community recordings now test similar pick-and-place setups. This list keeps only non-redundant examples with distinct capabilities, embodiments, or failure modes—browse [More demos](#more-demos) for full catalogs.
- **Control interfaces & open questions.** Entries are grouped by the **control interface between the agent and the robot** and paired with [open research questions](#open-question) to compare design trade-offs and highlight open problems.

[Benchmark results](#benchmark-results) · [Control interfaces](#control-interfaces) · [Open question](#open-question) · [Early demos](#early-demos) · [More demos](#more-demos) · [Related research](#related-research)

## Benchmark results

### RoboDojo

| Project | Reported outcome | How to read it |
| --- | --- | --- |
| [Skydive Robot Harness](https://github.com/by-luckk/skydive-robot-harness/blob/078a2cd803f46bbc3ee52c72218f92b513564f4e/RESULTS.md) | **2/10** first attempts · **7/10** retests (735/1,000 points) | Same ten tasks, seed 0 and layout 0; physics pauses between commands. Prompts and tools changed. Each retest is the latest completed run for that task. [All 21 completed runs](https://github.com/by-luckk/skydive-robot-harness/blob/078a2cd803f46bbc3ee52c72218f92b513564f4e/reference/history.csv) |
| [Skydive Robot Harness · Extended gallery](https://github.com/by-luckk/skydive-robot-harness/blob/078a2cd803f46bbc3ee52c72218f92b513564f4e/README.md) | **15 of 54 tasks** solved at least once | The [gallery](https://by-luckk.github.io/skydive-robot-harness/) covers all 54 RoboDojo task IDs (including 12 named random variants) and shows a successful replay when available. Attempts and layouts vary. Overlaps the ten-task suite. |
| [SkyRUA](https://github.com/HexaFuture/SkyRUA/blob/4e645c2995daa5862994604f36272e7dbb63813b/README.md) | **100 points each** on two parallel episodes | Uncover blocks in color order (388 steps) and arrange digits into the largest number (506 steps), with simulation paused while writing code. No repeated-trial success rate. (A second three-task video in the repo uses a different agent.) |
| [RoboParty · skydive-RUA](https://github.com/Roboparty/skydive-RUA/blob/41c1767e90a4059b5ad1c386e19810013ac6fb9d/docs/robodojo/README.md) | **2/6** JSON · **1/6** Buttons (`general_pickup`, **0.996×** real time) | Six paired layouts with **no pauses for inference**. All six JSON runs lifted targets ≥87.8 mm (median **98.47 mm**; scissors stopped 0.17 mm short of 100 mm). Decision P50/P90: 688/965 ms. DeepSeek-V4.1-Flash scored 0/6 on both interfaces. |

### RoboClock

| Project | Reported outcome | How to read it |
| --- | --- | --- |
| [RoboClock · Real-time browser eval](https://x.com/YujieZhao455906/status/2133299327309382015) | **21/120 (17.5%)** real-time trials passed | Dual ARX X5 arms controlled via [RoboClock browser controls](https://github.com/roboclockai/roboclock/blob/4f569d564393a7624eeba1c18bbf493f289e647e/README.md) on time-critical tasks (e.g., rolling egg, stove, boxing target). Interactive browser preview settings differ from the [standard leaderboard](https://arxiv.org/abs/2611.32233) (where Easy LTSR peaks at 8.3% for fine-tuned π0.5 and 8.2% for Gemini 4 Argon). |

<details>
<summary>Other experiments · Development runs and custom tasks</summary>

- [RoboParty · MuJoCo button pressing](https://github.com/Roboparty/skydive-RUA/blob/41c1767e90a4059b5ad1c386e19810013ac6fb9d/docs/transport.md#development-evidence) · **3/9** attempts passed across two layouts and several software revisions (including a mid-motion redirect from red/blue to yellow/green). Five had video or session failures. One stalled after pressing yellow.
- [RoboParty · RP1 bottle transfer](https://github.com/Roboparty/skydive-RUA/blob/41c1767e90a4059b5ad1c386e19810013ac6fb9d/docs/transport.md#earlier-rp1-experiment) · **1/7** with a grasp routine and **0/1** with direct commands. Prompts differed, so the results cannot isolate the effect of the routine.
- [Embodive · AgiBot G1 sorting & RoboDojo X5](https://github.com/AnAQwQ/Embodive/blob/b45a647cb11dbb43279af86cb9ede386b54b34a5/README.md#experiments) · Via the unofficial Freefall client with local motion planning: **2/2** first replies correct (8/8 blocks placed) on native G1 head RGB, **2/8 → 8/8** with single-frame offset correction, and **4/6** lifted on RoboDojo `general_pickup` (authors note the X5 trials are not paired with `skydive-RUA`).

</details>

## Control interfaces

The key distinction is **who chooses the next action**. A single command hands control back to the agent. A program can make several decisions before returning.

| Interface | What the agent can submit | Example |
| --- | --- | --- |
| GUI controls | A button click or keystroke mapped to a predefined action | RoboTwin keyboard demo |
| Single commands | One instruction to a controller, which may execute many motion steps | Skydive Robot Harness |
| Python programs | Multiple calls, variables, loops and conditional logic in one submission | SkyRUA |
| Hybrid interface | A pixel query, a registered command or a hotkey, each with a different meaning | PyRUA-Skydive |

### GUI · Buttons and keys

Skydive operates a control panel. The designer decides how much motion a click or keystroke triggers. [GUMI](https://showlab.github.io/Show-Harness/) is one implementation of this idea. The following demos do not identify their interfaces as GUMI.

<table>
<tr>
<td width="32%"><a href="https://x.com/nikhilabm/status/2132725993974743377"><img src="assets/christmas-box.jpg" alt="Two arms packing a gift box" width="320"></a></td>
<td><a href="https://x.com/nikhilabm/status/2132725993974743377"><strong>Browser controls · Nikhil Abraham</strong></a><br>Hardware. Skydive clicks browser controls to pack a Christmas gift box with two arms. The author reports a correction during packing.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/PLUS_W8VE/status/2132810554477867477"><img src="assets/robotwin-keyboard.jpg" alt="Multiple camera views of the simulated arms" width="320"></a></td>
<td><a href="https://x.com/PLUS_W8VE/status/2132810554477867477"><strong>Keyboard control · RoboTwin 2.0</strong></a><br>Simulation. Jiawei Wang maps keys to two arms. The clips show successful stacking and cup placement. The drawer clip ends with the cube still outside, and the author reports other failed attempts.</td>
</tr>
</table>


### Single commands · One instruction per turn

<table>
<tr>
<td width="32%"><a href="https://github.com/by-luckk/skydive-robot-harness"><img src="assets/skydive-robot-harness.jpg" alt="ARX X5 arms and three camera views" width="320"></a></td>
<td><a href="https://github.com/by-luckk/skydive-robot-harness"><strong>Skydive Robot Harness · RoboDojo</strong></a><br>Skydive reads three RGB views and types one command. The controller can execute many simulation steps before returning updated images and robot state. Physics pauses between submissions.</td>
</tr>
</table>

### Code as Policies · Python programs

<table>
<tr>
<td width="32%"><a href="https://github.com/HexaFuture/SkyRUA"><img src="assets/skyrua-parallel.jpg" alt="Two RoboDojo episodes beside a Python editor" width="320"></a></td>
<td><a href="https://github.com/HexaFuture/SkyRUA"><strong>SkyRUA · RoboDojo</strong></a><br>Skydive writes Python in a browser. A program can call several robot functions and retain variables across submissions. In the demo, one pair of arms uncovers colored blocks in order while another arranges digits into the largest possible number. Simulation pauses while the agent writes code.</td>
</tr>
</table>

### Hybrid interface · Pixel queries, commands and hotkeys

<table>
<tr>
<td width="32%"><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Skydive"><img src="assets/pyrua-skydive.jpg" alt="PyRUA multi-camera video feed" width="320"></a></td>
<td><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Skydive"><strong>PyRUA-Skydive · LIBERO, RoboDojo and RoboCasa365</strong></a><br>The bridge streams multiple camera views at 15 Hz. This is the video rate. The agent can combine three input modes across turns.<br><b>Click</b> · Query a pixel’s 3D surface position using camera depth. The arm stays still.<br><b>Text</b> · Call one registered primitive, such as <code>move_to</code>, then inspect the result. A second call in the same message is rejected.<br><b>Hotkey</b> · Press <code>S</code> to read state or <code>E</code> / <code>D</code> to open / close the right gripper. <a href="https://github.com/DAGroup-PKU/PyRUA-Lean/blob/80838c818d8cadf0ca5f4cd409378ab053e77a33/docs/skydive/RECIPE.md">Action mapping</a></td>
</tr>
</table>

### Open question

- **Streaming inference.** How can we design control interfaces that let agents use streaming inference to update actions at high frequency as new feedback arrives?

## Early demos

These clips highlight robot behavior. The available descriptions do not fully specify the underlying action interface.

<table>
<tr>
<td width="32%"><a href="https://x.com/joshgruenstein/status/2132690652102037679"><img src="assets/sonny-block.jpg" alt="A gripper holding an orange block over a box" width="320"></a></td>
<td><a href="https://x.com/joshgruenstein/status/2132690652102037679"><strong>Tutor Intelligence · Voice-guided pick and place</strong></a><br>Hardware. Josh Gruenstein gives a spoken instruction. Skydive uses four camera views to guide the robot as it drops an orange block into a cardboard box.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/aravindr93/status/2132662449820336511"><img src="assets/panda-redirect.jpg" alt="Simulated arm switching from a red block to a yellow one" width="320"></a></td>
<td><a href="https://x.com/aravindr93/status/2132662449820336511"><strong>Panda Bench · Changing the target mid-grasp</strong></a><br>Simulation. At 01:17, the operator asks for yellow while the arm holds red. The arm puts the red block down and adds the yellow one to the tower.</td>
</tr>
</table>

## More demos

- **[LambdaHumanoid / Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)** — Browse robot platforms, manipulation tasks, failures and recoveries.
- **[Wanli-Lee / awesome-skydive](https://github.com/Wanli-Lee/awesome-skydive)** — Explore the robotics video index and demos from other domains.

## Related research

### Streaming RUA

<table>
<tr>
<td width="32%"><a href="https://github.com/synsis/StreamRUA"><img src="assets/stream.png" alt="StreamRUA architecture" width="320"></a></td>
<td><a href="https://github.com/synsis/StreamRUA"><strong>StreamRUA · Full-Duplex Streaming Robot-Use Agents</strong></a><br>The controller starts executing individual commands while the model generates subsequent lines. It can revise targets using fresh observations. The reported LIBERO-PRO result of 51/80 uses DeepSeek-V4.1-Flash-1214.</td>
</tr>
</table>

### GUI4RUA

<table>
<tr>
<td width="32%"><a href="https://showlab.github.io/Show-Harness/"><img src="assets/show.jpg" alt="Show-Harness project overview" width="320"></a></td>
<td><a href="https://showlab.github.io/Show-Harness/"><strong>Show-Harness · Just a VLM Agent Can Play Robots</strong></a><br>The same semantic actions map to different robot controllers. GUMI (GUI Manipulation Interface) exposes those actions through keystrokes so humans and GUI agents can collect demonstrations. <a href="https://arxiv.org/abs/2609.10522">Paper</a></td>
</tr>
</table>

---

**Source snapshots · 2026-12-16**  
Thumbnails and notes · [LambdaHumanoid@35d1d2a](https://github.com/LambdaHumanoid/Awesome-skydive-robotics/tree/35d1d2a87a60c511defb6dbed8b74ada828d9a45) · Additional notes · [Wanli-Lee@3013711](https://github.com/Wanli-Lee/awesome-skydive/tree/30137115d68fc139f4ad23fbf1b0d53c5da40e98)  
Research figures · [StreamRUA@44da7d7](https://github.com/synsis/StreamRUA/blob/44da7d77edd74277584b2ec80e916de5c1893bbc/paper/figures/arch_diagram.png) · [Show-Harness poster](https://showlab.github.io/Show-Harness/assets/videos/posters/_main.jpg)
