We just started working on documenting all of the utility functions. A great way to help
out *and* become more familiar with the modules is to help us expand the documentation by editing the reference wiki. Feel free to adjust formatting, re-organize, whatever makes it easier for everyone to find the utility modules they need.

### Common Utilities
 * [`math`](#math)
 * [`math-format`](#math-format)
 * [`word-problems`](#word-problems)
 * [`spin`](#spin)

### Less common math stuff
 * [`angles`](#angles)
 * [`calculus`](#calculus)
 * [`congruence`](#congruence)
 * [`convert-values`](#convert-values)
 * [`exponents`](#exponents)
 * [`expressions`](#expressions)
 * [`polynomials`](#polynomials)

### Graphics
 * [`graphie`](#graphie)
 * [`graphie-geometry`](#graphie-geometry)
 * [`graphie-helpers-arithmetic`](#graphie-helpers-arithmetic)
 * [`graphie-helpers`](#graphie-helpers)
 * [`graphie-polygon`](#graphie-polygon)
 * [`interactive`](#interactive)

### Specialized
 * [`derivative-intuition`](#derivative-intuition)
 * [`kinematics`](#kinematics)
 * [`parabola-intuition`](#parabola-intuition)
 * [`probability`](#probability)
 * [`slice-clone`](#slice-clone)
 * [`stat`](#stat)
 * [`unit-circle`](#unit-circle)


<h2 id="math"><a name="wiki-math">math</a></h2>
`cleanMath( expr )`

> Simplify formulas before display by removing, eg, `+ -`, `- -`, and `^1`

`rand( num )`

> Returns a random int in `[0, num)`

`digits( n )`

> Returns an array of the digits of a nonnegative integer in reverse order
>
>     digits( 376 ) = [ 6, 7, 3 ]

 * `integerToDigits`

> Returns an array of the digits of a nonnegative integer
>
>     digits( 376 ) = [ 3, 7, 6 ]

`digitsToInteger`

> Returns an integer from an array of the digits
>
>     digits([ 6, 7, 3 ]) = 673

`padDigitsToNum`

`powerToPlace`

`roundTowardsZero`

`getGCD`

`getLCM`

`getPrime`

`isPrime`

`isOdd`

`isEven`

`getOddComposite`

`getEvenComposite`

`getComposite`

`getPrimeFactorization`

`getFactors`

`getNontrivialFactor`

`getMultiples`

`splitRadical`

`randRange`

`randRangeUnique( min, max, count )`

> Returns an array (of size count) of unique numbers between min and max

`randRangeWeighted`

`randRangeExclude`

`randRangeWeightedExclude`

`randRangeNonZero`

`randFromArray`

`randFromArrayExclude`

`roundTo(place, value)`

> Rounds given value to specified integer place.  Negative values round left of the decimal.  
> Example: roundTo(2, 123.456) returns 123.46

`floorTo`

`ceilTo`

`toFraction`

`shuffle`

`sortNumbers`

`truncate_to_max`

`restoreSign`

`isInt`

<h2 id="math-format"><a name="wiki-math-format">math-format</a></h2>
`negParens`

`decimalFraction`

`reduce`

`toFractionTex`

`fraction`

>fraction(numerator, denominator)

`mixedFractionFromImproper`

`mixedFraction`

`fractionReduce`

`fractionSmall`

`piFraction`

`reduces`

`fractionSimplification`	

`mixedOrImproper`

`splitRadical`

`formattedSquareRootOf`

`squareRootCanSimplify`

`cardinal`

`Cardinal`

`quadraticRoots`

`commafy`

`plus`

`randVar`

> Returns a random algebraic variable (such as "x", or "y" ) to use in expressions.

<h2 id="word-problems"><a name="wiki-word-problems">word-problems</a></h2>
`plural( ... )`

> Pluralization helper
>
> Return “s” if NUMBER is not 1:
>
>     plural( NUMBER )
>
> If necessary, magically pluralize <singular> and return “NUMBER word”:
>
>     plural( NUMBER, singular )
>
> Return “NUMBER word”:
>
>     plural( NUMBER, singular, plural )
>
> If necessary, magically pluralize <singular> and return “word”:
>
>     plural( singular, NUMBER )
>
> Return “word”:
>
>     plural( singular, plural, NUMBER )

`person( i )`

> Returns a person’s name from the shuffled list

`personVar( i )`

> Returns the lower case first letter of the person’s name

`he( i )`

> Returns “he” or “she”

`He( i )`

> Returns “He” or “She”

`him( i )`

> Returns “him” or “her”

`his( i )`

> Returns “his” or “her”

`His( i )`

> Returns “His” or “Her”

`An( word )`

> Returns “A”, or “An” if `word` starts with a vowel

`an( word )`

> Returns “a”, or “an” if `word` starts with a vowel

`vehicle( i )`

> Returns a type of vehicle from the shuffled list

`vehicleVar( i )`

> Returns the lower case first letter of the vehicle type

`course( i )`

> Returns the name of a course (algebra, Spanish, etc.) from the shuffled list

`courseVar( i )`

> Returns the lower case first letter of the course name

`exam( i )`

> Returns a synonym for exam (test, quiz, etc.) from the shuffled list

`binop( i )`

> Returns an unusual character symbol (diamond, circle, etc.) from the shuffled list.

`item ( i )`

> Returns an item that can be grouped
>
> see also: `group()` `groupVerb()`

`group( i )`

> Returns the name of a group of items
>
> see also: `item()` `groupVerb()`

`groupVerb( i )`

> Returns the verb describing grouping a type of item
>
> see also: `item()` `group()`

`store( i )`

> Returns a type of store/shop

`storeItem( i, j )`

> Returns an item that can be bought at a particular store
>
>  * `i`: which store in the shuffled list
>  * `j`: which item in the shuffled list
>
> see also: store

`pizza( i )`

> Returns a round food item

`exercise( i )`

> Returns a physical exercise

`timeofday( i )`

> Returns a rough time of day (in the morning, at night, etc.)

`school( i )`

> Returns the name of a school

`clothing( i )`

> Returns an article of clothing

`color( i )`

> Returns the name of a color

`fruit( i )`

> Returns the name of a piece of fruit

`deskItem( i )`

> Returns the name of an office supply

`distance( i )`

> Returns a unit of distance (miles/kilometers)

`rode( i )`

> Returns the past tense verb for an activity
>
> see also: `ride()` `bike()` `biked()` `biking()`

`ride( i )`

> Returns the infinitive verb for an activity
>
> see also: `rode()` `bike()` `biked()` `biking()`

`bike( i )`

> Returns the object noun for an activity
>
> see also: `rode()` `ride()` `biked()` `biking()`

`biked( i )`

> Returns a more specific past tense verb for an activity
>
> see also: `rode()` `ride()` `bike()` `biking()`

`biking( i )`

> Returns the present progressive tense verb for an activity
>
> see also: `rode()` `ride()` `bike()` `biked()`

`farmer( i )`

> Returns a type of farmer
>
> see also: `crop()` `field()`

`crop( i )`

> Returns the name of the crop grown by a farmer
>
> see also: `farmer()` `field()`

`field( i )`

> Returns the type of field used by a farmer
>
> see also: `farmer()` `crop()`

`side( i )`

> Returns “left” or “right”

`shirtStyle( i )`

> Returns a style of shirt


<h2 id="math">math</h2>
<h2 id="spin">spin</h2>
<h2 id="angles">angles</h2>
<h2 id="calculus">calculus</h2>
<h2 id="congruence">congruence</h2>
<h2 id="convert-values">convert-values</h2>
<h2 id="exponents">exponents</h2>
<h2 id="expressions">expressions</h2>
<h2 id="polynomials">polynomials</h2>
<h2 id="graphie">graphie</h2>

`scaleVector`

`scalePoint`

`circle`

`ellipse`

`arc`

`path`

`line`

`grid`

`label`

`plotParametric`

`plotPolar`

`plot`

`init`

`style`

<h2 id="graphie-geometry">graphie-geometry</h2>
<h2 id="graphie-helpers-arithmetic">graphie-helpers-arithmetic</h2>
<h2 id="graphie-helpers">graphie-helpers</h2>
<h2 id="graphie-polygon">graphie-polygon</h2>
<h2 id="interactive">interactive</h2>
