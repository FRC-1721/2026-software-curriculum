# Week 4 — Student Lab
### The command-based framework

**By the end of this hour you will have:** a `Flywheel` subsystem you control with a button in the simulator — it spins up while you hold **A** and coasts back down when you let go — plus a passing test for its speed model. This is how real FRC robots are built.

**Work with your partner.** Stuck for more than a minute? Raise a hand.

> **Four words this week**
> **Subsystem** = code that owns one mechanism (a flywheel, an arm).
> **Command** = an action that uses a subsystem.
> **Scheduler** = runs your commands every loop.
> **Default command** = what a subsystem does when nothing else is asking.

---

## How it all fits together

```
Every 20 ms:  CommandScheduler.getInstance().run()
   → checks your buttons/triggers
   → runs the right command   (hold A → spinUp;  let go → idle)
   → calls Flywheel.periodic() (advances the wheel's speed)
```

You never poke the motor yourself. You **bind a button to a command**, and the
scheduler does the rest.

---

## Step 0 — Get the starter (3 min)

Create a **`Template → java → Command Robot`** project (this is different from
Weeks 1–3 — it gives you a `RobotContainer` and the command library), or open the
`java-command-based-week4` pack. Find:
- `subsystems/Flywheel.java` — the subsystem you complete.
- `subsystems/FlywheelModel.java` — a pure-Java speed model (already done + tested).
- `RobotContainer.java` — where you bind buttons.

> **⚠️ The pack is source only.** It has no Gradle wrapper, so you can't just open it and run it — `gradlew` will say *"not recognized."* Generate a fresh **Command Robot** project and copy these `src/` files into it. See the pack README, or the troubleshooting table below.

---

## Step 1 — Meet the subsystem (4 min)

Open `Flywheel.java`. A subsystem `extends SubsystemBase`. It hands out
**commands** instead of letting you touch the motor:

```java
public Command spinUp(double targetRpm) {
  return run(() -> model.setTarget(targetRpm)).withName("SpinUp");
}
```

`run(() -> ...)` builds a command that **requires this subsystem** and calls your
lambda every loop. (There's that lambda from Week 3 again.)

> **`periodic()`** runs ~50×/second via the scheduler. Ours advances the
> simulation (`model.update(0.02)`) and prints the current RPM so you can watch it.

---

## Step 2 — Write the two command factories (8 min)

Complete these in `Flywheel`:
- **`spinUp(double targetRpm)`** → returns `run(() -> model.setTarget(targetRpm))`.
- **`idle()`** → returns `run(() -> model.setTarget(0.0))` — the default: coast to a stop.

> **Hint:** both are one line, built with `run(...)`. Add `.withName("...")` so
> they're easy to spot in the scheduler.

---

## Step 3 — Bind the controls (6 min)

Open `RobotContainer.java`, in `configureBindings()`:

```java
// What the flywheel does when nothing else is asking:
flywheel.setDefaultCommand(flywheel.idle());

// Hold A to spin up; release and the default (idle) takes back over:
driver.a().whileTrue(flywheel.spinUp(3000.0));
```

> **`whileTrue`** runs the command while the button is held and cancels it on
> release — so the default command resumes automatically.

---

## Step 4 — Test the model (4 min)

```bash
./gradlew test        # Windows: gradlew test
```

**✅ Checkpoint 1:** the `FlywheelModel` tests pass — the speed model ramps to
target, doesn't overshoot, and coasts back to zero.

---

## Step 5 — Run it (7 min)

1. `WPILib: Simulate Robot Code` → **Sim GUI** → set **Teleoperated**.
2. Map a controller in the **Joysticks** panel (no controller? drag **Keyboard 0** into slot 0 and turn on **Map gamepad**, or click the button boxes with the mouse — A = button 1).
3. **Hold A.** In the **VS Code terminal** the starter prints `Flywheel RPM: …` a few times a second — watch it **climb toward 3000**. (That print lives in `Flywheel.periodic()`; it stays quiet when the wheel is stopped.)
4. **Release A.** Watch the printed RPM **coast back to 0** — that's the default command taking over.

**✅ Checkpoint 2:** holding A ramps the printed RPM up; releasing coasts it down.

> **Want a live graph instead of text?** That's *telemetry* — publishing values a
> dashboard can plot. We do it properly in **Week 8** with Epilogue + AdvantageScope.
> For now the terminal print is all you need.

---

## 🏁 You're done when… (end of Phase A!)
- [ ] `./gradlew test` passes.
- [ ] Holding A spins the flywheel up in the sim; releasing coasts it down.
- [ ] You can point to the default command and say when it runs.

---

## ⭐ Stretch goals
1. **Compose commands.** Make A run `spinUp(3000).andThen(Commands.print("spun up"))`, or build a `Commands.sequence(...)`.
2. **Add a Trigger.** A `Trigger` fires on any condition, not just buttons — the starter prints when the wheel reaches speed via `new Trigger(flywheel::atSpeed)`. Add another (e.g. print when velocity passes 1500).
3. **`whileTrue` vs `toggleOnTrue`.** Bind a second button with `toggleOnTrue` and feel the difference.
4. **Be a helper.** Get a neighbor's flywheel spinning.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| **`gradlew is not recognized`** | This starter is **source only** — it has no Gradle wrapper. Generate a fresh WPILib **Command Robot** project and copy the `src/` files into it (see the pack README). In PowerShell, run `.\gradlew` with the leading `.\`. |
| No `RobotContainer` in my project | You used the Timed Robot template. Recreate with **Command Robot**. |
| Nothing happens when I release A | Set a default command: `flywheel.setDefaultCommand(flywheel.idle());` |
| Wheel never spins | Is `periodic()` calling `model.update(0.02)`? Is A bound with `whileTrue`? |
| No `Flywheel RPM` in the terminal | Make sure Robot State is **Teleoperated** and you're **holding A** — the print stays quiet when the wheel is stopped. Check you didn't delete the print block in `Flywheel.periodic()`. |
| `schedule()` is struck through / deprecated | Don't call `Command.schedule()` — bind to a trigger (`whileTrue`/`onTrue`) instead. |

---

## Homework
1. Add one more command — a second button binding, or a small `sequence`.
2. Read-ahead: Week 5 puts a **real motor** behind this subsystem (swerve!).

---
*Part of the FRC Java 12-Week Program (frc-java-12-week-program.md). Pairs with the `java-command-based-week4` starter pack. Closes Phase A.*
