At the moment the testing facilities for exercises is rather limited - but rapidly improving. They're mostly in place so that you can reproduce specific styles of problems or even specific problems themselves.

Right now you can do some configuration via the query string. Properties that can be configured include:

* `?debug` shows a useful debug view that lists all the vars and gives a link back to the specific problem that you're viewing as well as the problem type
* `?problem=2` only display problems of the 3rd type, defined within an exercise. You can change the number to correspond to the specific type of problem that you wish to view. Useful for when you're adding new problem types and you wish to test them explicitly. (Additionally, you can specify the ID of the problem type that you wish to view, if it has an ID, for example: `problem=median`.)
* `?seed=5` sets the seed of the random number generator to 5. If you reopen an exercise with the same seed, you can reproduce a problem.

Before deploying, we'll need to make sure that all the exercises actually still work! For now (and probably changing imminently), this involves downloading the code and opening an exercise file in your browser. Click through the hints and check for functionality and clarity. Most exercises have multiple problem types, so be sure to check those as described above with `?problem=name-of-problem-type`.