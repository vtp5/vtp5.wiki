# Introduction
On this page, you will be able to find out about how everything in the program works.

##The UI
When you first launch the program, you will be greeted by [this](https://drive.google.com/open?id=0BzRHBagyBKTQVXoweFJOc21xXzA&authuser=0) beautiful screen. As it says in the prompt, to begin a test, you press the "Import Test File" button in the top left-hand corner. Doing this opens a [new window](https://drive.google.com/file/d/0BzRHBagyBKTQZzduM2hFcGVJV2M/view?usp=sharing) that lets you choose the type of file you want to import. As of update 0.2.1, csv has not been added to the program. The different file types are spoken about in more detail below.

##File Types
###CSV Files
CSV files is one of the new additions to the program. As of release 0.2.1, they have not been added to the program. These will be the replacement for Text files as we can include more features that can be modified depending on each file.
###Text Files
Text files were used by VTP4. We included support for these as there is a large number of these files already available for use.
###Progress Files

## Experimental Features
We're always trying to come up with ways to improve the user experience and eliminate sources of frustration with other vocab testing programs. As part of the main VTP5 functionality, all spaces, punctuation and case are ignored when comparing the user's answer with the correct answer(s) - but maybe that doesn't go far enough. We know how annoying it can be when you make an accidental typo or miss out part of the answer (which you knew anyway), immediately destroying your once perfect 100% success rate. 

Experimental features are extra bits of functionality which can be turned on by clicking the **Settings** button on the bar at the top of the application. They're designed to help make the vocab-learning experience much less stressful and infuriating, but aren't yet at a stage where they're good enough to be incorporated into the main program.

As of the latest version of VTP5 (update 0.2.1), the following "experimental features" can be enabled:
* **Spell Checker:** Using an open-source spell-checking library ([Jazzy](http://jazzy.sourceforge.net/)), the program can detect English spelling mistakes in the user's answer and prompt the user *once* to check their answer with an "Are you sure?" message.
* **Iffy Answer Detector:** If the user has only typed part of the answer, or if they have typed too much text, but the answer is still found somewhere in their input, the application prompts the user *once* to check their answer with an "Are you sure?" message.
* **Typo Detector:** The Levenshtein distance between the user's answer and the correct answer(s) is calculated and used to detect possible typos; if there are any, the program prompts the user *once* to check their answer with an "Are you sure?" message.