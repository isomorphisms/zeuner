# Zeuner’s valve diagram

Where is the slide valve when the crank points in a given direction? On [Plate I, figure 2](https://www.e-rara.ch/download/pdf/16695551.pdf#page=2), lay a straightedge through **O** in the direction of the crank. The distance to the valve circle gives the displacement from mid-position in the harmonic approximation. The valve first has to travel the distance by which it overlaps the port at mid-position. Engineers call this overlap the **lap**. The segment **VP** beyond the lap circle gives the width open to steam, up to the width of the port.

Gustav Zeuner used this drawing to work out when steam enters and leaves a cylinder. At the [1893 International Electrical Congress in Chicago](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=2), Charles Proteus Steinmetz asked why electrical engineers made so little use of a polar diagram already familiar to mechanical engineers.

[Five foldout plates](plates/README.md) · [Worked example](problem-1.md) · [From a circle to j](circles.md) · [Sources and editions](sources.md)

[![Plate I. The eccentric drives the slide valve above the cylinder. Below are the valve circles, steam events and cutoff construction.](plates/plate-1.jpg)](plates/plate-1.jpg)

*Plate I, 1869. [ETH-Bibliothek Zürich, Rar 17385](https://www.e-rara.ch/zut/content/titleinfo/16525703), public domain. [Open the full-size plates PDF](https://www.e-rara.ch/download/pdf/16695551.pdf#page=2).*

## Reading the drawings

Gustav Zeuner, [*Treatise on Valve-Gears*](https://doi.org/10.3931/e-rara-61045), third edition, translated by Moritz Müller, London, E. & F. N. Spon, 1869. The page numbers below are the ones printed in the book. Use [the page concordance](sources.md#finding-the-right-page) to switch scans. The Harvard copy skips pages 14 and 15.

| Open the original | What to look for |
| --- | --- |
| [Plates I–V, separate PDF](https://www.e-rara.ch/download/pdf/16695551.pdf#page=2) | The mechanism at the top of Plate I drives the valve whose timing appears below. |
| [Pages 11–12](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=27) | The contribution of the finite eccentric rod, which Zeuner calls the “missing quantity.” |
| [Pages 13–14](https://www.e-rara.ch/zut/download/pdf/16525703#page=30) | Figures 3 and 4 and the footnote explaining why two circles appear. |
| [Page 17](https://upload.wikimedia.org/wikipedia/commons/b/bf/Treatise_on_Valve-gears-_With_Special_Consideration_of_the_Link-motions_of_..._%28IA_treatiseonvalve00mlgoog%29.pdf#page=31) | Figure 5 gives the short construction for a single eccentric. The eccentricity is the **diameter** of the valve circle. |
| [Page 23](https://www.e-rara.ch/zut/download/pdf/16525703#page=40) | Read the opening from the drawing. Start at dead centre, where 30 mm of displacement and 24 mm of outside lap leave 6 mm open. |
| [Pages 28–30](https://www.e-rara.ch/zut/download/pdf/16525703#page=45) | Work backwards from admission ending at 80% of the piston stroke and exhaust beginning at 96%. Use Plate I, figure 3. |

To see the motion, choose **Valve** in the [steam engine simulator](https://mechsimulator.com/tools/steam-engine/). Pause and drag the flywheel, or advance 10° at a time. Follow the valve as its edge first uncovers a port. For another construction, see Llewellyn V. Ludy, [*Steam Engine Indicators and Valve Gears*, figure 22](https://upload.wikimedia.org/wikipedia/commons/9/9d/Steam_engine_indicators_and_valve_gears%3B_%28IA_steamengineindic00ludy%29.pdf#page=121).

## Why Steinmetz wanted a single circle

Read [Zeuner’s footnote on page 14](https://www.e-rara.ch/zut/download/pdf/16525703#page=31) beside [Steinmetz’s pages 34–35](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=2). Half a revolution later, the valve is equally far from centre on the opposite side in the harmonic approximation. With a signed radius the two readings land on the same point of one circle. Drawing the distance outwards on both rays gives two touching circles. The mechanical drawing can label the two directions. An unmarked pair alone cannot distinguish a wave from its negative.

In [*Complex Quantities and Their Use in Electrical Engineering*, pages 36–38](https://forum.aethercosmology.com/uploads/short-url/g5TdeZ5OHaPuNdf3mF8e4toGJM5.pdf#page=4), Steinmetz keeps the diameter as a vector and writes its horizontal and vertical components as a + jb. Multiplication by j sends (a, b) to (−b, a). In his convention that quarter-turn represents a quarter-period **lag**. [Second scan of the paper](https://www.nzdr.ru/data/media/biblio/nauka/af/3.%20Aether%20Mage/Steinmetz-CPComplexQuantitiesandTheirUseinElectricalEngineering.pdf#page=2).

[![Reading the opposite dead centres on a pair of circles and on a single signed circle.](dead-centres.svg)](circles.md)

[Follow the construction from the signed radius to j.](circles.md)

## Testing the approximation

What would a valve draw if it held the pencil? William Dennis Marks describes a [model of Stephenson’s link motion](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=194) in *The Relative Proportions of the Steam-Engine* (1884), §74. The crank drove a rotating drawing board while a pencil followed the valve. [Figure 32](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=195) shows the apparatus. [Page 190](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=197) reports discrepancies beyond the correction Zeuner had set aside.

Compare [the calculated diagram, figure 35](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=204), with [the traces from the model, figures 37 and 38](https://rexresearch1.com/SteamLibrary/RelativeProportionsSteamengineMarks.pdf#page=207). The attachment of the eccentric rods introduces an error that can vanish at dead centre yet affect the cutoff. [Read the experiment and the 1858–59 exchange on short rods](sources.md).
