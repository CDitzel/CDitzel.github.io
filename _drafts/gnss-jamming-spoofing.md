---
title: ""
description: "Why civil GNSS is easy to jam and spoof, and what helps"
author: [Carsten Ditzel]
categories: [Security, GNSS]
---

Satellite navigation is everywhere: in cars, aircraft, ships, phones, and in
the timing of power grids and mobile networks. Yet the civil GPS signal was
never designed to resist an attacker. This post explains why jamming and
spoofing are so easy, using the GPS L1 C/A signal as the example, and which
countermeasures actually help.

## The signal is buried in noise

A GPS satellite orbits at about 20,200 km. By the time its L1 C/A signal at
1575.42 MHz reaches the ground, the specified minimum received power is about
−128.5 dBm. The thermal noise in the roughly 2 MHz wide signal band is about
−111 dBm, so the signal arrives some 17 dB *below* the noise floor.

The receiver still finds it because each satellite spreads its 50 bit/s
navigation data with a known 1023-chip code. Correlating with that code
concentrates the signal again and gains about 30 dB. This processing gain is
the whole margin a receiver has, and it is small.

## Jamming: raising the noise floor

A jammer does not need to understand the signal; it only needs to add enough
noise in the band to exceed that margin. The geometry is entirely in its
favour: a transmitter on the ground is thousands of times closer than the
satellites. Even a 10 mW device loses only about 96 dB of free-space path loss
over 1 km at 1.5 GHz and arrives some 40 dB above the GPS signal, well beyond
what the correlation gain can absorb. With line of sight, such a device can
disrupt receivers several kilometres away.

Since 2022, large-scale jamming has regularly affected civil aviation in the
Baltic region, the Black Sea and the Eastern Mediterranean.

## Spoofing: forging the signal

Spoofing is more dangerous because the receiver does not lose its fix: it
computes a wrong one and trusts it. This is possible because the civil signal
has no protection against forgery:

- The spreading codes and the message format are public; the interface
  specification is freely available.
- The navigation message (time, orbits, satellite health) is not
  authenticated.

A spoofer therefore generates signals that look exactly like the real ones.
Typically it starts aligned with the true signals, slightly stronger, so the
receiver's tracking loops lock onto the fakes, and then slowly drags the
computed position or time away. A simpler variant, *meaconing*, records the
real signals and replays them with a delay.

## What helps

No single measure solves the problem, so robust systems combine several:

1. **Detection in the receiver.** Jamming and spoofing leave traces: a jump in
   the automatic gain control, unusually high or uniform signal strength
   across all satellites, sudden clock or position jumps, and Doppler shifts
   that do not match the receiver's own motion.
2. **More signals.** Receivers that use several constellations (GPS, Galileo,
   GLONASS, BeiDou) and several frequency bands are harder to jam completely
   and to spoof consistently.
3. **Authentication.** Galileo's Open Service Navigation Message
   Authentication (OSNMA), in service since 2025, lets receivers verify that
   the navigation data really comes from the satellites. It uses a key chain
   with delayed key disclosure (TESLA), anchored by a digital signature. It
   does not protect against replayed signals on its own, though, and the
   receiver needs a roughly synchronised clock.
4. **Other sensors.** An inertial measurement unit, wheel odometry, or
   radar and camera odometry give an independent estimate of motion. Fusing
   them with GNSS reveals inconsistencies and bridges outages. This is one
   reason why automated vehicles should never rely on GNSS alone.
5. **Antennas.** Antenna arrays that steer nulls towards interferers
   (controlled reception pattern antennas), and careful antenna placement,
   reduce how much of a ground-based signal reaches the receiver.

The underlying lesson is the same as elsewhere in security: a system that
trusts an unauthenticated input, here a signal from space, needs a second,
independent source of truth.
