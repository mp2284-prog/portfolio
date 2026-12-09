---
layout: project
title: Cornell Concrete Canoe
description: In-house hot-wire fabrication of the 2026 canoe mold with a sectioned center for demolding, and hull CFD for the 2026–27 canoe (Mold Sub-Team, 2025 to present)
technologies:
  - Fusion 360
  - ANSYS Fluent
  - Hot-wire cutting
featured: false
image: /assets/images/canoe-race.jpg
imagealt: The concrete canoe ARGO being paddled in a race at the 2026 ASCE Upstate New York Student Symposium
---

Figure 1. ARGO racing at the 2026 ASCE Upstate New York Student Symposium.
{: .caption}

| Item | Detail |
|---|---|
| Objective | Fabricate the mold for a 21 ft tumblehome hull in-house, in a form that can be removed after casting without being destroyed. |
| Contribution | Hot-wire cutting of mold sections, casting, and demolding for ARGO (2025–26). Hull CFD in ANSYS Fluent and reusable mold development for the 2026–27 canoe. |
| Result | About three weeks and several thousand dollars saved compared with outsourced CNC machining. The canoe was demolded with the mold intact, and most of the foam can be reused. |
{: .summary}

## Results

Building the mold in-house took about three fewer weeks and several thousand dollars less than outsourced CNC machining. Dimensional accuracy was slightly lower than a machined mold, and the difference was corrected by hand-sanding. Because the center sections were split for removal, the canoe was demolded without destroying the mold, and most of the foam can be reused.

ARGO's calculated midship freeboard under a four-paddler load was about 7.3 in, above the 6 in requirement, and the FEA result agreed closely. The team competed at the 2026 ASCE Upstate New York Student Symposium at RIT, April 9–11, 2026.

![ARGO on display at the 2026 competition]({{ '/assets/images/canoe-display.jpg' | relative_url }}){: style="max-height: 380px; width: auto"}

Figure 2. ARGO on display at the 2026 competition.
{: .caption}

## The challenge

ARGO uses a tumblehome hull, in which the sides curve inward above the waterline. The shape improves paddler reach and stability, but it makes the hull wider at its base than at the gunwales, so a one-piece mold cannot be pulled out after casting. In previous seasons, concrete shrinkage during curing meant the mold had to be destroyed to remove it. ARGO was also the largest hull the team had built, and the goal was to avoid the cost of outsourced CNC machining entirely.

| ARGO hull specification | Value |
|---|---|
| Hull form | Tumblehome |
| Length | 21 ft (252 in) |
| Maximum beam | 32 in |
| Wall thickness | 5/8 in, cast in two layers |
| Reinforcement | SpiderLath fiberglass mesh |

## Mold fabrication

1. Hull cross-sections were exported from Fusion 360 at 12 in intervals, keeping the offset from the gunwale line to the stern axis so the hull could be cast directly on the mold. A 5/8 in edge was added to each section to serve as a wall-thickness guide.
2. Each section was laser cut from 1/4 in plywood, which holds up to the heat of the cutting wire.
3. Insulation-foam boards were glued into 12 in blocks. Templates were fixed to both faces of each block and traced with the hot-wire cutter, producing a lofted section between adjacent stations.
4. The 32 in end caps were rough-cut from Styrofoam with the hot wire and hand-sanded to final shape. They remain inside the canoe after casting.
5. Sections were fixed to the casting table with two diagonal dowels in 3D-printed holders. Gaps were filled with spray foam and sanded smooth, and the mold was wrapped in a stretch-fabric release layer.

<div class="fig-pair">
  <img src="{{ '/assets/images/canoe-templates.jpg' | relative_url }}" alt="Laser-cut plywood cross-section templates">
  <img src="{{ '/assets/images/canoe-cutting.jpg' | relative_url }}" alt="Templates being assembled onto foam blocks">
</div>
<div class="fig-pair">
  <img src="{{ '/assets/images/canoe-endcap.jpg' | relative_url }}" alt="Hot-wire cutting a Styrofoam end cap">
  <img src="{{ '/assets/images/canoe-sections.jpg' | relative_url }}" alt="Foam cross sections assembled on the casting table">
</div>

Figure 3. Mold fabrication, left to right and top to bottom: laser-cut cross-section templates for the foam, assembling the templates onto foam blocks, hot-wire cutting an end cap, and foam cross sections assembled on the casting table.
{: .caption}

![The assembled foam mold on the casting table inside the hydration tent]({{ '/assets/images/canoe-mold.jpg' | relative_url }}){: style="max-height: 440px; width: auto"}

Figure 4. The assembled foam mold on the casting table inside the hydration tent, before casting: fifteen 12 in foam sections, two 4 in connectors, and Styrofoam end caps.
{: .caption}

## Demolding design

The four center sections, called the "Core Four," have the largest overhang. Each was given an additional T-shaped cut that splits it into three pieces. During demolding the center piece comes out first, which lets the two side pieces move inward and slide free. The remaining sections are then moved toward the center and removed one at a time, so the canoe comes off without destroying the mold.

![Schematic of a Core Four mold section with a T-shaped cut, and the removal sequence]({{ '/assets/images/canoe-tcut.png' | relative_url }})

Figure 5. Core Four section with the T-shaped cut (a), and the removal sequence (b). The sides tuck in toward the gunwales, following the tumblehome hull. Schematic, not to scale.
{: .caption}

## Casting and curing

- ARGO was cast on January 24, 2026, on schedule, with concrete placed by hand at about two batches every ten minutes.
- A 3/8 in first layer was placed starting four feet from the bow and working in both directions, with 3/8 in rubber straps at 12 in intervals as thickness references.
- SpiderLath fiberglass mesh was laid in 24 in sections with 2 in overlaps.
- A 1/4 in second layer was checked with marked gauges in each 4 in square, then floated to reduce sanding.
- The hull was wrapped in plastic inside the hydration tent and held above 85% relative humidity for three weeks.

<div class="fig-pair">
  <img src="{{ '/assets/images/canoe-fabric.jpg' | relative_url }}" alt="Applying the fabric release layer to the foam mold">
  <img src="{{ '/assets/images/canoe-cast.jpg' | relative_url }}" alt="The cast hull wrapped in plastic for curing">
</div>

Figure 6. Applying the fabric release layer (left) and the cast hull wrapped for curing (right).
{: .caption}

## 2026–27 canoe

- CFD in ANSYS Fluent is being used to compare revisions of the roughly 20 ft hull before the geometry is finalized.
- A reusable foam mold process is in development, meant to survive practice casts and the final cast with tighter tolerances and less repair between pours.
- Mix sub-team test results, revised competition rules including a thinner wall, and machining limits are being built into the hull and mold revisions.
- A larger hot-wire cutter and 3D-printed depth gauges for casting are being built.

![Hull model in Fusion 360]({{ '/assets/images/canoe-cad.jpg' | relative_url }})

Figure 7. Hull model in Fusion 360.
{: .caption}
