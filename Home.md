A Kohonen Self-organising Map (SOM) maps input patterns onto a 
regular grid (usually two-dimensional) where each node in the grid is a
model of the input data, and does so using a method which ensures that any
topological relationships within the input data are also represented in the
grid. This implementation supports the use of non-numeric patterns.

In layman's terms, a SOM can be useful when you you want to discover the
underlying structure of some data.

Example
-------
The file 
[colour.hs](https://github.com/mhwombat/som/blob/master/examples/colours.hs)
builds a Self-Organising Map (SOM) based on the colours in an
image. As the SOM learns the colours in the image, it builds a map of the
colour distribution of the image. The map here is a hexagonal grid with 7
tiles in it, so it divides the colours into 7 clusters. The value associated
with each tile is the RGB value of the colour for that cluster.

The program may take a minute or two to run.
The output is the list of indices for the hexagonal grid,
paired with the colour associated with that cluster.

Here is some sample output for the image shown.
I've coloured in a hexagonal grid to illustrate the result.
(The program doesn't actually draw the grid; it only outputs the raw data.)

![SOM illustration](https://github.com/mhwombat/som/blob/master/examples/somTutorial.png?raw=true)

The SOM does a good job of representing the colours in the image. However, the gold in the cat's medallion, the yellow around its spots, and the pink of the cat's nose aren't shown. If we had used a bigger grid, it would probably show those colours as well. (You might think that the white of the cat's body is also missing, but those pixels are actually light blue because the cat's body is shiny and reflects the surroundings.)

_Discuss classification_

To do
-----
_Discuss scaling and normalising data_

_Discuss distance metrics_

_Advice on how to improve results_

Recommended reading
-------------------
* [ai-junkie SOM tutorial](http://www.ai-junkie.com/ann/som/som1.html)
* [Tom Germano](http://davis.wpi.edu/~matt/courses/soms/)