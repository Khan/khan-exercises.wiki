Some possible solutions for how inheritance templating could work.

# Variables

```html
<div class="hints">
  <var id="A">4</var>
  <var id="B">A + 2</var>
</div>
```

Later...

```html
<div class="hints">
  <var id="A">5</var>
  <var id="C">B + 1</var>
</div>
```
IDs that are the same are replaced. Any other variables are appended to the end and run at the end (thus C is 8 in this example).

How do we handle LIs inside of a UL variable? Perhaps we can do it the same as multiple choice problems.

# Problems, Solutions, Hints

All need advanced manipulation (append, prepend, before, after, and remove).

Root:
```html
<p class="item">Jeff</p>
```

Subclass:
```html
<p class="item">John</p>
```

This does a straight replacement. You can change how the operation is done using the `data-apply` attribute, for example:

```html
<span class="item" data-apply="append">, is really nice.</span>
```

Will give you:

```html
<p class="item">Jeff<span>, is really nice.</span></p>
```
Internally we can map these directly to jQuery methods (append, prepend, before, after, and remove).

# Multiple Choice

It might be possible to use the same templating technique for this problem as well.

Root:
```html
<ul class="choices">
  <li class="a">A</li>
  <li class="b">B</li>
</ul>
```

Subclass:
```html
<ul class="choices">
  <li class="a">AAA</li>
  <li class="b" data-apply="remove">B</li>
  <li class="c">CCC</li>
</ul>
```

This results in two choices: AAA and CCC (A was replaced with AAA, B was removed, CCC added).

# Formulas

Also need advanced manipulation - but elements need to be removed at the end. Although this may already be handled by the framework.