# Why does a sine wave make a circle?

[Reading guide](README.md) · [Zeuner, figures 3–4](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=29) · [Zeuner’s footnote](https://www.e-rara.ch/zut/download/pdf/16525703#page=31) · [Steinmetz, figure 2](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=3)

Stop the engine at the beginning of a stroke. In [Zeuner’s example](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=37) the valve is 30 mm to one side of its centre. Turn the crank through 180°. The valve is now 30 mm to the other side. The crank direction has reversed and so has the sign of the displacement.

![Two touching circles mark opposite points at dead centre. On one circle, measuring minus 30 mm along a leftward ray takes us back to P on the right.](dead-centres.svg)

*New drawing using the 60 mm eccentric and 30° advance of [Problem 1](problem-1.md). The dashed arc on the right shows how to read a negative radius. The valve slides along a straight line.*

## The straightedge construction

Let θ be the crank angle and ξ the displacement from the valve’s mid-position. Zeuner uses ω for this angle. For a fixed setting in the harmonic approximation he has

**ξ = A cos θ + B sin θ.**

You can find the two constants by reading the displacement at θ = 0° and θ = 90°. Draw the point D = (A, B) and the circle on OD as diameter. Lay a straightedge through the origin O in the crank direction. Its second intersection P with the circle gives the reading.

Why a circle? The projection of OD onto the straightedge has signed length A cos θ + B sin θ. The perpendicular from D meets the straightedge at P. Thus OP and PD make a right angle, which puts P on the circle with diameter OD. At a zero of the displacement the line is tangent at O.

In coordinates x = ξ cos θ and y = ξ sin θ. Multiplying the displacement equation by ξ gives

**x² + y² = Ax + By.**

The centre is (A/2, B/2). The diameter has length √(A² + B²). For the figure above, A = 30 mm and B = 30√3 mm, so the diameter is 60 mm.

## What the two circles remember

With a signed radius a negative value sends you backwards on the line. After half a turn the direction and the sign both reverse, so the same point P is visited again. Using the absolute distance instead puts that second point on the opposite ray, on a second circle tangent at O.

This explains a detail of [Marks’s experiment, page 196](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=203). The drawing board turned with the crank while the pencil followed the actual signed motion of the valve. The branches of the recorded trace appeared on the **same side** of the origin. The draftsman could separate them for comparison.

Label the two circles by valve direction and you can recover the sign. Remove the labels and ξ and −ξ give exactly the same pair. That is an ambiguity of half a period.

## From the diameter to j

On [page 34](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=2), Steinmetz names the Zeuner diagram as a mechanical precedent. He objects to two circles for an electrical sine wave because they leave the phase indefinite. The passage does not say he was correcting Zeuner’s steam-engine design or responding to the footnote.

On [pages 35–36](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=3), a revolution represents one period and the signed chord gives the instantaneous value. The **diameter vector** can stand for the entire sinusoid. Steinmetz also explains how to rescale it to the effective (RMS) value. The example here keeps peak units.

On [pages 37–38](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=5), write the components of the diameter as A + jB, using the letters above. A quarter-turn takes (A, B) to (−B, A). Multiplication gives exactly that result if j² = −1.

**j(A + jB) = −B + jA.**

With the reading rule above the new wave is −B cos θ + A sin θ. This equals the old wave evaluated at θ − 90°, which explains Steinmetz’s word *lag*. His algebra lets him add the diameters for waves of the same frequency without constructing each instantaneous sum.

The circle identity is exact for a sinusoid. The approximation enters earlier, in treating a linkage as sinusoidal. See [Zeuner’s discarded term](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=28) and [what the model recorded](sources.md#the-model-that-drew-its-own-diagram).
