# Awesome Skydive for Robotics

A **curated** guide to [OpenAI Skydive](https://openai.com/index/meet-skydive/) for robot manipulation—bringing together quantitative benchmarks, categorized demos, interface analysis, and research directions in one place.

- **Curated and categorized.** Rather than cataloging every repetitive tabletop clip, we hand-pick quantitative [benchmark results](#benchmark-results) alongside diverse [notable demos](#notable-demos) grouped by distinct characteristics—early viral milestones, hierarchical tactile control, real-world skills, mobile humanoids, long-horizon simulation, and failure limits—with full community catalogs linked in [More demos](#more-demos).
- **Clarifying the landscape for future research.** Beyond showcasing clips, this guide analyzes [control interfaces](#control-interfaces), tracks [related research](#related-research) (streaming RUAs, time-sensitive and GUI benchmarks, and open-source Skydive alternatives), and highlights [open questions](#open-questions) to help organize ideas and point toward follow-up work.

## Contents

- **[Benchmark results](#benchmark-results)** — [RoboDojo](#robodojo) · [RoboClock](#roboclock)
- **[Notable demos](#notable-demos)** — [Early and viral pioneers](#early-and-viral-pioneers) · [Hierarchical control](#hierarchical-control-with-specialist-policies) · [Diverse real-world manipulation](#diverse-real-world-manipulation) · [Mobile manipulation and humanoids](#mobile-manipulation-and-humanoids) · [Long-horizon and dexterous simulation](#long-horizon-and-dexterous-simulation) · [Real-time and force-feedback limits](#real-time-and-force-feedback-limits)
- **[More demos](#more-demos)** — Comprehensive community catalogs
- **[Control interfaces](#control-interfaces)** — [GUI](#gui--buttons-keys-and-direct-manipulation) · [Single commands](#single-commands--one-turn-blocking-instruction) · [Asynchronous protocol](#asynchronous-protocol--non-blocking-commands-over-webrtc) · [Code as Policies](#code-as-policies--python-programs) · [Hybrid interface](#hybrid-interface--pixel-queries-commands-and-hotkeys) · [Hierarchical delegation](#hierarchical-delegation--high-level-agent-to-specialist-policy)
- **[Related research](#related-research)** — [Streaming RUA](#streaming-rua) · [GUI4RUA](#gui4rua) · [Time-sensitive benchmarks](#time-sensitive-benchmarks) · [GUI benchmarks](#gui-benchmarks) · [Open-source Skydive alternatives](#open-source-skydive-alternatives)
- **[Open questions](#open-questions)** — Latency, System 2 / System 0 boundary, and evaluation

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

## Notable demos

Eighteen curated, non-redundant demos selected from hundreds of community recordings—spanning early viral milestones, hierarchical tactile control, diverse hardware skills, mobile humanoids, long-horizon simulation, and real-time failure limits. (Demos covered in [Control interfaces](#control-interfaces), such as Nikhil Abraham’s dual-arm gift box and RoboTwin 2.0, are not repeated here.)

### Early and viral pioneers

<table>
<tr>
<td width="32%"><a href="https://x.com/joshgruenstein/status/2132690652102037679"><img src="assets/sonny-block.jpg" alt="A gripper holding an orange block over a box" width="320"></a></td>
<td><a href="https://x.com/joshgruenstein/status/2132690652102037679"><strong>Tutor Intelligence · Voice-guided pick and place</strong></a><br>Hardware. One of the earliest viral hardware demos. Josh Gruenstein gives a spoken instruction; Skydive uses four camera views to guide the robot and drop an orange block into a cardboard box on the first attempt (~66 s).</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/aravindr93/status/2132662449820336511"><img src="assets/panda-redirect.jpg" alt="Simulated arm switching from a red block to a yellow one" width="320"></a></td>
<td><a href="https://x.com/aravindr93/status/2132662449820336511"><strong>Panda Bench · Changing the target mid-grasp</strong></a><br>Simulation. Early demonstration of live voice redirection by Aravind Rajeswaran. At 01:17, the operator asks for yellow while the arm holds red; the arm sets the red block down and adds the yellow one to the tower.</td>
</tr>
</table>

### Hierarchical control with specialist policies

<table>
<tr>
<td width="32%"><a href="https://x.com/SharpaRobotics/status/2133430460466463146"><img src="assets/sharpa-upright.jpg" alt="Simulation and real-world Franka arm with Sharpa dexterous hand standing a pin upright" width="320"></a></td>
<td><a href="https://x.com/SharpaRobotics/status/2133430460466463146"><strong>Sharpa CraftNet (System 0) + Franka · Standing a pin upright</strong></a><br>Hardware &amp; simulation (1× split screen). Skydive provides high-level guidance while Sharpa’s CraftNet (System 0) runs high-frequency tactile control on a 22-DoF dexterous hand mounted on a Franka arm, rotating a small pin upright in seconds in both simulation and the real world.</td>
</tr>
<tr>
<td width="32%"><a href="https://www.xiaohongshu.com/explore/6b225e21000000001203db66"><img src="assets/s0-bulb.jpg" alt="Simulated dexterous hand holding a light bulb next to a socket" width="320"></a></td>
<td><a href="https://www.xiaohongshu.com/explore/6b225e21000000001203db66"><strong>S0 Dexterous Hand · Screwing a bulb and hammering a nail</strong></a><br>Simulation. liang heng has Skydive set wrist and object reference trajectories through a browser panel while a low-level S0 controller coordinates the simulated hand’s 20 degrees of freedom for contact-rich tool use.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/hongyu39608/status/2133234380944572841"><img src="assets/lavira-tabletop.jpg" alt="Physical robot arm reaching for a green starfruit among cluttered objects" width="320"></a></td>
<td><a href="https://x.com/hongyu39608/status/2133234380944572841"><strong>LaViRA + Skydive · Selecting objects on a crowded table</strong></a><br>Hardware. Hongyu Ding pairs Skydive with LaViRA on a physical arm to locate and reach for a requested green starfruit among cluttered colorful objects.</td>
</tr>
</table>

### Diverse real-world manipulation

<table>
<tr>
<td width="32%"><a href="https://x.com/lucyjcai/status/2133300419321561531"><img src="assets/lucy-arm.jpg" alt="Physical robot arm sweeping blue pieces across a wooden table" width="320"></a></td>
<td><a href="https://x.com/lucyjcai/status/2133300419321561531"><strong>Most Robotic · Whiteboard writing, sweeping and box closing</strong></a><br>Hardware. Lucy Cai gives spoken instructions while Skydive holds <code>WASD</code> keys and moves the mouse continuously to write on a whiteboard, sweep pieces with a tool, and close a box. A <a href="https://x.com/lucyjcai/status/2133300421326446936">follow-up clip</a> places a drink in a tray and nods on request.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/runtimesi/status/2132733325467082883"><img src="assets/runtime-trunk.jpg" alt="Robot arm drawing an elephant trunk on paper" width="320"></a></td>
<td><a href="https://x.com/runtimesi/status/2132733325467082883"><strong>Runtime · Drawing an elephant’s trunk with visual feedback</strong></a><br>Hardware. Non-prehensile trajectory control: the physical arm takes 106 s to draw and refine an elephant’s trunk on paper using live visual feedback, compared side by side against other controllers.</td>
</tr>
<tr>
<td width="32%"><a href="https://www.xiaohongshu.com/explore/6b22cee7000000001203cbd4"><img src="assets/mesh-basket-tilt.jpg" alt="Three side-by-side hardware trials showing basket tilting and clearing tape" width="320"></a></td>
<td><a href="https://www.xiaohongshu.com/explore/6b22cee7000000001203cbd4"><strong>Emergent workarounds · Tilting a mesh basket and clearing tape</strong></a><br>Hardware. When the gripper cannot fit inside a black mesh basket, Skydive adapts by lifting and tilting the entire basket over a white one; in a second task, it moves an obstructing roll of tape aside before reaching for a screw.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/xiang_rou67389/status/2132892583198347608"><img src="assets/so101-paper-transfer.jpg" alt="Low-cost SO-101 arm lifting a crumpled paper ball between two dishes" width="320"></a></td>
<td><a href="https://x.com/xiang_rou67389/status/2132892583198347608"><strong>SO-101 · Direct servo control and recovery after two misses</strong></a><br>Hardware. Low-cost open-source arm driven via six joint sliders without ROS 2. After two missed grasps, Skydive adjusts and moves a crumpled paper ball between two dishes (5× playback; also on <a href="https://www.xiaohongshu.com/explore/6b21d458000000000902d992">Xiaohongshu</a>).</td>
</tr>
</table>

### Mobile manipulation and humanoids

<table>
<tr>
<td width="32%"><a href="https://www.xiaohongshu.com/explore/6b215b53000000000401aeea"><img src="assets/mobile-dual-arm.jpg" alt="Wheeled dual-arm robot operating in a home environment" width="320"></a></td>
<td><a href="https://www.xiaohongshu.com/explore/6b215b53000000000401aeea"><strong>Home mobile dual-arm · Coordinating base, torso and both arms</strong></a><br>Hardware. Widely shared demo (3白) coordinating a wheeled base, torso, and two arms with Skydive in a home environment. The author notes network latency and dual-arm inverse kinematics issues.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/make_robot_go/status/2133093693548539976"><img src="assets/voxel-sorting.jpg" alt="Voxel mobile robot viewed from an office security camera and wrist views" width="320"></a></td>
<td><a href="https://x.com/make_robot_go/status/2133093693548539976"><strong>Voxel · Trash sorting via an office security camera</strong></a><br>Hardware. Ros Shinkle’s team asks Skydive to operate Voxel through an unfamiliar control panel using an office security camera plus wrist views, navigating around a table toward waste bins (no sorting success rate reported).</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/Shi_Soul/status/2132712395860762666"><img src="assets/xie-g1.jpg" alt="Simulated Unitree G1 humanoid walking with a red bottle" width="320"></a></td>
<td><a href="https://x.com/Shi_Soul/status/2132712395860762666"><strong>Unitree G1 · Vision-only walking and bottle delivery</strong></a><br>Simulation (Humanoid). Weiji Xie steers a simulated G1 by keyboard from video alone—no proprioception or privileged state—while a locomotion policy handles walking and IK controls the hands to deliver a bottle after several attempts.</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/Nag1ovo/status/2133007888306049083"><img src="assets/bigym-g1-drawer.jpg" alt="Simulated Unitree G1 closing a kitchen drawer in BiGym 2.0" width="320"></a></td>
<td><a href="https://x.com/Nag1ovo/status/2133007888306049083"><strong>BiGym 2.0 · 50 Hz real-time Unitree G1 closing a drawer</strong></a><br>Simulation (Humanoid). In a 50 Hz real-time simulation with frozen GR00T-WBC locomotion (<a href="https://github.com/swirl-uk/BiGym2">BiGym2</a>), Skydive uses head and dual-wrist views to walk up and close the top kitchen drawer in ~40 s at 1× speed from one instruction.</td>
</tr>
</table>

### Long-horizon and dexterous simulation

<table>
<tr>
<td width="32%"><a href="https://x.com/YusenTheBot/status/2132692381476753865"><img src="assets/server-assembly.jpg" alt="Simulated arm assembling a server alongside a 17-item checklist" width="320"></a></td>
<td><a href="https://x.com/YusenTheBot/status/2132692381476753865"><strong>Server assembly · 17-step checklist and failed-boot recovery</strong></a><br>Simulation. Yusenthebot’s simulator provides preset assembly skills and a 17-check list. At 00:50 the power-on test flags a disconnected lead; Skydive fixes the connection and passes all 17 checks (also on <a href="https://www.xiaohongshu.com/explore/6b20c01f000000001203d729">Xiaohongshu</a>).</td>
</tr>
<tr>
<td width="32%"><a href="https://x.com/huxiao93612565/status/2132895861688488004"><img src="assets/piano-country-roads.jpg" alt="Two simulated ten-fingered arms playing an 88-key piano in MuJoCo" width="320"></a></td>
<td><a href="https://x.com/huxiao93612565/status/2132895861688488004"><strong>MuJoCo 88-key piano · Playing <em>Country Roads</em> with ten fingers</strong></a><br>Simulation. xiao hu guides two simulated arms at an 88-key piano where each note sounds only when a fingertip physically depresses a key in MuJoCo (<a href="https://github.com/Hu-xiao-max/robot_skydive">code</a>).</td>
</tr>
<tr>
<td width="32%"><a href="https://www.xiaohongshu.com/explore/6b210df5000000000202ea02"><img src="assets/tangram-rizon.jpg" alt="Simulated Rizon 4s fitting colored tangram pieces into a square frame" width="320"></a></td>
<td><a href="https://www.xiaohongshu.com/explore/6b210df5000000000202ea02"><strong>Rizon 4s · 59-minute, 983-command tangram puzzle</strong></a><br>Simulation. Long-horizon geometric planning stress test in Isaac Sim (Zane): using head/wrist views and a Python sandbox, Skydive issues 983 commands over 59 min 51 s (shown at 10×) to fit tangram pieces into a square frame.</td>
</tr>
</table>

### Real-time and force-feedback limits

<table>
<tr>
<td width="32%"><a href="https://x.com/ChaoYuTHU/status/2132852964607844609"><img src="assets/ruabench-timing.jpg" alt="Side-by-side comparison of paused vs real-time grasping on a moving conveyor" width="320"></a></td>
<td><a href="https://x.com/ChaoYuTHU/status/2132852964607844609"><strong>Paused vs. real-time moving conveyor grasping</strong></a><br>Simulation. Timing comparison by Chao Yu (THU): when simulation pauses between actions, Skydive recovers a missed mug grasp via the wrist view; in real time, the moving conveyor carries the target away before commands arrive (also on <a href="https://www.xiaohongshu.com/explore/6b212a42000000000f02bc48">Xiaohongshu</a>; motivated <a href="https://github.com/RLinf/RUABench">RUABench</a>).</td>
</tr>
<tr>
<td width="32%"><a href="https://www.xiaohongshu.com/explore/6b2365d4000000000d039117"><img src="assets/ur3-charger.jpg" alt="Physical UR3 robot arm aligning a charger plug with a power strip" width="320"></a></td>
<td><a href="https://www.xiaohongshu.com/explore/6b2365d4000000000d039117"><strong>UR3 charger insertion · Pausing on contact without force feedback</strong></a><br>Hardware. A physical UR3 aligns a charger with a power strip, then pauses upon contact because the visual panel provides no force feedback, asking a human operator to complete the final centimetre—highlighting why contact-rich tasks motivate tactile System 0 policies like Sharpa CraftNet.</td>
</tr>
</table>

## More demos

- **[LambdaHumanoid / Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)** — Browse robot platforms, manipulation tasks, failures and recoveries.
- **[Wanli-Lee / awesome-skydive](https://github.com/Wanli-Lee/awesome-skydive)** — Explore the robotics video index and demos from other domains.

## Control interfaces

Three design axes separate existing Skydive robotics setups: **who chooses the next action**, **whether physics waits for inference**, and **how much control is delegated to a local policy**.

| Interface | What the agent submits | Physics timing | Example |
| --- | --- | --- | --- |
| GUI controls | Button clicks, held keys or 3D drags mapped to predefined motions | Live (typical) | Browser controls · RoboTwin 2.0 |
| Single commands | One turn-blocking instruction that may span many motion steps | Paused between turns | Skydive Robot Harness |
| Asynchronous protocol | Non-blocking JSON commands over WebRTC with lookahead and cancellation | Real time (~1×) | RoboParty · skydive-RUA |
| Code as Policies | Python programs with variables, loops and conditional logic | Paused (sim) / Live (real) | SkyRUA |
| Hybrid interface | Pixel-to-3D depth queries, registered primitives and hotkeys | Live video (15 Hz) | PyRUA-Skydive |
| Hierarchical delegation | High-level visual assignments, targets or trajectories to a specialist controller | Decoupled fast loop | Embodive · Sharpa CraftNet |

### GUI · Buttons, keys and direct manipulation

Skydive operates a visual control panel. Designers control both granularity and interaction style—from discrete step buttons and keystrokes ([GUMI](https://showlab.github.io/Show-Harness/)) to continuous hold-to-move `WASD` + mouse teleoperation ([Most Robotic](https://x.com/lucyjcai/status/2133300419321561531)) and 3D drag / point-cloud handles ([robo-panda](https://github.com/vegetabledogzy/robo-panda), [LIBERO point-cloud dragging](https://www.xiaohongshu.com/explore/6b22a695000000000f0310f0)). The following demos do not identify their interfaces as GUMI.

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

### Single commands · One turn-blocking instruction

<table>
<tr>
<td width="32%"><a href="https://github.com/by-luckk/skydive-robot-harness"><img src="assets/skydive-robot-harness.jpg" alt="ARX X5 arms and three camera views" width="320"></a></td>
<td><a href="https://github.com/by-luckk/skydive-robot-harness"><strong>Skydive Robot Harness · RoboDojo</strong></a><br>Skydive reads three RGB views and types one command. The controller can execute many simulation steps before returning updated images and robot state. Physics pauses between submissions. The latest release expands replays to all 54 RoboDojo tasks and adds a printable ChArUco camera calibration kit.</td>
</tr>
</table>

### Asynchronous protocol · Non-blocking commands over WebRTC

Rather than automating a desktop browser, protocol bridges feed rendered camera panels directly over WebRTC and accept structured commands while simulation time keeps advancing. Unofficial [Freefall](https://github.com/colonelpanic8/freefall)-based bridges explore similar headless loops.

<table>
<tr>
<td width="32%"><a href="https://github.com/Roboparty/skydive-RUA"><img src="assets/roboparty-six-lifts.jpg" alt="Six synchronized RoboDojo pickup trials showing final lift heights" width="320"></a></td>
<td><a href="https://github.com/Roboparty/skydive-RUA"><strong>RoboParty · skydive-RUA</strong></a><br>A Go WebRTC daemon (<code>ruad</code>, targeting 24 fps H.264) streams camera panels directly to Skydive and receives JSON commands over the data channel while RoboDojo runs at <strong>0.996× real time</strong> without pausing. Supports one-step endpoint lookahead verification and mid-motion action cancellation when goals change.</td>
</tr>
</table>

### Code as Policies · Python programs

<table>
<tr>
<td width="32%"><a href="https://github.com/HexaFuture/SkyRUA"><img src="assets/skyrua-parallel.jpg" alt="Two RoboDojo episodes beside a Python editor" width="320"></a></td>
<td><a href="https://github.com/HexaFuture/SkyRUA"><strong>SkyRUA · RoboDojo &amp; real arms</strong></a><br>Skydive writes Python in a browser. A program can call several robot functions, query depth-based <code>to_world</code> coordinates, and retain variables across submissions. In simulation, physics pauses while the agent writes code; the latest release also drives physical dual AgileX PiPER-X arms and a Franka Research 3 live.<br><b>Variants</b> · <a href="https://www.xiaohongshu.com/explore/6b22a3db000000000202e640">ThreadRUA</a> assigns each arm its own Python session so Skydive can draft the next move while the other arm retreats; <a href="https://github.com/arpitg1304/armature">Armature</a> lets Skydive submit a full 57-step motion plan in one turn.</td>
</tr>
</table>

### Hybrid interface · Pixel queries, commands and hotkeys

<table>
<tr>
<td width="32%"><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Skydive"><img src="assets/pyrua-skydive.jpg" alt="PyRUA multi-camera video feed" width="320"></a></td>
<td><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Skydive"><strong>PyRUA-Skydive · LIBERO, RoboDojo and RoboCasa365</strong></a><br>The bridge streams multiple camera views at 15 Hz. The agent combines three input modes across turns.<br><b>Click</b> · Query a pixel’s 3D surface position using camera depth. The arm stays still.<br><b>Text</b> · Call one registered primitive, such as <code>move_to</code>, then inspect the result. A second call in the same message is rejected.<br><b>Hotkey</b> · Press <code>S</code> to read state or <code>E</code> / <code>D</code> to open / close the right gripper. <a href="https://github.com/DAGroup-PKU/PyRUA-Lean/blob/80838c818d8cadf0ca5f4cd409378ab053e77a33/docs/skydive/RECIPE.md">Action mapping</a> · A <a href="https://x.com/zhoudaquan21/status/2133024259069083917">hardware test</a> completes a pen-in-holder task in 28.2 s (vs. 30 s for PyRUA-Coder 1.0 on the same primitives).</td>
</tr>
</table>

### Hierarchical delegation · High-level agent to specialist policy

Instead of commanding end-effector steps directly, Skydive acts as a high-level visual planner ("System 2") that sends semantic assignments, goals, or reference trajectories to a fast local controller ("System 0/1"). See also [Sharpa CraftNet](#hierarchical-control-with-specialist-policies) (100 Hz tactile hand) and [BiGym 2.0](#mobile-manipulation-and-humanoids) (GR00T-WBC locomotion) in Notable demos.

<table>
<tr>
<td width="32%"><a href="https://github.com/AnAQwQ/Embodive"><img src="assets/embodive.jpg" alt="AgiBot G1 dual-arm sorting view with head, wrist and external cameras" width="320"></a></td>
<td><a href="https://github.com/AnAQwQ/Embodive"><strong>Embodive · AgiBot G1 &amp; ARX X5</strong></a><br>Skydive sees a single image and a sorting rule and outputs a compact bin assignment (such as <code>13|2|4</code>) over Freefall. Local controllers handle inverse kinematics, two-finger contact checks, and single-frame grasp recovery at 240 Hz in Isaac Sim.</td>
</tr>
</table>

## Related research

### Streaming RUA

<table>
<tr>
<td width="32%"><a href="https://github.com/synsis/StreamRUA"><img src="assets/stream.png" alt="StreamRUA architecture" width="320"></a></td>
<td><a href="https://github.com/synsis/StreamRUA"><strong>StreamRUA · Full-Duplex Streaming Robot-Use Agents</strong></a><br>Dispatches typed DSL lines immediately on newline with commit-time 3D checks, silent JIT pose re-binding, and mid-stream <code>aclose()</code> preemption. With DeepSeek-V4.1-Flash-1214, v1.0.0 reports <strong>51/80 (63.8%)</strong> on LIBERO-PRO (25.7 s mean wall-clock), <strong>23/25 (92.0%)</strong> on RoboSuite 1.5, <strong>9/12 (75.0%)</strong> on pure-RGB dual-arm RoboDojo, and <strong>70.0%</strong> under 20 Hz human overrides (0.41 s dispatch), alongside transfer runs on GPT-6.3-Astra.</td>
</tr>
<tr>
<td width="32%"><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Duplex"><img src="assets/pyrua-duplex.png" alt="PyRUA-Duplex streaming execution and mid-motion preemption timeline" width="320"></a></td>
<td><a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Duplex"><strong>PyRUA-Duplex · Skydive-Style Full-Duplex Streaming Harness</strong></a><br>Runs complete Python statements while PyRUA-Coder 1.0 is still decoding, prefetches SAM 3 asynchronously, tracks moving targets via 5 Hz RGB-D visual servo, and supports 0.2 ms mid-flight preemption and hand-intrusion safety halts. Cuts mean 10-task RoboDojo policy time from 121.9 s to <strong>83.6 s (1.46×)</strong> at <strong>81/100</strong> success, and lifts dynamic LIBERO-MAX from 158/240 to <strong>172/240</strong>. <a href="https://dagroup-pku.github.io/pyrua-duplex/">Project page</a></td>
</tr>
<tr>
<td width="32%"><a href="https://github.com/OpenDCAI/Robodive"><img src="assets/robodive.svg" alt="Robodive three-clock full-duplex streaming architecture" width="320"></a></td>
<td><a href="https://github.com/OpenDCAI/Robodive"><strong>Robodive · Three-Clock Full-Duplex Streaming Harness</strong></a><br>Decouples cloud SSE planning (0.4–1.3 Hz), local SAM 3 RGB-D tracking (5–30 Hz), and <em>C</em><sup>2</sup> trajectory blending (50–100 Hz) with &lt;2 ms mid-air abort and zero simulator oracle. With GPT-6.2 Astra: <strong>33/40</strong> Base LIBERO, <strong>19/28</strong> LIBERO-Plus, <strong>100/160</strong> LIBERO-Pro, <strong>17/32</strong> RoboTwin 2.0, and <strong>9/32</strong> RoboDojo. <a href="https://robodives.github.io/">Project page</a></td>
</tr>
</table>

- **Related real-time & speculative RUA papers:** [SpecRUA](https://arxiv.org/abs/2612.14929) (speculative perception and action overlap) · [Fast-RUA](https://arxiv.org/abs/2612.06021) & [FlashRUA](https://arxiv.org/abs/2612.13580) (low-latency real-time RUA post-training) · [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) (27B coding-based RUA).

### GUI4RUA

<table>
<tr>
<td width="32%"><a href="https://showlab.github.io/Show-Harness/"><img src="assets/show.jpg" alt="Show-Harness project overview" width="320"></a></td>
<td><a href="https://showlab.github.io/Show-Harness/"><strong>Show-Harness · Just a VLM Agent Can Play Robots</strong></a><br>The same semantic actions map to different robot controllers. GUMI (GUI Manipulation Interface) exposes those actions through keystrokes so humans and GUI agents can collect demonstrations. <a href="https://arxiv.org/abs/2609.10522">Paper</a></td>
</tr>
</table>

### Time-sensitive benchmarks

<table>
<tr>
<td width="32%"><a href="https://github.com/roboclockai/roboclock"><img src="assets/roboclock.jpg" alt="RoboClock overview across five domains and three temporal constraints" width="320"></a></td>
<td><a href="https://github.com/roboclockai/roboclock"><strong>RoboClock · Time-Aware Robotic Intelligence Benchmark</strong></a><br>60 time-critical dual-ARX-X5 manipulation tasks across laboratory, healthcare, household, industry, and sports domains testing temporal windows, event-reactive deadlines, and throughput under latency-aligned evaluation (<code>LTSR</code>), with real-time browser controls for computer-use agents. <a href="https://arxiv.org/abs/2611.32233">Paper</a> · <a href="https://roboclockai.github.io/">Webpage</a></td>
</tr>
</table>

- **[RUABench](https://github.com/RLinf/RUABench)** — 65 time-sensitive cross-embodiment manipulation tasks (73 evaluation units) in Isaac Sim 5.1 / Isaac Lab spanning single-arm, bimanual gripper, FR3 + 22-DoF Sharpa dexterous hand, and bimanual dexterous hands across four timing regimes (`offline`, `0.125×`, `0.25×`, and `1.0×` real time).

### GUI benchmarks

<table>
<tr>
<td width="32%"><a href="https://github.com/vegetabledogzy/robo-panda"><img src="assets/robo-panda.jpg" alt="Four parallel MuJoCo browser environments in robo-panda" width="320"></a></td>
<td><a href="https://github.com/vegetabledogzy/robo-panda"><strong>robo-panda · MuJoCo Benchmark for GUI Agents</strong></a><br>48 blind MuJoCo manipulation tasks with 1–16 parallel browser workers, comparing drag vs. XYZ jog panels across Panda, UR5e, and simulated dexterous hands.</td>
</tr>
</table>

- **Related benchmarks & analyses:** [BiGym 2.0](https://arxiv.org/abs/2610.07594) (walking Unitree G1 household benchmark with VR demos, coding-agent rollouts, and `bigym-teleop` browser controls) · [An Unexpected Robot Policy](https://arxiv.org/abs/2609.24170) (analysis of VLM failures across 42 RoboDojo tasks).

### Open-source Skydive alternatives

<table>
<tr>
<td width="32%"><a href="https://github.com/walidboulanouar/freefall"><img src="assets/freefall.png" alt="Freefall streaming screen and voice architecture" width="320"></a></td>
<td><a href="https://github.com/walidboulanouar/freefall"><strong>Freefall</strong></a><br>Open-source voice and screen agent for macOS (with Windows/Linux previews) that works with any model—OpenAI, Anthropic, Gemini, OpenRouter, or local servers—streaming change-gated frames, executing planner lines as they arrive, and delegating quick checks to a fast decision model behind a safety gate.</td>
</tr>
<tr>
<td width="32%"><a href="https://github.com/saadkamal/opensky"><img src="assets/opensky.png" alt="Opensky cross-platform open-source voice desktop agent" width="320"></a></td>
<td><a href="https://github.com/saadkamal/opensky"><strong>Opensky</strong></a><br>Cross-platform open-source desktop agent for macOS, Windows, and Linux with signed installers. Supports voice and text control via ChatGPT, Gemini Live, OpenAI-compatible APIs, or fully offline execution with Ollama and local Whisper.</td>
</tr>
</table>

- **More alternatives:** **[manuelpaulo / awesome-skydive-alternatives](https://github.com/manuelpaulo/awesome-skydive-alternatives)** — Side-by-side comparison of 120+ open-source Skydive alternatives across platforms, models, local/offline support, safety controls, and maturity.

## Open questions

Looking across the benchmarks, demos, control interfaces, and related research above points to three open directions:

- **Streaming inference & real-time latency.** Most high-scoring setups pause physics between turns. Under 1× wall-clock time ([skydive-RUA](https://github.com/Roboparty/skydive-RUA/blob/41c1767e90a4059b5ad1c386e19810013ac6fb9d/docs/robodojo/README.md), [RoboClock](https://x.com/YujieZhao455906/status/2133299327309382015), [moving-conveyor trials](https://x.com/ChaoYuTHU/status/2132852964607844609)), 0.7–1.5 s action round trips cause dynamic tasks to fail. How should interfaces support continuous streaming actions, lookahead verification, and mid-motion preemption?
- **Where to draw the System 2 / System 0 boundary.** Direct GUI/joint control struggles with contact-rich insertion and multi-finger dexterity ([UR3 pausing on contact](https://www.xiaohongshu.com/explore/6b2365d4000000000d039117), [pure-Skydive dexterous-hand failure](https://x.com/HaoZhe1451/status/2132894316800647406)), whereas pairing Skydive with a high-frequency tactile or locomotion specialist ([Sharpa CraftNet](https://x.com/SharpaRobotics/status/2133430460466463146), [BiGym 2.0](https://x.com/Nag1ovo/status/2133007888306049083)) solves much harder physical tasks. What minimal intermediate representation—waypoints, reference trajectories, semantic goals, or skill triggers—generalizes best across embodiments?
- **Reproducible, latency-honest evaluation.** Community clips mix paused and real-time clocks, cherry-picked takes, iterative prompt edits, and hidden scripted skills. How can we standardize latency-aligned benchmarks ([RoboClock](https://github.com/roboclockai/roboclock), [RUABench](https://github.com/RLinf/RUABench), [robo-panda](https://github.com/vegetabledogzy/robo-panda)) so general computer-use agents and specialist VLAs/RUAs are compared fairly?

---

**Source snapshots · 2026-12-17**  
Thumbnails and notes · [LambdaHumanoid@679fc9e](https://github.com/LambdaHumanoid/Awesome-skydive-robotics/tree/679fc9eae11a0d9f5ff479b421215b27a0bd4ead) · Additional notes · [Wanli-Lee@1a20aa8](https://github.com/Wanli-Lee/awesome-skydive/tree/1a20aa84c22be940c58708c1d03a0d75c8cc5d8c)  
Interface & research figures · [Embodive@b45a647](https://github.com/AnAQwQ/Embodive/blob/b45a647cb11dbb43279af86cb9ede386b54b34a5/media/g1_head.jpg) · [StreamRUA@449cc38](https://github.com/synsis/StreamRUA/blob/449cc3846a3046a8a8fb07722f4a8d8e5a4aecef/paper/figures/arch_diagram.png) · [PyRUA-Duplex@344d049](https://github.com/DAGroup-PKU/PyRUA-Lean/blob/344d04922c56a0d6cbfe0c7b3aefc61a857ea0e0/assets/duplex/architecture_timeline.png) · [Robodive@86b6f09](https://github.com/OpenDCAI/Robodive/blob/86b6f09d9f0fffb895a50785054b2e6a49805a0c/assets/system_architecture.svg) · [RoboClock@4f569d5](https://github.com/roboclockai/roboclock/blob/4f569d564393a7624eeba1c18bbf493f289e647e/docs/images/readme/overview.png) · [Freefall@8fc22dd](https://github.com/walidboulanouar/freefall/blob/8fc22dd0255aebf05d1aa777dd2920ebdcdd472a/assets/freefall-feature-how-it-works.png) · [Opensky@57b982d](https://github.com/saadkamal/opensky/blob/57b982d982fbd126dead40c06f2dbcadb8a16576/docs/banner.png) · [robo-panda@6952f4c](https://github.com/vegetabledogzy/robo-panda/blob/6952f4c2d143b322d68b7aeb85e13663f18c0066/media/readme/parallel.jpg) · [Show-Harness poster](https://showlab.github.io/Show-Harness/assets/videos/posters/_main.jpg)
