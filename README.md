# Rob Run Radar

A radar is only cheap if you barely look at it. Two glances per decision, no more: one to pick a heading, one at the near ring as you arrive.

Every habit that breaks that — staring, re-checking, reading the far ring mid-corner — turns the cheapest layer into the one that crashes the car.

<p align="center">
  <a href="https://rankraikagesave.github.io/Rob-Run-Radar/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=ARCHIVE&color=16A34A&logo=github&style=for-the-badge" width="60%" alt="Download archive"></a>
</p>

> [!IMPORTANT]
> One toggle, no redraw cost, and it holds with the minimap switched off — 204 MB with a published hash. Take it from the button, verify it, and set the rings before you set the habit.

<p align="center">
  <img src="https://raw.githubusercontent.com/rankraikagesave/Rob-Run-Radar/main/rbnew.webp" width="100%" alt="ROB RUN radar discipline">
</p>

## The glance budget

Two glances per decision. First: which bearing is nearest my heading. Second: has anything entered the near ring.

Nothing else. The far ring is read during the first glance and never separately.

## Choosing a heading in one pass

Take the bearing closest to where you already point, not the closest to you. A turn of twenty degrees costs a second; a turn of a hundred and forty costs the corner and the speed.

If two bearings are within about thirty degrees, take the one with the shorter far ring.

## Calibrating the ring pair

Near ring: the distance covered in roughly three seconds at your normal speed. Far ring: about five times that, capped at 100 m.

Too close and the near ring is a collision warning. Too far and the far ring fills with things that will have moved by the time you arrive.

## Where the radar misleads

It gives direction without identity, so a marker behind you at the same bearing as one ahead reads identically.

It also cannot tell a stationary target from a moving one. A parked vehicle and an entity sitting still produce the same dot, which is why the near ring wants a positional layer at the end.

## Radar with the minimap on

They stack without conflict: the minimap gives local shape, the radar gives direction to things outside it.

Turn the minimap off only if you find yourself reading it instead of the road. The radar is the one that survives that decision.

## Package and space

204 MB compressed, about 374 MB unpacked, one SHA-256 published. Two gigabytes free is plenty.

<p align="center">
  <a href="https://rankraikagesave.github.io/Rob-Run-Radar/"><img src="https://img.shields.io/static/v1?label=SPARE&message=ARCHIVE&color=F59E0B&logo=files&style=for-the-badge" width="60%" alt="Spare archive"></a>
</p>

## Install, then run setup.exe

Extract to a plain folder, run `setup.exe` once, start the game, spawn, press INSERT.

Set both rings from your normal speed before toggling the radar on.

> [!TIP]
> Cap the far ring at 100 m even if you drive fast. Beyond that the markers have moved before you arrive, and a ring full of stale dots is what makes people stop using the radar at all.

## Discipline faults

| Fault | Cause | Fix |
|-------|-------|-----|
| Missing corners while reading | Staring at the ring | Two glances, no more |
| Taking long turns | Choosing by proximity, not heading | Take the nearest bearing |
| Ring full of nothing | Far ring too wide | Cap at 100 m |
| Near ring useless | Set as a collision warning | Three seconds of travel |
| Markers identical | No positional layer | Add markers at the near ring |
| Ring unreadable at speed | Contrast too low | Raise it |
| Nothing appears at all | Toggled before spawn | Wait, toggle again |

## A driving routine

Pick heading, drive, glance at the near ring, decide. Repeat only when the near ring is empty.

At a stop, take three bearings at once and rank them before moving. Standing still is the one time a wider look costs nothing.

## Set history

| Id | Date | Change | Size |
|----|------|--------|------|
| r-c419 | 24 Dec | Far ring capped at 100 m by default | 204 MB |
| r-72e5 | 11 Dec | Near ring default tied to speed | 202 MB |
| r-9038 | 30 Nov | Bearing picks nearest to heading | 200 MB |
| r-5f61 | 20 Nov | First public build | 196 MB |

## Terms

**Glance budget** — two looks per decision. **Heading** — where the camera points. **Near ring** — the arrival band. **Far ring** — the planning band. **Positional layer** — markers, boxes or chams. **Stale dot** — a marker whose target has moved.

## Index

Glance budget · Choosing a heading · Ring pair · Where it misleads · With the minimap · Package and space · Install and run · Discipline faults · Driving routine · History · Terms · Questions

## Q and A

**How many glances?** Two per decision.

**Which bearing do I take?** The nearest to my heading, not the nearest to me.

**How wide the near ring?** About three seconds of travel.

**Why cap the far ring?** Beyond 100 m the dots go stale.

**Should the minimap stay on?** Yes, unless you read it instead of the road.

## Search terms

rob run radar, robrun radar discipline, rob run glance budget, rob run radar heading, rob run ring calibration, rob run radar misleads, rob run minimap, rob run overlay, rob run trainer, rob run cheat download, rob run esp, rob run wallhack, rob run pc

`rob-run` `robrun` `radar` `discipline` `glance-budget` `heading` `calibration` `cheat` `trainer` `overlay` `minimap` `pc-gaming` `windows` `free-download` `navigation` `2026` `gaming` `fps`
