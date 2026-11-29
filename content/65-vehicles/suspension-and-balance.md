---
title: Suspension and balance
part: Vehicles
order: 676
summary: Where a truck's center of mass really is, how to give it independent suspension, and which way the suspension limits move the wheel. Each one was learned from a truck that sat wrong.
---

# Suspension and balance

A new truck that sags at one end, wheelies, or sits with its tires inside the fenders usually has
one of three things wrong. Each is a single setting, and each has a direction that is easy to get
backwards.

## The center of mass starts from the collision shapes

`CenterOfMassOffset` on a body is **not** measured from the model's origin. The game first works
out the mass properties of the body's collision shapes (the `_cdt` boxes), then adds the offset to
the center it found. This was read in the game's executable and confirmed on a truck.

So an offset written as if the origin were the reference moves the weight twice. On one truck the
origin sat at the front axle, and an offset meant to pull the weight back from there was added to
collision shapes that were already centered. The result put 92% of the weight on the rear axle.
The truck sagged and wheelied. Corrected, the rear axle carried 47%.

**Before installing a truck:**

1. Take the center of its collision boxes, weighted by volume.
2. Add `CenterOfMassOffset`.
3. Add the default add-ons, which have mass of their own.
4. Check the share on the rear axle and the height of the result.

## Independent suspension

A solid axle is one bone that carries both wheels. For independent suspension, give each wheel its
own axle bone and mark it:

```xml
<Axle Frame="BoneAxleL1" IsIndependent="true" />
<Axle Frame="BoneAxleR1" IsIndependent="true" />
<Axle Frame="BoneAxle2" />
```

That is how the game's own trucks do it:

| Stock truck | Layout |
|---|---|
| `don_71` | independent front (`BoneAxleL1`, `BoneAxleR1`), solid rear (`BoneAxle2`) |
| `tatra_805` | all four wheels independent |
| `tatra_force_t815_7` | all eight wheels independent (`BoneAxle1L` to `BoneAxle4R`) |

The rest of the base-game trucks have solid axles. Control arms and shocks hinge on the chassis
and follow their own wheel's bone.

## Which way the suspension limits move

`SuspensionMin` and `SuspensionMax` set how far the wheel can travel. The direction is the
opposite of what the numbers suggest: **a lower (more negative) `SuspensionMax` moves the wheel
up, toward the body.**

On one pickup, `SuspensionMax` went from `0.085` to `-0.18` together with `SuspensionMin` from
`-0.42` to `-0.62`. The body sank onto the tires, and the tire tops ended up inside the fenders.
Saber's description ("the position the wheel takes ... when it hangs in the air") doesn't settle
which way the axis runs. Only the garage does.

A set that drove well with good droop on a long-travel independent pickup:

| `SuspensionMin` | `SuspensionMax` | `Strength` | `Damping` | `Height` |
|---|---|---|---|---|
| -0.42 | 0.085 | 0.0115 | 0.45 | 0.5 |

**Change one value per test**, and look at the truck in the garage before driving it. With two
values changed you can't tell which one did it.

Big tires also hit a separate limit, the radius a truck allows without a suspension upgrade. See
[Add-on slots](addon-slots.html).
