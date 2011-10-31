## graphie-helpers

**rectchart( divisions, colors[, row #] )**

Produces a single row of blocks which may be divided into several sections and colors. To make multiple rows, you must use the "row #" field to specify which row it is for formatting purposes.

    init({ range: [ [0, 1], [0, 30] ], scale: [250, 25] });
    rectchart( [10, 5], ["#28AE7B", "#999"] )

![rectchart()](https://lh4.googleusercontent.com/-9nQHLISWREc/Tq7Gbm8vMXI/AAAAAAAAAok/UFXpLNvPtvs/s800/rectchart.png)



### Unasked Questions

* How do I draw 3D figures as in the "[Solid Geometry](http://www.khanacademy.org/exercises?exid=solid_geometry)" exercise?

Those figures are drawn "manually" using the tools from graphie.js; specifically, path() and arc(). Here is the code used in that exercise to draw a "cube":

    init({
        range: [ [-1, 4], [-0.6, 3.1] ]
    });
    path([ [0, 0], [0, 2], [2, 2], [2, 0], true ]);
    path([ [2, 0], [3, 1], [3, 3], [1, 3], [0, 2] ]);
    path([ [2, 2], [3, 3] ]);

![Manually drawn cube](https://lh3.googleusercontent.com/-hlBphDFDSu0/Tq7MaRDrCTI/AAAAAAAAAo0/CRCMrkgO4YU/s800/cube.png)