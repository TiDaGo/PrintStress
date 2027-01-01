# How to use PrintStress

[Back to the main page](../../README.md)

To see how it all works, press **Examples**: the program opens a finished part, puts a load on it and calculates.

## Your own part

1. Slice the model in your slicer and save the G-code (or a sliced 3MF).
2. Press **Add part** and choose the file.
3. Choose the plastic, its moisture and the nozzle temperature. If you leave the temperature empty, it is taken from the G-code.
4. Press **Set base** and click the face the part stands on or is fastened by. Sloping faces work too.
5. Add a load: **Bar**, **Plate**, **Kettlebell** or plain **Force**. Click the place and enter the weight.
6. Press **Calculate**.

## How to read the result

- **The weight at which it will break** is always a range: plastics and prints differ.
- **Safety factor** shows how many times stronger the part is than the load you set. Take at least 3.
- **How it breaks** tells what to change. Layers come apart: turn the part when printing. Lines tear: add walls or take another plastic.
- **Bends aside**: the weight at which a tall or thin part under compression buckles. If that comes before the break, the overall answer is given by this weight.
- The colours on the part show the safety factor; red breaks first.

**more accurate but slower** makes the grid finer.

## Several parts

1. Add the second part.
2. Press **Coincident** and click two faces that touch. Matching holes meet by themselves.
3. In the properties of the joint choose screws or glue.

**Concentric**, **Parallelism**, **Distance** and **Angle** set the position more precisely. If a link is impossible, the program says why. A bar can lie on two parts at once. Holes in sloping faces are not found, so such parts are joined only by glue.

## Your own plastic

The strength in the program comes from data sheets; yours may differ. Break a sample, press **Broke such a part? Record the result** under the calculation, and enter the weight. The **Guide** button in the program shows with pictures how to do the test safely.

**Spool** in the properties of a part tells the brand, the product line and the colour. Some of it comes from the slicer: check it against the spool.

After recording, **Share the result** makes an archive with a report and photos and opens a form on GitHub. Checked results go into the common list of plastics once there are at least three samples from two people. Such plastics appear in the list under **Measured by users**.

## Files and keys

- **Ctrl+S** saves the assembly to a `.printstress` file, together with the G-code.
- **Report** saves the result to PDF.
- **Ctrl+Z** and **Ctrl+Y** undo and redo, **Del** deletes what is selected, **Esc** cancels the choice.

## What is not taken into account

Long-term load, fatigue, impact, sunlight, and defects of the print. Screws, glue and the weights themselves are not checked for strength.

For tall parts under compression, the wrinkling of thin walls and the height of the weight itself are not counted. Joined parts are checked for buckling one by one, so a column or tower made of several parts will bend aside at a smaller weight than shown.
