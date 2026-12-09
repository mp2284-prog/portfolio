---
layout: project
title: Torque Wrench Design
description: Design and analysis of a 3/8 in drive, 600 in-lbf beam torque wrench (MAE 3270)
technologies:
  - Fusion
  - Ansys
featured: true
image: /assets/images/wrench-cad.png
imagealt: CAD model of a beam torque wrench with a 3/8 inch square drive
---

## Project summary

The task was to design a non-ratcheting torque wrench with a 3/8 in drive and a rated torque of 600 in-lbf. The handle is a cantilever beam. The deflection of the handle at the load point shows the torque.

Requirements at the rated torque:

| Requirement | Limit |
|---|---|
| Load point deflection | at least 1.0 in |
| Safety factor for strength, $$X_o$$ | at least 2 |
| Safety factor for crack growth, $$X_K$$ (crack depth 0.04 in) | at least 2 |
| Safety factor for fatigue, $$X_S$$ | at least 1.5 |

## 1. Baseline design

### Inputs

| Quantity | Value |
|---|---|
| Material | M42 steel |
| Torque, $$M$$ | 600 in-lbf |
| Length from drive center to load point, $$L$$ | 16 in |
| Handle width in the bending direction, $$h$$ | 0.45 in |
| Handle thickness, $$b$$ | 0.50 in |
| Young's modulus, $$E$$ | $$32 \times 10^6$$ psi |
| Tensile strength, $$\sigma_u$$ | 370 ksi |
| Fracture toughness, $$K_{IC}$$ | 15 ksi$$\sqrt{\text{in}}$$ |
| Fatigue strength, $$\sigma_{fatigue}$$ | 150 ksi |

### Assumptions

- The handle is a cantilever beam with a constant rectangular cross section.
- The drive end is fully fixed.
- The load is a point force at the load point.
- The material is linear elastic and the deflection is small.
- Shear deformation is ignored.
- The crack is an edge crack with a geometry factor of 1.12.

### Hand calculations

$$I = \frac{b h^3}{12} = \frac{(0.50)(0.45)^3}{12} = 3.797 \times 10^{-3} \text{ in}^4$$

$$P = \frac{M}{L} = \frac{600}{16} = 37.5 \text{ lbf}$$

$$\sigma_{max} = \frac{M (h/2)}{I} = \frac{(600)(0.225)}{3.797 \times 10^{-3}} = 35.56 \text{ ksi}$$

$$\delta = \frac{P L^3}{3 E I} = \frac{(37.5)(16)^3}{3 (32 \times 10^6)(3.797 \times 10^{-3})} = 0.421 \text{ in}$$

$$X_o = \frac{\sigma_u}{\sigma_{max}} = \frac{370}{35.56} = 10.4$$

$$K_I = 1.12 \, \sigma_{max} \sqrt{\pi a} = 1.12 (35.56) \sqrt{\pi (0.04)} = 14.12 \text{ ksi}\sqrt{\text{in}}$$

$$X_K = \frac{K_{IC}}{K_I} = \frac{15}{14.12} = 1.06$$

$$X_S = \frac{\sigma_{fatigue}}{\sigma_{max}} = \frac{150}{35.56} = 4.22$$

The baseline design does not meet two requirements. The deflection is 0.421 in (1.0 in is necessary) and $$X_K$$ is 1.06 (2 is necessary).

### FEM analysis

Setup in Ansys Mechanical (Static Structural):

- Global mesh size 0.25 in, 0.06 in on the drive, Multizone method.
- Fixed support on the upper 0.4 in of the drive.
- Force of 37.5 lbf at the load point.

![Baseline normal stress contour from Ansys]({{ '/assets/images/baseline-stress.png' | relative_url }})

![Baseline total deformation contour from Ansys]({{ '/assets/images/baseline-deflection.png' | relative_url }})

### Comparison of hand calculations and FEM

| Result | Hand | FEM | Difference |
|---|---|---|---|
| Maximum normal stress | 35.56 ksi | 67.17 ksi (463.1 MPa) | 88.9 % |
| Load point deflection | 0.421 in | 0.467 in (11.86 mm) | 10.9 % |

**Stress.** The maximum normal stress from the hand calculation is 35.56 ksi. The FEM result is 67.17 ksi, a difference of 88.9 %. The cause is the stress concentration at the base of the square drive, which the FEM stress contour shows. The hand calculation assumes a uniform rectangular cantilever beam with an ideal fixed support. It ignores the change in geometry at the drive. The FEM model includes the full three-dimensional geometry, thus it gives a larger maximum stress at a different location.

We also probed the FEM stress on the handle surface next to the drive, where the hand calculation gives its maximum. The probe gives approximately 38 ksi, which is near the hand value of 35.56 ksi. This confirms that the difference in the maximum comes from the local stress concentration and not from the beam model.

![Ansys stress probe on the handle next to the drive, 38,112 psi]({{ '/assets/images/baseline-probe.png' | relative_url }})

**Deflection.** The load point deflection from the hand calculation is 0.421 in. The FEM result is 0.467 in, a difference of 10.9 %. The overall bending stiffness of the handle controls the deflection, and local stress concentrations have almost no effect on it. Most of the wrench is the same as the ideal rectangular beam, thus the two results agree well. The remaining difference comes from the flexibility of the drive and head, the boundary condition, and shear deformation, which the hand calculation ignores.

## 2. Improved design

### Material selection

The deflection of the beam, written in terms of the maximum stress, is:

$$\delta = \frac{2}{3} \, \frac{\sigma_{max}}{E} \, \frac{L^2}{h}$$

A large deflection at a safe stress needs a material with a large ratio of allowable stress to modulus. The allowable stress is the smallest of three limits:

$$\sigma_{allow} = \min \left( \frac{\sigma_{fail}}{2}, \; \frac{K_{IC}}{2 (1.12) \sqrt{\pi a}}, \; \frac{\sigma_{fatigue}}{1.5} \right)$$

For M42 steel the fracture limit controls and gives $$\sigma_{allow} = 18.9$$ ksi. Its low fracture toughness makes its high strength useless.

We selected PH 13-8Mo stainless steel in the H1050 condition (solution annealed, precipitation hardened at 566 °C, air cooled). We found it with the Limit stage in Ansys Granta (Level 3), with limits on Young's modulus, yield strength, fracture toughness, fatigue strength, cost and recyclability. We also examined 17-4 PH stainless steel, AISI 5160 spring steel and Custom 450 H950 stainless steel.

| Property | Granta range | Value used |
|---|---|---|
| Young's modulus, $$E$$ | 28.3 to 29.7 Msi | 29.0 Msi |
| Poisson's ratio | 0.280 to 0.291 | 0.286 |
| Yield strength, $$\sigma_y$$ | 165 to 182 ksi | 165 ksi |
| Tensile strength | 175 to 193 ksi | 175 ksi |
| Fracture toughness, $$K_{IC}$$ | 91.7 to 112 ksi$$\sqrt{\text{in}}$$ | 91.7 ksi$$\sqrt{\text{in}}$$ |
| Fatigue strength, $$10^5$$ cycles, R = -1 | 104 to 126 ksi | 104 ksi |
| Density | 0.278 to 0.280 lb/in$$^3$$ | 0.279 lb/in$$^3$$ |

We used the middle of the range for the stiffness properties and the bottom of the range for the failure properties. This makes the safety factors conservative. The material is ductile, thus the strength criterion is yield.

The three stress limits are 82.5 ksi (yield), 115.5 ksi (fracture) and 69.3 ksi (fatigue). Fatigue controls, thus $$\sigma_{allow} = 69.3$$ ksi. The ratio $$\sigma_{allow}/E$$ is 4.1 times that of M42.

### Geometry selection

We increased the length from the drive center to the load point from 16 in to 18 in. At a given stress the deflection increases with $$L^2$$, and the necessary hand force decreases:

$$P = \frac{M}{L} = \frac{600}{18} = 33.3 \text{ lbf}$$

The deflection requirement gives the maximum handle width:

$$h_{max} = \frac{2 \, \sigma_{allow} L^2}{3 E \, \delta_{req}} = \frac{2 (69{,}333)(18)^2}{3 (29.0 \times 10^6)(1.0)} = 0.516 \text{ in}$$

We selected $$h = 0.30$$ in, which gives a margin on the deflection. The stress requirement then gives the minimum thickness:

$$b_{min} = \frac{6 M}{\sigma_{allow} h^2} = \frac{6 (600)}{(69{,}333)(0.30)^2} = 0.577 \text{ in}$$

We selected $$b = 0.70$$ in, which gives a margin for the stress concentration at the head.

### Hand calculations

$$I = \frac{(0.70)(0.30)^3}{12} = 1.575 \times 10^{-3} \text{ in}^4$$

$$\sigma_{max} = \frac{(600)(0.15)}{1.575 \times 10^{-3}} = 57.14 \text{ ksi}$$

$$\delta = \frac{(33.33)(18)^3}{3 (29.0 \times 10^6)(1.575 \times 10^{-3})} = 1.42 \text{ in}$$

$$X_o = \frac{165}{57.14} = 2.89$$

$$K_I = 1.12 (57.14) \sqrt{\pi (0.04)} = 22.69 \text{ ksi}\sqrt{\text{in}}$$

$$X_K = \frac{91.7}{22.69} = 4.04$$

$$X_S = \frac{104}{57.14} = 1.82$$

## 3. Final CAD and FEM model

### CAD model

![Top view of the CAD model, showing the square drive, head, fillets and handle]({{ '/assets/images/wrench-cad.png' | relative_url }})

![Sketch of the head and drive with dimensions in inches]({{ '/assets/images/wrench-drawing-head.png' | relative_url }})

![Side view of the head and drive with dimensions in inches]({{ '/assets/images/wrench-drawing-head-side.png' | relative_url }})

![Top view sketch of the full wrench with the 17.60 inch handle length]({{ '/assets/images/wrench-drawing-top.png' | relative_url }})

![Side view of the full wrench]({{ '/assets/images/wrench-drawing-side.png' | relative_url }})

| Dimension | Value |
|---|---|
| Overall length | 18.30 in |
| Drive center to load point (end of handle) | 18.00 in |
| Handle | 17.60 in long, 0.30 in wide, 0.70 in thick |
| Head | 0.70 in long, 0.50 in wide, 0.70 in thick |
| Drive | 0.375 in square, 0.50 in long |
| Fillets, head to handle | R 0.10 in, 2 places |

### Loads and boundary conditions

![Ansys view of the fixed drive faces and the 33.33 lbf force at the end of the handle]({{ '/assets/images/wrench-bc.png' | relative_url }})

- The four side faces of the square drive are fixed (zero displacement in x, y and z).
- A force of 33.33 lbf is applied at the end of the handle, 18 in from the drive center. This gives 600 in-lbf at the drive.
- Mesh: Multizone method, with a smaller element size on the drive.

![Mesh of the full wrench]({{ '/assets/images/wrench-mesh.png' | relative_url }})

![Mesh detail at the drive and head]({{ '/assets/images/wrench-mesh-detail.png' | relative_url }})

### FEM results

![Normal stress contour of the improved design, maximum 66,562 psi]({{ '/assets/images/wrench-stress.png' | relative_url }})

![Total deformation contour of the improved design, maximum 1.3643 in]({{ '/assets/images/wrench-deflection.png' | relative_url }})

| Result | Hand | FEM | Difference |
|---|---|---|---|
| Maximum normal stress | 57.14 ksi | 66.56 ksi | 16.5 % |
| Load point deflection | 1.42 in | 1.36 in | 3.8 % |

The maximum normal stress from FEM is at the fillet where the handle joins the head. The fillet keeps the stress concentration small: the FEM stress is 16.5 % more than the hand value, compared with 88.9 % for the baseline design. The FEM deflection is a little less than the hand value because the head is stiffer than the handle, and the hand calculation uses the handle cross section for the full 18 in.

Safety factors from the FEM maximum normal stress:

$$X_o = \frac{165}{66.56} = 2.48$$

$$X_K = \frac{91.7}{1.12 (66.56) \sqrt{\pi (0.04)}} = 3.47$$

$$X_S = \frac{104}{66.56} = 1.56$$

| Requirement | Limit | Baseline (hand) | Improved (hand) | Improved (FEM) |
|---|---|---|---|---|
| Deflection | at least 1.0 in | 0.421 in | 1.42 in | 1.36 in |
| $$X_o$$ | at least 2 | 10.4 | 2.89 | 2.48 |
| $$X_K$$ | at least 2 | 1.06 | 4.04 | 3.47 |
| $$X_S$$ | at least 1.5 | 4.22 | 1.82 | 1.56 |

The improved design meets all four requirements with the hand values and with the FEM values. The Ansys safety factor plot, which uses the von Mises stress and the yield strength, gives a minimum of 2.23.

The sensitivity of the wrench, from the FEM deflection, is:

$$\frac{\delta}{T} = \frac{1.3643}{600} = 0.00227 \text{ in/(in-lbf)}$$

![Ansys safety factor contour, minimum 2.2325]({{ '/assets/images/wrench-safety-factor.png' | relative_url }})

### Weight, cost and other properties

![Ansys properties: volume 6.5787e-5 cubic meters, mass 0.50805 kg]({{ '/assets/images/wrench-mass.png' | relative_url }})

| Property | Value |
|---|---|
| Weight (Ansys mass 0.508 kg) | 1.12 lb |
| Material cost (3.73 USD/lb) | 4.18 USD |
| Recyclability | Recyclable |
| Machinability | Machinable, but slow: machining speed 27 surface feet per minute, hardness 40 to 46 HRC. This increases machining time and tool cost. |
| Corrosion resistance | Excellent in fresh water and salt water |

The final design is 7.7 % heavier than the baseline design (1.04 lb) and its material cost is 33 % lower (baseline 6.26 USD).

![Granta durability ratings for PH 13-8Mo H1050]({{ '/assets/images/wrench-durability.png' | relative_url }})

## 4. Reflection

**What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

Other than recyclability and corrosion resistance, the environmental impact of material sourcing, manufacturing, and disposal, as well as minimizing material waste during production, are important factors to consider. Economically, manufacturing costs and scalability are central factors, as well as the pricing of competitors' torque wrenches. Ideally, the final design would be ergonomic and visually appealing, while remaining intuitive, durable and easy to use.

**What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

First and foremost, details from the manufacturer of the torque wrench would be needed. Their machining tolerances could warrant alterations to the wrench design, and their manufacturing methods and possible heat treatment could influence the material's properties. From a business perspective, material procurement, production speed and volume, labor costs, and quality control are all additional topics to be well-versed in prior to designing and manufacturing the final torque wrench.

**Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

Speaking to professionals with deep expertise in design and manufacturing would be my first step. In my opinion, experience trumps all web browser and AI queries, so I would reach out to senior engineers and industry experts. Additionally, engineering textbooks, technical publications and handbooks would be beneficial to consult.

**Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is essential for engineers because the field of engineering is constantly evolving. To be an effective problem-solver, engineers require knowledge extending into many different disciplines. By actively seeking unfamiliar challenges and learning from people with different technical and professional backgrounds, lifelong learning can be achieved.

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
