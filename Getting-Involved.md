So you want to get involved with the creation of new exercises? Awesome! We're very early in the process and the framework is being updated nearly every day so it's important to keep in active communication with everyone else.

# Testing Exercises

You may want to start out by helping us [test our exercises](https://github.com/Khan/khan-exercises/wiki/Testing-Exercises) to get a deeper understanding of our framework and our existing exercises.

# Communication

The team that's working on exercises lives in the ["Exercises" Hipchat chat room](http://www.hipchat.com/g2m3UVDtY). We're in there most of the time and always read the backlogs - it's, by far, the best way to keep in communication with everyone else.

# Who's Working on What?

The best way to keep track of what's being worked on is to check out our [Trello board](https://trello.com/board/exercises/4d87e664967a0775082939ab). We used to use this [Google Docs Spreadsheet](https://spreadsheets.google.com/spreadsheet/ccc?key=0AsgWawUKHSJldGlvX3RUX2FyMEpMdzdRRWlOLXg3TVE&hl=en_US&authkey=CJWi-LMM).

If you're interested in working on the code behind the framework, please make sure you [look at the issues in the Issue Tracker](https://github.com/Khan/khan-exercises/issues) and see who is working on what.

Again, please be sure to actively communicate with everyone else so that we're aware of what's going on and so that there's no duplication of effort. 

# Creating New Exercises

To start, [create an account on Github](https://github.com/signup/free) (if you haven't done so already).

Create a fork of the [Khan Exercise Framework](https://github.com/khan/khan-exercises) ([More details of forking](http://help.github.com/forking/)).

Before you write any code be sure to create a new branch in your repository in which all the changes will be committed. More details about Git branches can be found in the [Pro Git chapter on branches](http://progit.org/book/ch3-1.html) and in the chapter on [remote branches](http://progit.org/book/ch3-5.html).

After you pulled the code, make sure that you serve the files from some sort of a server: "cd khan-exercises" "python -m SimpleHTTPServer" works well enough.


After your new branch has been pushed to your repository you can now send a [pull request](http://help.github.com/pull-requests/). Be sure to reference the bug(s) that you're fixing in the commit messages and in the pull request description (this helps us to track the changes easier).

# Best Practices

* Make sure you include as little JavaScript code inside your exercises as possible. Try to strip out un-needed methods and move extraneous (but reusable) code into the utility modules (located in `utils/`).
* Be sure to use good code formatting when writing your script. We tend to follow the [jQuery Core Styling Guidelines](http://docs.jquery.com/JQuery_Core_Style_Guidelines).
* Convert exercises from multiple choice to free answer where possible.
* Focus on both question and hint clarity. Exercises do not have to match relevant videos' content word for word, but they should be on par in terms of quality.