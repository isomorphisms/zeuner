# Setting the cutoff by drawing the valve

[Reading guide](README.md) · [Plate I](plates/plate-1.jpg) · [Problem 1, printed pages 28–30](https://www.e-rara.ch/zut/download/pdf/16525703#page=45) · [Second scan, pages 28–29](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=42)

On page 23 Zeuner gives the dimensions and asks how much of the port is open. On page 28 he reverses the question. If the piston must reach **80%** of its stroke before admission ends, what overlap should the valve have? And what overlap will start exhaust with **4%** of the stroke still to go?

Use the eccentricity of 60 mm and the advance of 30° from the problem. At dead centre the eccentric has already moved the valve 60 sin 30° = 30 mm from its middle position. **Lap** is how far the valve edge overlaps the port at mid-position. **Lead** is how far the port is already open at dead centre.

## Read figure 3 on Plate I

1. Find O and draw OP₀ at 30° from the upward vertical. Its length represents 60 mm. Draw the circle on OP₀ as diameter. This is the valve circle.
2. Look along the horizontal diameter of the larger crank circle, starting from R at the right. The piston travels towards the left. Mark 80% of that diameter to the left of R. Raise a perpendicular until it meets the upper crank semicircle at R₄.
3. Join R₄ to O. Where the line meets the valve circle, mark V₄. At cutoff the valve has just covered the admission port. Its displacement OV₄ is therefore the required outside lap.
4. Repeat at 96% of the stroke to locate R₃. This time the displacement is negative. Extend the line through O to W₃ on the other side. The length OW₃ gives the inside lap.

The crank circle and the valve circle have separate scales. Zeuner draws a 100 mm diameter for the piston stroke so that 80% and 96% are convenient to lay off. The physical stroke need not be 100 mm.

## Check against the printed measurements

The middle column gives [Zeuner’s ruler readings on page 29](https://www.e-rara.ch/zut/download/pdf/16525703#page=46), converted to mm. The right column is a fresh calculation using [his long-rod approximation on page 30](https://www.e-rara.ch/zut/download/pdf/16525703#page=47).

| Dimension | Drawing (mm) | Calculation (mm) |
| --- | ---: | ---: |
| Outside lap | 24 | 23.57 |
| Inside lap | 7 | 7.24 |
| Outside lead | 6 | 6.43 |
| Inside lead | 23 | 22.76 |
| Greatest admission opening if the port is wide enough | 36 | 36.43 |

For a long connecting rod, project the crank onto the line of the stroke. At crank angle θ the fraction travelled is (1 − cos θ)/2. Solving for θ gives 126.87° at cutoff and 156.93° at release. These percentages measure piston travel. The crank turns through unequal angles for equal increments of travel.

The signed displacement is 60 sin(θ + 30°) mm. Substitution gives +23.57 mm at cutoff and −7.24 mm at release. Take the magnitudes to get the laps. Subtract each lap from 30 mm to get its lead. Subtract the outside lap from 60 mm to get the greatest possible admission opening.

All five results round to Zeuner’s measurements at whole millimetres. This checks how to read the drawing. [Marks’s experiment](sources.md#the-model-that-drew-its-own-diagram) addresses the separate question of how well a mechanism follows it.
