## Some Usage Examples

All of this is within a `div.graph` that takes no attributes.

```javascript
style({
    // 1 drawing-unit = 20 px; can also do [xs, ys] to change the aspect ratio
    scale: 20,

    // Or maybe just range: [[-24, 24], [-18, 18]]
    xrange: [-24, 24],
    yrange: [-18, 18],

    stroke: "black",
    strokeWidth: 2 // px; "2px" works too
});

// Two sides of a triangle
path([ [0, 0], [1, 0], [0, 1] ]);

// A (closed) equilateral triangle
// These are polar coordinates; maybe this is superfluous feature-adding
path([ polar(0, 0), polar(1, 0), polar(1, 60), true ]);

// Labels for that triangle!
// These are TeXed and pretty
label(polar(0, 0), "A", "below left");
label(polar(1, 0), "B", "below right");
label(polar(1, 60), "C", "above");
label(polar(1, 60), "C", 90); // same as "above"

label([-3, 4], "marcia", "left", {
    // hmm, maybe need a better name for this distance away from (-3, 4)?
    labelDistance: "4px",

    // this is CSS style, not SVG
    color: "#fff",
    background: "cornflowerblue"
});

// A big semitransparent purple circle at the origin (radius 17) with a thick
// red stroke
circle([0, 0], 17, {
    fill: "purple",
    stroke: "red",
    strokeWidth: 5,
    opacity: 0.6
});

style({
    stroke: false,
    fill: "yellow",

    clipRect: [[-7, 7], [-4, 4]]
    // scale, range are probably illegal right here
}, function() {
    // Both of these will be filled with yellow and have no stroke
    // Two tall (8:1 semiaxis ratio) ellipses clipped at the top and bottom
    ellipse([-6, 0], [1, 8]);
    ellipse([6, 0], [1, 8]);
});

// The following arc is *not* yellow or clipped but it probably looks much
// prettier than this nice diagram does
//
//        *
//       /
//      |  (5,0)  *
//       \       /
//        *-___-*
//
arc([5, 0], 4, 120, 360);

// line(a, b) is the same as path([a, b])
line([0, 1], [1, 3], {
    arrows: "->" // or "<-" or "<->" or maybe "-|>" for a different shape
});

// Maybe add shorthand color specifiers later? This is probably the most common option.
// We'll wait and see.
line(a, b, { stroke: "red" });
// line(a, b, "red");

// Grids always go through the origin
grid([-17, 17], [-13, 13], {
    stroke: "gray",
    step: [4, 3]
});

// That grid is the same as:
style({
    stroke: "gray"
}, function() {
    var x = 4 * Math.ceil(-17 / 4); // -16
    for ( ; x <= 17; x += 4 ) {
        line([x, -13], [x, 13]);
    }

    var y = 3 * Math.ceil(-13 / 3); // -12
    for ( ; y <= 13; y += 3 ) {
        line([-17, y], [17, y]);
    }
});

// Some plots
plot(function( x ) {
    // javascript Math is already imported
    return x * sqrt(x);
}, [-6, 6], {
    stroke: "red"
});

plotPolar(function( th ) {
    return 2 * sin(4 * th);
}, [0, 2 * PI], {
    stroke: "blue"
});

plotParametric(function( t ) {
    // [x, y]
    return [ sin(t), sin(2 * t) ];
}, [0, 2 * PI], {
    stroke: "green"
});

// Event handlers are basically the same as in Raphaël but use our nice coordinates for animations
circle([0, 0], 1).click(function( e ) {
    // Grow over one second
    this.animate({
        r: 2
    }, 1000);
});
```

## Thoughts and Questions

* How to translate (combine rectangular and) polar coordinates? Also it's plausible that other types of math on coordinates could be useful.
* Syntax for quadratic and curvy bezier curves and other things possible in SVG that are not straight lines (do we need this?)
* When to use degrees, when to use radians?
* It would be nice if specifying a size for the drawing wasn't necessary but was figured out automatically to fit the objects within, but I don't know if it's possible.
