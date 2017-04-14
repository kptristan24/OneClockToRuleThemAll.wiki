**P**rogress: The clock face prototyping is coming along as is the display abstraction code. Tristan and Scott have been in contact with McGrath and have been working towards getting some test parts printed. They worked through developing a "font" for the letters and figuring out how to work with letters with cutouts like 'o'. 

I've been working on more display abstraction code. There are currently functions in place to update the clock face with the correct words just by passing in a time. This makes the base clock state (just showing the time) only a couple lines of code in total. 

**P**roblems: No large problems other than figuring out how to handle letters with pieces that don't normally have connections. The center of 'o' is typically not connected to the outer edge which makes it harder to work with. We've changed to a font based off one we saw in a set of cookie-cutters which have little connections to the outside at two places on the circle. 

**P**lans: First combined test of my code and their first prototype clockface print this coming week. I also need to tackle writing the scrolling font code and an abstraction for making interacting with buttons easier.