Lorem ipsum and all that stuff...

# Introduction
On this page, you will be able to find out about how everything in the program works.

## Basics

### The UI
When you first launch the program, you will be greeted by [this](https://drive.google.com/open?id=0BzRHBagyBKTQVXoweFJOc21xXzA&authuser=0) beautiful screen. As it says in the prompt, to begin a test, you press the "Import Test File" button in the top left-hand corner.

## "Experimental Features"
We're always trying to come up with ways to improve the user experience and eliminate sources of frustration with other vocab testing programs. As part of the main VTP5 functionality, all spaces, punctuation and case are ignored when comparing the user's answer with the correct answer(s) - but maybe that doesn't go far enough. We know how annoying it can be when you make an accidental typo or miss out part of the answer (which you knew anyway), immediately destroying your once perfect 100% success rate. 

"Experimental features" are extra bits of functionality which can be turned on by clicking the **Settings** button on the bar at the top of the application. They're designed to help make the vocab-learning experience much less stressful and infuriating, but aren't yet at a stage where they're good enough to be incorporated into the main program.

As of the latest version of VTP5 (alpha version 0.1.2), the following "experimental features" can be enabled:
* If the user has only typed part of the answer, or if they have typed too much text, but the answer is still found somewhere in their input, the application prompts the user *once* to check their answer with an "Are you sure?" message.
* Using an open-source spell-checking library ([Jazzy](http://jazzy.sourceforge.net/)), the program can detect English spelling mistakes in the user's answer and prompt the user *once* to check their answer with an "Are you sure?" message.

Here are some "experimental features" which we hope to implement in later versions of VTP5:
* Use a typo-detection algorithm to detect possible mistakes, and prompt the user to check their answer in these cases.