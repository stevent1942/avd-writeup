# AVD Writeup

## Name: Steven Toan
## Course: SEP10
## Period: 2
## Concept: AVD

### Context
AVD, standing for Advanced Visual Design allows people to design their projects more than CSS can, allowing for different and advanced colors, animation, skew, rotation, 3d, etc.

### Notes to Remember

#### Basics
* Height changes the height of an object
* Width changes the width of an object
* Strong tag will bold text, `<strong>`
* Underline tage is `<u>`, and it’ll underline text
* `<em>` tag slants your text, as it will become italic
* `<s>` tag can show when something is no longer correct
* Font-size changes the size of the text
* Box-shadow will cause an object to cast a shadow
* Opacity will cause an object to become transparent, 0 is fully visible and 1 is invisible.


#### Colors
* Linear Gradients are Smooth Transition between colors
  * You can choose which colors and direction
* Complementary and Tertiary Colors,
  * Complementary colors sit on the opposite side of each other on the color wheel, such as red and cyan. (Contrast)
  * Tertiary colors are made by mixing a primary color with a secondary color neighboring it, such as red and orange
* Tone and Hue
  * Tone can be adjusted by adding gray to it
  * Hue is the color itself
* Striped Gradients creates repeating stripes where you can set which color will be on it and how much space they take before swapping colors

#### Positioning
* Input code is opposites,
  * Top goes bottom, 
  * Left goes right,
* Relative will make element stick to its normal position/original position
* Absolute positioning makes surrounding elements ignore it.
  * Places exactly where you want it to be on the page
  * WIll be locked to the closest relative code
  * Goes out of the flow, allowing other elements to move in its place (Caused Z overlap is in same place)
* Fixed Positioning will lock the element into a certain position
  * Kind of like sticking a sticky note on your screen
  * Other elements will ignore it
* Float Positioning can be used to make elements stand out from the rest
  * Able to get pushed left or right
* Overlapping Elements
  * Z allows you to edit and change the position of the Z axis of elements, meaning you can choose which elements will appear in front of other elements

#### Animations
* @keyframes 
  * Will create keyframes for animations, traveling between each to create an animation
* Animation Count
  * How many times the animation will loop
  * To loop endlessly, you can set the value to loop/replay
* Key
  * Ease: Slow, Fast, Slow
  * Ease-in: Fast, Slow
  * Ease-Out: Slow, Fast
  * Linear: Smooth
* Bezier curves
  * Determines a curve of an animation
* Animation Duration
  * How long an animation lasts
 
 #### Geometry
 ##### My Group's Project
* Scale
  * Decimal determines percentage
  * Value <1 will become smaller, for example 0.8 is 80% of 1, making it smaller
  * Value >1 will become bigger, for example 1.2 is 120% of 1, making it bigger
* Skew
  * X will make it “tilt” to its x axis
  * For example, 8 will show up as | as it is flat and sideways
  * Y will make it "tilt" towards its y-axis
  * For example, W will show up as _ as it is flat and tilted vertically
* Rotation
  * Rotates elements clockwise,
  * 90 degrees will turn it like a right angle, sideways
  * 360 will flip it it in a circle
  * 180 will flip it upside down
* Hover
   * Putting :hover{ } after and element and inputing code in the space will cause the code to take effect after hovering over that element



[text](URL)

Inline `code` snippet

```language
multi
line
code
snippet
```

---

NOTE: to see the raw code for this file, click [here](https://raw.githubusercontent.com/hstatsep/other/main/writeups/template.md)
