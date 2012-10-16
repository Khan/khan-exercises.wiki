So you want to get involved with the creation of new exercises? Awesome! Play around with [the exercises on the knowledge map](http://www.khanacademy.org/exercisedashboard) to get a sense of what's there and what's missing. You can find a diverse list of good exercises and helpful tips [here](https://github.com/Khan/khan-exercises/wiki/Good-examples-and-pro-tips). 

In true Khan Academy fashion, Sal and Marcia made [a few videos](http://vimeo.com/album/1688597) on how to make exercises, and the best way to learn is to try it out yourself. :)

## Where is everybody?

Come hang out with us in our [public chat room](http://www.hipchat.com/gBuXeXUWH)! We're in there most of the time and always read the backlogs. We like to learn from one another, brainstorm together, and also coordinate to avoid duplicate work. If you'd like to do one of the tasks listed on Trello, let us know.

## What should I work on?

Check out our [Trello board](https://trello.com/board/exercises/4d87e664967a0775082939ab) and pick a card with a green label. These cards are nicely scoped tasks to help you get acquainted with the code while improving our exercises.

Have you tried fixing any bugs in our [issue tracker](https://github.com/Khan/khan-exercises/issues)? There is a monstrous number of open issues, but fortunately most of them are not real bugs. You can click the link provided to open sandcastle up to the exact same problem that the user was facing. Or click the "Answer timeline" link to see what answers the user provided and what hints the user took. If you use Chrome, check out [this Chrome extension](https://github.com/marcia/sesame) that opens the same problem locally when you type the letter "o"! Please comment on the issue to say whether it is an invalid or valid issue by doing one of the following:

* Writing `realbug` in your comment if it is a valid issue.
* Writing `notabug` in your comment if it is an invalid issue. This would be the case if the user misunderstood the question, or if you cannot reproduce the issue.

Feel free to include more information in your comment regarding what the underlying problem might be. If you think you can fix the issue try submitting a [pull request](http://help.github.com/send-pull-requests/) to fix it!

[We have an experimental tool](http://www.eater.net/khanissues) to help sort through all the open issues. This tool sorts out the issues that have already been categorized as `realbug` or `notabug` and may make it easier to sift through the overwhelming number of open issues.

## How do I share my work with millions of Khan Academy users?

To start, [create an account on Github](https://github.com/signup/free) (if you haven't done so already).

Create a fork of the [Khan Exercise Framework](https://github.com/khan/khan-exercises) ([More details of forking](http://help.github.com/forking/)).

Before you write any code, be sure to create a new branch in your repository in which all the changes will be committed. More details about Git branches can be found in the [Pro Git chapter on branches](http://progit.org/book/ch3-1.html) and in the chapter on [remote branches](http://progit.org/book/ch3-5.html).

After you pulled the code, make sure that you serve the files from some sort of a server:

```bash
cd khan-exercises
python -m SimpleHTTPServer # or python3 -m http.server
```

Now if you open your browser to [localhost:8000](http://localhost:8000) (or http://127.0.0.1:8000/) and you should see the contents of the `khan-exercises` directory.  Navigate to the `exercises` subfolder, and an HTML file under there to see an exercise.

After your new branch has been pushed to your repository you can now send a [pull request](http://help.github.com/pull-requests/). Be sure to reference the bug(s) that you're fixing in the commit messages and in the pull request description (this helps us to track the changes easier). Once you've submitted the pull request, you will be able to see it in our [sandcastle](http://sandcastle.khanacademy.org/), which you can learn more about [here](https://github.com/Khan/khan-exercises/wiki/Writing-Exercises:-sandcastle).

## Best Practices

* Make sure you include as little JavaScript code inside your exercises as possible. Try to strip out un-needed methods and move extraneous (but reusable) code into the utility modules (located in `utils/`).
* Be sure to use good code formatting when writing your script. We tend to follow the [jQuery Core Styling Guidelines](http://docs.jquery.com/JQuery_Core_Style_Guidelines) with some important exceptions:
 * we use 4 space indents instead of tabs.
 * we use `$` rather than `jQuery`
 * we do not use the liberal spacing with square brackets and parens as indicated in the style guide, except within object literals. That is, if-expressions, loop conditions, and functions should follow normal, tight wrapping:

YES:

    if (condition) {
        functionCall(bar, ["hi"], function() {
            return 42;
        });
        return { color: "red" };
    }

NO:

    if ( condition ) {
        functionCall( bar, [ "hi" ], function() {
            return 42;
        } );
        return {color: "red"};
    }


* Avoid multiple choice in favor of free answer where possible.
* Focus on both question and hint clarity. Exercises do not have to match relevant videos' content word for word, but they should be on par in terms of quality.
* Make good use of colors, and take inspiration from existing exercises for picking them. Remember that some people are color-blind, so make sure that everything would still be clear with shades of gray instead of colors.

Go [learn more about an exercise's components](https://github.com/Khan/khan-exercises/wiki/Writing-Exercises:-Home)