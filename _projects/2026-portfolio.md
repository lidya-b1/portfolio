---
layout: project
title: Pedestrian Truss Bridge Design
description: A lightweight 12 m aluminum truss footbridge for a gorge in Ithaca
technologies:
  - Statics
  - Python
  - LaTeX
  - Github Copilot
featured: true
image: /assets/images/truss-bridge/hero.png
imagealt: Drawing of two Pratt trusses joined by a deck over a gorge, with tension members in blue and compression members in orange
---

## Summary

For this project I designed a pedestrian bridge to go over a 12 m gorge in Ithaca. The goal was to make it as light as possible while still being safe. I ended up with a **Pratt truss that is 2 m tall, made from 6061-T6 aluminum tubes**. There are two trusses, one on each side, with the walkway in between.

| | Requirement | My design |
|---|---|---|
| Span | 12 m | 12.000 m |
| Height | 2 to 3 m | 2.000 m |
| Width | 2 m | 2.000 m |
| Smallest factor of safety | at least 2 | 2.218 |
| Deflection at the middle | 25 mm or less | 18.232 mm |
| Total mass | as low as possible | **48.154 kg** |

## What the bridge had to do

1. Hold 30 kN of people spread across the deck, plus its own weight.
2. Have a factor of safety of at least 2 against yielding and buckling.
3. Sag less than 25 mm in the middle.
4. Be a flat, pin jointed truss that is symmetric, with a pin on one end and a roller on the other.
5. Use as little material as possible.

## Assumptions

* The 30 kN splits evenly between the two trusses, so each truss holds 15 kN.
* The deck sits on the bottom of the trusses, so the load goes into the bottom joints. That works out to 2.5 kN at each inside joint and 1.25 kN at each end joint.
* Each member's weight is split in half between its two ends.
* All joints are pins, so members only push or pull.
* Every member uses a standard round tube size, and the smallest tube I allowed was 25.4 mm across with a 1.6 mm wall.
* The deck and railings are not counted in the mass.

## First sketches

I started by comparing three common truss shapes. All three have six 2 m panels so the load lands on a joint every 2 m.

![Sketches of a Pratt, a Howe and a Warren truss](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/candidates.png)

I guessed the Pratt would win. Members that get pushed can buckle, and long ones buckle really easily. In a Pratt the long diagonals get pulled instead of pushed, so they can be thin.

## Free body diagrams

This is the whole truss, which I used to find the support reactions.

![Free body diagram of the whole truss](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/fbd_global.png)

These are the joint and section cuts I used to solve for the member forces by hand.

![Free body diagrams of joint L0, joint L1, and a section cut](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/fbd_joints.png)

## Calculations

I wrote up all of my calculations in LaTeX so they are clean and easy to follow. This covers the reactions, method of joints, method of sections, stress, buckling, deflection and mass.

![Full calculation sheet written in LaTeX](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/calculations.png)

I did the hand calculations for the main members, then used Python to solve every joint at once and add in the weight of the members. The Python results matched my hand calculations.

## Member forces

![Member forces with tension in blue and compression in orange](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/forces.png)

The bottom of the truss is all in tension and the top is all in compression, kind of like a beam bending. The biggest forces are in the middle. The middle vertical (U3L3) carries almost nothing, but I kept it because it helps brace the top.

## Material and tube choice

I compared aluminum and steel.

| | 6061-T6 aluminum | A36 steel |
|---|---|---|
| Yield strength | 276 MPa | 250 MPa |
| Stiffness (E) | 68.9 GPa | 200 GPa |
| Density | 2,700 kg/m³ | 7,850 kg/m³ |

Aluminum is about as strong as steel but only about a third of the weight, and it does not rust. That made it the better choice for a light bridge that sits outside all year.

I used hollow round tubes for every member. A tube puts its material far from the center, which makes it much harder to buckle for the same weight. A round tube is also equally strong in every direction.

To keep the bridge simple to build, I used only five tube sizes.

| Group | Tube (mm) | Mass of one truss (kg) |
|---|---|---|
| Top chord | Ø63.5 × 1.6 | 6.721 |
| End posts | Ø76.2 × 1.6 | 5.727 |
| Bottom chord | Ø25.4 × 1.6 | 3.876 |
| Verticals | Ø31.8 × 1.6 | 4.099 |
| Diagonals | Ø25.4 × 1.6 | 3.654 |

Every member passes a factor of safety of 2. Buckling is what controlled the design. The top chord, end posts and verticals had to be bigger so they would not buckle, while the members in tension were fine with the smallest tube.

## Deflection

To find how much the middle sags, I used the unit load method. You put a pretend 1 unit load at the middle, find the force it causes in every member, and then add up each member's share of the sag. The full table is in the calculation sheet.

![Unit load at the middle joint and the force it causes in each member](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/unitload.png)

The middle sags **18.232 mm**, which is under the 25 mm limit. I checked this a second way in Python and got the same number.

## Mass

One truss is 24.077 kg, so both trusses together are **48.154 kg**. That is less than 2% of the load the bridge holds.

## Design iterations

I changed one thing at a time to see what helped.

| # | What I tried | Mass (kg) | What I learned |
|---|---|---|---|
| 1 | Warren, 3 m tall, steel | 192.982 | My first guess, and way too heavy |
| 2 | Same Warren in aluminum | 93.939 | Aluminum cut the mass in half |
| 3 | Pratt, Howe and Warren at 2, 2.5 and 3 m | see chart | Pratt was lightest every time |
| 4 | Pratt, 2 m, aluminum | 50.912 | The shortest height was lightest |
| 5 | Gave the end posts their own tube size | **48.154** | Final design |

Two things surprised me. First, the shorter truss was lighter. I thought taller would be better because the top and bottom forces get smaller, but the verticals and diagonals get longer, and longer members need much bigger tubes so they do not buckle. Second, the Pratt beat the Howe every time. They look the same, but in the Howe the long diagonals get pushed and need big tubes, while in the Pratt they get pulled and can stay thin.

## Final design

![Dimensioned drawing of the final truss with tube sizes, an end view and a tube cross section](https://lidya-b1.github.io/portfolio/assets/images/truss-bridge/drawing.png)

## Recommendations

* **Use bolted joints.** Welding aluminum makes it weaker near the weld, so bolted plates at the joints would keep the strength I used in my calculations.
* **Add bracing between the two trusses.** I only looked at each truss on its own. The top chords need cross bracing so they cannot buckle sideways.
* **Check the thin tube walls.** Some of the tubes have thin walls for their size, so a slightly thicker wall would add some extra safety against dents.
* **Add the deck weight.** The deck and railings will add weight. There is room left in the deflection, but the top chord is close to its buckling limit, so it should be checked again once the deck is picked.
* **Look at other loads.** People walking in step, wind, and snow could all matter for a light bridge like this.