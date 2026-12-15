# Week 5 — Mentor Facilitation Guide
### Motors, vendordeps & the swerve drivetrain

**One-line goal for the hour:** students understand how our swerve bot is put together — Kraken/Falcon motors on CTRE Phoenix 6, four modules, a Pigeon 2 — drive it in **simulation**, find their way around last year's **AdvantageKit swerve** code, and write + test the one bit of module math that makes swerve work.

**Phase B begins.** This is the first week on *real robot code*. We still stay in **simulation** today; the first deploy to the actual bot is **Week 6**.

**You are teaching:** a mixed group, now looking at a big, real codebase for the first time. The goal is **orientation, not mastery** — nobody writes a swerve drive in an hour. They should leave able to *name the parts* and *drive it in sim*.

**Format:** standard 60-minute template (10 warm-up · 10 concept+demo · 35 lab · 5 wrap).

**Pairs with:** the Week 5 student lab and the `swerve-basics-week5` starter (verified: `SwerveMath` — `wrapDegrees`, `shortestDelta`, `optimize` — compiles clean and passes 23/23).

> **Mentor decision baked in:** our stack is **CTRE Phoenix 6** (Kraken/Falcon = TalonFX, **Pigeon 2** gyro, **CANcoders**) running an **AdvantageKit TalonFX swerve template**. All of this week is written for that stack.

---

## Before class — mentor prep checklist
- [ ] **Last year's swerve project opens and simulates** on your machine (the AdvantageKit TalonFX swerve template). Do a dry run of the sim drive before class.
- [ ] If you'd rather start clean, have a fresh **AdvantageKit TalonFX swerve template** downloaded from the AdvantageKit GitHub release, opened in VS Code, with **Set Team Number → 1721** done.
- [ ] Vendordeps present (they ship **with** the template): **AdvantageKit** and **CTRE Phoenix 6**. Confirm `./gradlew build` succeeds.
- [ ] **AdvantageScope** installed — you'll use its field view to *see* the sim robot drive. (Full AdvantageScope is Week 8–9; today it's just "look, it moves.")
- [ ] A controller for the sim, or plan to drive with **Keyboard 0** (same Sim GUI trick as Week 3/4 — drag it to Joystick slot 0, **Map gamepad**).
- [ ] `swerve-basics-week5` reference branch ready for the `SwerveMath` exercise.

**Most common friction:** the swerve codebase is *big* and new students feel lost. Pre-empt it: "You are not expected to understand every file today. We're learning the *map*, and driving it."

---

## Board / screen setup (draw once, leave it up)

```
                     THE SWERVE DRIVETRAIN
     ┌───────────┐                         ┌───────────┐
     │ Module FL │   each module =         │ Module FR │
     │ drive +   │   • drive motor (TalonFX)│ drive +  │
     │ steer +   │   • steer motor (TalonFX)│ steer +  │
     │ CANcoder  │   • CANcoder (angle)     │ CANcoder │
     └───────────┘                         └───────────┘
            ╲           Pigeon 2 (gyro)          ╱
             ╲        in the center: heading    ╱
     ┌───────────┐                         ┌───────────┐
     │ Module BL │     All 8 motors + 4    │ Module BR │
     │           │     CANcoders + Pigeon  │           │
     │           │     talk over the CAN bus│          │
     └───────────┘                         └───────────┘

   chassis speed (vx, vy, ω)  ──kinematics──►  4 module targets (speed, angle)
```

The message: *a swerve drive is just four independently-steered wheels. The code's whole job is to turn "go this way and spin this fast" into a speed + angle for each of the four modules.*

---

## Minute-by-minute

### 0:00–0:10 — Warm-up & framing
- Recap Phase A in one line: "You can build a subsystem and command in sim. Today you meet the biggest subsystem on the robot — the drivetrain — and it's real."
- Set expectations hard: **orientation, not mastery.** Name the parts, drive it in sim, understand one key idea (angle optimization).
- Point at the board: four modules + a gyro, all on the CAN bus. The code turns chassis motion into four (speed, angle) targets.

### 0:10–0:20 — Concept + live demo
Four ideas, each tied to our real hardware/code:

1. **Brushless motors & controllers.** Our Krakens/Falcons are **TalonFX** motor controllers on **CTRE Phoenix 6**. You command them over the **CAN bus** (a shared wire all devices talk on). You don't set raw voltage in your logic — you ask for a velocity or an angle and the controller + firmware handle it.
2. **Vendordeps.** Talking to CTRE hardware needs the **Phoenix 6** vendor library; AdvantageKit needs **its** vendordep. These are JSON files under `vendordeps/` — *they already ship with the template*, so this week it's "notice they're there," not "install them." (We installed our first vendordep-free project back in Week 1; real vendordeps arrive now.)
3. **What a swerve module is.** drive motor + steer motor + an absolute angle sensor (**CANcoder**). Four of them + a **Pigeon 2** gyro = a swerve drive. Kinematics converts one chassis motion into four module targets.
4. **The IO layer (light touch).** In the AdvantageKit template, each piece of hardware hides behind an **IO interface** — `ModuleIO` has a real version (`ModuleIOTalonFX`) and a sim version (`ModuleIOSim`). That's why the *same* `Drive` code runs on the real robot and in simulation — you just swap the IO. *We go deep on why (replay) in Week 10; today just know the shape.*

**Live demo (~5 min):** open last year's swerve project. Simulate it, open **AdvantageScope**, and **drive the robot around the field view** with the controller. Then do a 60-second code tour (next section's file map) — point, don't explain line-by-line. End on: "It looks huge, but it's four modules and a gyro behind IO interfaces."

> **Why this demo matters:** seeing the robot actually drive in sim turns an intimidating wall of files into "oh — *this* makes *that* move."

### 0:20–0:55 — Hands-on lab

**Core path (everyone):**
1. Open last year's swerve project (or the fresh template); `./gradlew build` succeeds.
2. **Simulate** it, open AdvantageScope, and **drive the sim robot** (controller or Keyboard 0).
3. **Tour the map** (the student lab lists the files): find `Drive`, `Module`, `ModuleIOTalonFX`, `GyroIOPigeon2`, `TunerConstants`. Find where `RobotContainer` picks `new ModuleIOTalonFX(...)` and `new GyroIOPigeon2()`.
4. **Write the math:** in the `swerve-basics-week5` pack, complete `SwerveMath.optimize` and run `./gradlew test`.

**Verify per pair:** ✅ they can drive the robot in sim · ✅ they can point to the four modules and the gyro in the code · ✅ their `optimize` test passes and they can explain the "never turn more than 90°" idea.

**Stretch path:**
- Open `TunerConstants.java` — find `kWheelRadius`, the gains, and an encoder offset. Discuss what Tuner X generates and why it's regenerated per-robot.
- In `SwerveMath`, add a test for a wraparound case you pick; explain why `shortestDelta` needs the wrap.
- Trace one value: how does a `ModuleIO` *input* (e.g. drive position) get logged? (A soft preview of Week 8 + 10.)

**Floating priorities:** (1) build failures (vendordep/Phoenix issues — usually a stale offline maven; have them rebuild); (2) "I'm lost in the files" — redirect to the 5-file map, nothing else; (3) the `optimize` angle-wrap edge cases.

### 0:55–1:00 — Wrap & homework
- Confirm every pair drove the sim robot and found the four modules.
- Recap: "Four modules (drive + steer + CANcoder) and a Pigeon 2, on CAN, behind IO interfaces. Kinematics → four (speed, angle) targets → `optimize` so no wheel turns more than 90°."
- **Homework:** make sure your copy of the swerve project builds + simulates at home; skim `Drive.java` and find `runVelocity`. **Next week we deploy to the real robot.**

---

## The 5-file map (your code-tour cheat sheet)

| File | What it is |
|---|---|
| `Drive.java` | The drivetrain **subsystem**. Holds the kinematics + `SwerveDrivePoseEstimator`, exposes `runVelocity(...)`, and the PathPlanner config. The "brain." |
| `Module.java` | One swerve module — wraps a `ModuleIO` and runs the module's control. ×4. |
| `ModuleIO` / `ModuleIOTalonFX` / `ModuleIOSim` | The **IO layer**: an interface + the real (TalonFX + CANcoder) and simulation implementations. Swapped in `RobotContainer`. |
| `GyroIO` / `GyroIOPigeon2` | The gyro behind an IO interface — our **Pigeon 2**. |
| `generated/TunerConstants.java` | **Generated by CTRE Tuner X** — wheel radius, gear ratios, drive/steer gains, CANcoder offsets, `kSpeedAt12Volts`. Regenerated per robot. |

*(Also around: `PhoenixOdometryThread` — reads odometry at 250 Hz on CAN FD / 100 Hz on RIO CAN; `RobotContainer` — picks the IO implementations.)*

---

## Anticipated student questions

**"Why so many files for a drivetrain?"** Because it does a lot *and* it's built so the same code runs on the real bot and in sim (the IO layer). You don't need all of it today — the 5-file map is enough.

**"What's Phoenix 6 / a TalonFX?"** Phoenix 6 is CTRE's software library; a TalonFX is the motor controller built into a Kraken/Falcon. You command it over CAN; its firmware runs the tight control loops.

**"What's a vendordep?"** A vendor's library (CTRE, REV, AdvantageKit) added to the project as a JSON under `vendordeps/`. Ours came with the template.

**"Why never turn more than 90°?"** Because a wheel pointing backwards and spinning in reverse pushes the robot the *same* way as pointing forward and spinning forward — so if the target is more than 90° away, flipping is the faster steer. That's `optimize`.

**"Do we have to understand the IO layer?"** Not this week. Know it exists and why (same code, real or sim). The full story — deterministic replay — is Week 10.

---

## Differentiation summary

| | New to programming | Knows Java already |
|---|---|---|
| **Focus** | Drive it in sim; name the parts; get `optimize` passing. | `TunerConstants`, the IO split, tracing a logged input. |
| **Success** | Robot drives in sim; can point to the 4 modules; `optimize` test green. | Can explain the IO layer and what Tuner X generates. |

---

## Contingencies
- **Build won't succeed (vendordep/Phoenix):** re-import the AdvantageKit maven-offline zip, or use your known-good copy; don't burn the hour here — pairs can share a working build for the tour.
- **No AdvantageScope yet:** the sim still runs; drive it and watch the console/odometry, and save the visual payoff for the mentor machine.
- **Totally lost:** collapse the scope to just "drive the sim robot" + "finish `optimize`." Both are real wins.

---
*Part of the FRC Java 12-Week Program (frc-java-12-week-program.md). Opens Phase B (real-robot programming). Stack: CTRE Phoenix 6 + AdvantageKit swerve.*
