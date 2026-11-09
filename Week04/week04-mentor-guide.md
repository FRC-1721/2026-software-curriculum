# Week 4 — Mentor Facilitation Guide
### The command-based framework

**One-line goal for the hour:** every student builds a working `Subsystem` with a **default command** and a **button-bound command**, runs it in simulation, and watches the scheduler drive it — closing out Phase A.

**You are teaching:** a mixed group. This is the payoff week of Phase A — Weeks 2–3's enums, methods, and lambdas now snap into the framework real robots use. The concepts are new for everyone, so the split narrows; lean on Week 3's lambda work.

**Format:** standard 60-minute template (10 warm-up · 10 concept+demo · 35 lab · 5 wrap).

**Pairs with:** the Week 4 student lab and the `java-command-based-week4` starter (verified: the `FlywheelModel` logic is unit-tested and passes; the subsystem, container, and Robot type-check against the WPILib 2026 command API). The starter's `Flywheel.periodic()` prints `Flywheel RPM: …` to the console so the speed is visible with no dashboard setup.

---

## Before class — mentor prep checklist
- [ ] Everyone finished Week 3 (a green state-machine test). Quick fix as they settle if not.
- [ ] `java-command-based-week4` reference branch ready (with the Gradle wrapper) for clone-and-run.
- [ ] Know the template distinction cold: Weeks 1–3 used **Timed Robot**; **Week 4 uses the `Command Robot` template**, which scaffolds `RobotContainer` and adds the WPILib **New Commands** vendordep. Have students generate that (or use the reference branch).
- [ ] Draw the scheduler diagram on the board (below).
- [ ] Sim button mapping ready: **A = spin up** (held). **Where the speed shows:** the starter prints `Flywheel RPM` to the **VS Code terminal** while you hold A — that's what students watch climb.

**Most common friction:** (1) using the wrong template (Timed Robot has no `RobotContainer`); (2) forgetting that a subsystem needs a **default command** to do anything at rest; (3) `Command.schedule()` is **deprecated in 2026** — bind commands to triggers instead, or use `CommandScheduler.getInstance().schedule(...)`.

---

## Board / screen setup (draw once, leave it up)

```
  Every 20 ms, Robot.java calls:  CommandScheduler.getInstance().run()
                                              │
        ┌─────────────────────────────────────┼─────────────────────────────┐
        ▼                                     ▼                              ▼
  poll TRIGGERS            run SCHEDULED COMMANDS          call each SUBSYSTEM.periodic()
 (buttons, conditions)     (one per subsystem at a time)   (Flywheel advances its model)
        │                                     │
        └── A held? ── schedule spinUp(3000) ─┘   A released? → default command (idle) runs
```

The message: *you don't call motors directly. You bind controls to Commands, and the scheduler runs them — including the default command when nothing else is.*

---

## Minute-by-minute

### 0:00–0:10 — Warm-up & framing
- Recap Weeks 2–3: "You wrote methods, and a state machine driven by lambdas. Today those lambdas bind to *commands* — the real framework."
- Point at the diagram: three things happen every loop — poll triggers, run commands, run subsystem `periodic()`.
- Deliverable: *"a subsystem you control with a button in the sim, plus a default command that runs at rest."*

### 0:10–0:20 — Concept + live demo
Five terms, each tied to the starter code:

1. **Subsystem** — owns hardware; `Flywheel extends SubsystemBase`. Only one command uses it at a time (its "requirement").
2. **Command** — an action that uses subsystems. You get one from a factory like `flywheel.spinUp(3000)`.
3. **Default command** — runs whenever nothing else is using the subsystem. Here `idle()` coasts to a stop. *A subsystem with no default command just sits there.*
4. **Bindings** — in `RobotContainer`: `driver.a().whileTrue(flywheel.spinUp(3000))`. Also `onTrue`, `toggleOnTrue`.
5. **Trigger** — fires on ANY boolean, not just buttons: `new Trigger(flywheel::atSpeed).onTrue(Commands.print("at speed!"))`. (Note the Week-3 method reference — a `BooleanSupplier` again.)

**Live demo (~5 min):** open `Flywheel.java` — show `spinUp`, `idle`, and `periodic()` advancing the model (and printing the RPM). Open `RobotContainer` — show `setDefaultCommand` + the A binding. Simulate, set **Teleoperated**, hold **A**, and watch `Flywheel RPM: …` climb toward 3000 in the **VS Code terminal** (that print lives in `periodic()`); release, watch it fall back to 0. Then say the key line: **"I never called a motor — I bound a button to a command."**

> **Why this demo matters:** it makes the scheduler visible. Held button → command runs; released → default resumes. That loop is the mental model for the rest of the season.

### 0:20–0:55 — Hands-on lab

**Core path:**
1. Generate a **Command Robot** project (or open the reference).
2. Complete `Flywheel`: the `spinUp(rpm)` and `idle()` factories (`run(() -> ...)`), and `periodic()` calling `model.update(0.02)`.
3. In `RobotContainer`: `flywheel.setDefaultCommand(flywheel.idle());` and `driver.a().whileTrue(flywheel.spinUp(3000));`.
4. `./gradlew test` (the model tests pass) → simulate → hold A → watch the printed RPM ramp.

**Verify per pair:** ✅ model tests pass · ✅ holding A ramps the wheel up, release coasts it down · ✅ they can point to the default command and say when it runs.

**Stretch path:**
- Compose a command: `spinUp(3000).andThen(Commands.print("spun up"))`, or a `Commands.sequence(...)`.
- Add a second `Trigger` on a condition (e.g. print when velocity crosses a threshold).
- Bind `toggleOnTrue` on another button and compare with `whileTrue`.

**Floating priorities:** (1) wrong template / missing `RobotContainer`; (2) no default command set → "nothing happens at rest"; (3) trying to call `.schedule()` — steer them to bindings (it's deprecated).

### 0:55–1:00 — Wrap & homework (end of Phase A)
- Confirm each pair can drive the subsystem from the controller in sim.
- Recap: "Subsystem owns it, Command acts on it, the scheduler runs it, the default command fills the gaps."
- **Phase A checkpoint:** can independently create a subsystem + command and drive it in simulation. Note anyone who needs catch-up lab time.
- **Homework:** add one more command (a second button or a small `sequence`); read ahead — Week 5 puts a real motor behind this subsystem.

---

## Anticipated student questions

**"Timed Robot vs Command Robot template?"** Command Robot scaffolds `RobotContainer` and adds the command vendordep. Weeks 1–3 didn't need it; Week 4 on does. Use Command Robot.

**"Nothing happens when I let go of the button."** You probably didn't set a default command. `flywheel.setDefaultCommand(flywheel.idle())` — that's what runs when nothing else is.

**"Where do I see the speed?"** The starter prints `Flywheel RPM` to the VS Code terminal from `periodic()` while you hold A. (A live graph is telemetry — Week 8, with Epilogue + AdvantageScope.)

**"Can't I just call `spinUp().schedule()`?"** `Command.schedule()` is deprecated in 2026. Bind it to a trigger instead (`whileTrue`/`onTrue`), or use `CommandScheduler.getInstance().schedule(...)` if you truly must schedule manually.

**"What does `whileTrue` vs `onTrue` do?"** `whileTrue` runs the command while the trigger is true and cancels it when false; `onTrue` starts it once when the trigger becomes true and lets it finish on its own.

**"Why not just set the motor in `teleopPeriodic` like Week 1?"** You can for one thing — but subsystems + commands scale: they prevent two bits of code fighting over the same motor, compose cleanly, and are reusable in autonomous.

---

## Differentiation summary

| | New to programming | Knows Java already |
|---|---|---|
| **Focus** | The vocabulary: subsystem, command, default, binding. Fill in the factories, bind A. | Compositions (`andThen`, `sequence`), extra Triggers, `whileTrue` vs `toggleOnTrue`. |
| **Success** | Hold A ramps the wheel; release coasts it. | A composed command + a condition Trigger working. |

---

## Contingencies
- **Gradle/test trouble:** the `FlywheelModel` tests are the graded proof; if Gradle misbehaves, the sim demo (hold A) still shows the framework working.
- **Sim confusion:** the starter already prints `Flywheel RPM` to the VS Code terminal from `periodic()` — just hold A and watch it (it's quiet at rest). A live dashboard graph is Week-8 telemetry, not needed here.
- **Behind from Week 3:** pair tighter and give the fill-in-the-blank `Flywheel` (factories stubbed `// TODO`), one method at a time.

---
*Part of the FRC Java 12-Week Program (frc-java-12-week-program.md). Closes Phase A (Foundations).*
