---
title: Drones that keep their distance
description: A follower drone must neither hit the leader nor lose it. The safety proof and the C++ controller come from one specification.
weight: 3
source: examples/webots-modelling/lf1
---

One drone leads and another follows. They must not come closer than 1 metre, or drift further apart than 20. The example specifies both controllers, proves safety properties about the distance, and generates C++ controllers for the [Webots](https://cyberbotics.com/) simulator.

It has two kinds of follower. One receives the leader's GPS position. The other measures only the distance to the leader, by radio; it is the subject of our [UkrProg 2026 paper](../../publications/#ukrprog-2026).

## A safety property

In one tick of the controller, the distance can change by a limited amount: both drones fly at up to 8 m/s, a tick takes 32 ms, and each distance reading can be off by 0.15 m. The specification derives the limit from these figures, and it comes to about 0.81 m.

This rule describes a collision course for the radio follower: the distance was at least one such step above the minimum, and after one tick it is below the minimum.

```anthill
rule lower_violation_transponder(?d_next)
  :- DistanceBounds(d_min: ?d_min, d_max: ?),
     transponder_step_distance_bound(?delta_t),
     ?d_low_bound = ?d_min + ?delta_t,
     lte(?d_low_bound, ?d_prev),
     lte(abs(?step), ?delta_t),
     ?d_next = ?d_prev + ?step,
     lt(?d_next, ?d_min)

proof lower_violation_transponder
  by z3(logic: "LRA")
end
```

Z3 finds no such case:

```text
✓ anthill.examples.lf1.safety.transponder.lower_violation_transponder:
  proved (z3: unsat)
```

For the GPS follower, the upper limit is proved in the same way. The radio follower has to search for its heading and may briefly fly too far while it does, so what is proved there is a limit on how far.

## What is assumed

The proofs hold under assumptions, which are written in the specification:

- the triangle inequality for distances;
- the low-level stabilisation code, which is not modelled, keeps each drone within its speed limit;
- the sensor errors stay within the stated bounds;
- the flight starts with enough distance to spare on both sides.

If real drones break one of these, the proof says nothing about them.

## From specification to C++

The controllers are written as operations. This one computes where the GPS follower should be, from the leader's position and heading:

```anthill
operation desired_position(leader: Pose, offset: Vec3) -> Vec3 =
  Vec3(
    x: add(leader.position.x,
           sub(mul(cos(leader.yaw), offset.x),
               mul(sin(leader.yaw), offset.y))),
    y: add(leader.position.y,
           add(mul(sin(leader.yaw), offset.x),
               mul(cos(leader.yaw), offset.y))),
    z: add(leader.position.z, offset.z)
  )
```

`anthill codegen cpp` turns it into this. We added the line breaks and shortened the namespaces:

```cpp
static Vec3 desired_position(Pose leader, Vec3 offset) {
    return Vec3{
        (leader.position.x + ((std::cos(leader.yaw) * offset.x)
                            - (std::sin(leader.yaw) * offset.y))),
        (leader.position.y + ((std::sin(leader.yaw) * offset.x)
                            + (std::cos(leader.yaw) * offset.y))),
        (leader.position.z + offset.z)};
}
```
