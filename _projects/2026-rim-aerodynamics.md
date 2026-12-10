---
layout: project
title: Parametric Rim Aerodynamics
description: Parametric CAD and race-weighted CFD used to redesign a 95 mm triathlon rim (Princeton Carbon Works, summer 2026)
technologies:
  - SolidWorks
  - Fusion 360
  - NablaFlow AeroCloud
  - Python
featured: false
image: /assets/images/rim-cfd.jpg
imagealt: CFD rendering of a trispoke wheel with surface pressure coloring and streamlines
---

| Item | Detail |
|---|---|
| Objective | Decrease the effect of drag on a 95 mm triathlon rim across the crosswind angles riders see in a race. |
| Contribution | Built a parametric rim model to improve the efficiency and accuracy of repeated CFD yaw sweeps. Utilized Python to scale yaw influence over race conditions and analyze which parameters impacted drag at each depth. |
| Result | The final 95 mm profile cut race-weighted drag by about 36%. Ranked profiles and design guidelines for 75 and 95 mm rims went to the engineering team. |
{: .summary}

## Results

Over the summer the 95 mm rim went through several rounds of redesign, and each round lowered race-weighted drag. Narrowing the rim gave the first large gain. Setting the maximum width at 105% of tire width and moving it to 40% of rim depth gave the second. Tuning the shoulder and trailing-edge splines brought the total reduction to about 36%.

![Bar chart of race-weighted drag for four design iterations: baseline 1.00, narrowed 0.82, 105% width at 40% depth 0.73, final 0.64]({{ '/assets/images/rim-iterations.png' | relative_url }})

Figure 1. Race-weighted drag of each 95 mm design iteration from CFD, normalized to the baseline profile.
{: .caption}

Most of that gain comes in crosswind. Head-on, the final profile has about 19% less drag than the baseline. At 5° the difference is 36%, and by 10° the new profile turns its side force into net forward thrust, much like a sail. Riders spend most of a race between 2.5° and 7.5° of yaw, which is why designing for those angles paid off.

![Line chart of normalized drag against yaw angle from 0 to 10 degrees for the baseline and final profiles]({{ '/assets/images/rim-drag-vs-yaw.png' | relative_url }})

Figure 2. Drag across yaw for the baseline and final 95 mm profiles, normalized to the baseline at 0°.
{: .caption}

## Process

1. Early profiles were elliptical shapes based on NACA airfoil theory. To search the design space more systematically, the rim cross-section was rebuilt in SolidWorks and Fusion 360 as a spline controlled by four parameters: maximum width, the position of maximum width, shoulder length, and trailing-edge length. All profiles were modeled on a 28 mm tire.
2. Each profile was simulated in NablaFlow AeroCloud across a yaw sweep from 0° to 20°. More than 100 profiles were simulated at 65, 75, and 95 mm depths.
3. A Python script weighted the drag at each yaw angle by the share of race time triathletes spend there, so each design was scored on the drag it would see over a full race. The weighting was computed by both nearest-neighbor and interpolation to confirm the rankings did not depend on the method.
4. Results from the 75 and 95 mm data sets were compared to find which parameters drove drag at each depth, then summarized as design guidelines for the engineering team.

![Total pressure at the hub plane at 0 degrees yaw]({{ '/assets/images/rim-yaw-0.jpg' | relative_url }})

![Total pressure at the hub plane at 5 degrees yaw]({{ '/assets/images/rim-yaw-5.jpg' | relative_url }})

![Total pressure at the hub plane at 10 degrees yaw]({{ '/assets/images/rim-yaw-10.jpg' | relative_url }})

Figure 3. Total pressure at the hub plane of a 95 mm candidate at 0°, 5°, and 10° yaw (top to bottom). Lighter color marks pressure lost in the wake.
{: .caption}

## Key findings

- Head-on, drag kept falling as rims got wider, down to about 115% of tire width. Once weighted across race yaw angles, the best profiles were narrower, at 100–105%, because they held up better in crosswind. Even within the final set, the profile with the lowest drag at 0° was not the fastest over a race.
- Placing maximum width near 40% of rim depth performed best at both depths, and that placement carried into the final 95 mm profile.
- Which parameters mattered most changed with depth. Maximum width had the largest effect on the 75 mm rim. On the 95 mm rim, shoulder length and the position of maximum width mattered as much or more, because the longer section behind the widest point needs more room to recover pressure.
- The trailing edge had the same optimum at both depths, so it can be set early. Balanced side and bottom spline lengths outperformed profiles dominated by either one.

All results are from CFD on a rim-and-tire model and are shown relative to the baseline profile. Absolute values and final geometries are proprietary to Princeton Carbon Works.

The full write-up, with flow animations, is at [maxpurcea.github.io](https://maxpurcea.github.io/projects/rim-aerodynamics.html).
