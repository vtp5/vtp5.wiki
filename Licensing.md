VTP5 is licensed under the GNU General Public License (Version 3). A copy of the license can be found [here](http://www.gnu.org/licenses/gpl-3.0.txt). A text file containing the license is found in the source code of this program.

VTP5  Copyright (C) 2015  Abdel-Rahim Abdalla, Minghua Yin, Yousuf Mohamed-Ahmed and Nikunj Paliwal

This program comes with ABSOLUTELY NO WARRANTY:
> 15. Disclaimer of Warranty.

> THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY
APPLICABLE LAW.  EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT
HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY
OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO,
THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
PURPOSE.  THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM
IS WITH YOU.  SHOULD THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF
ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

This is free software, and you are welcome to redistribute it
under certain conditions: see the GNU General Public License for more details.
For a copy of the source code, please refer to the contact details below.

**Contact details:**
We are currently using the email address abdelabdalla@gmail.com. Watch this space, as it is likely to change in the near future.

### Jazzy ###
In VTP5, we use an open-source library called Jazzy, which offers an algorithm to calculate the Levenshtein distance between two words; this is used as a major part of our Typo Detector feature.

We have edited one of the Jazzy files ever so slightly, changing some of the data values relating to the Levenshtein distance algorithm in a properties file. This change is marked in the Jazzy JAR file attached to the VTP5 program.

We have also, on the 1st March 2015, deleted all the Jazzy files in the JAR archive contained in the VTP5 program apart from the ones in the "com.swabunga.spell.engine" package, as we did not require any of the other classes.

*Jazzy is licensed under the [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl-2.1.html) (Version 2.1)*. The original source code can be found [here](http://sourceforge.net/projects/jazzy/?source=typ_redirect).