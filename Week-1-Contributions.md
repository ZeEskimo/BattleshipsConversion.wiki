This wiki page holds all the team contributions for the Week One tasks.

_Team members please place your contributions below._

**1.	What kind of tools can we use to convert VB code into C# code?**

*Suggestion: *
- VB.Net to C# Converter (http://www.vbconversions.com)

*Others:*
- Octopus .NET Translator
- varycode
- vbconversions
- Telerik (http://converter.telerik.com/)
- Carlosag (http://www.carlosag.net/tools/codetranslator/)
- DotnetSpiders (http://www.dotnetspider.com/convert/Vb-To-Csharp.aspx)

**2.	Investigate Coding standards for the conversion project.**

There is a saying *"It doesn't matter what the standards are, as long as you have them and everyone agrees to adhere to them!"* So I found a standard from this webpage which is used by Clint Edmonson (http://www.notsotrivial.net/blog/post/2008/12/holiday-goodie-bag-free-c-and-vb-coding-standards-reference-documents.aspx).

***CSharp Coding Standards.doc*** and ***VB NET Coding Standards.doc*** already upload to the Google Drive.

**3. List of files and descriptions** Incomplete for now.
 - Bin
  * Compiled code and resources
 - Lib
  * Third party libraries including cygpath, SwinGame, godly plus mac and win appropriate libraries.
 - Resources
  * animations
  	* Files for startup splash screen
  * bundles
  * fonts
  	* Font files for text throughout the game
  * images
  	* All related images for main menu, game screen, ships, splashback and more.
  * panels
  	* Txt file that defines the location of the images and game icons.
  * sounds
  	* Music files and sound effects
  * highscores.txt
  * SwinGame.ico

 - src
 	* All Classes related to Battleships
 - tmp
 	*yes.
 - build.sh
 	* builds program
 - clean.sh
 - run.sh
 	* runs the Battleship Program
 - contributors.txt
 - README.md

**4. Comments on Documentation of the project ** from Jaxon.

It looks like that the whole project is highly documented throughout all the modules.
We should be able to intrepret most of the code via the comment section in each member.

"Jaxon"

**5. Functional Issues in Battleships Game ** from Vik 

1. Arrow Keys 
The arrow keys to move the ships do not work properly. 
The right arrow should move the Ship selected towards the intended direction. <Enter>

2. Moving Ships
One is unable to move the battleships on the desired  
coordinates while setting up the board.<Enter>

3. High Scores 
High score cannot be more than 85. <Enter>

4. Coordinates 
The coordinates are misleading. [4, 4] in the 
comments does not make sense in the game. <Enter> 

5. Number of shots 
The number of shots in the game are not accurate. <Enter>
When one clicks on the same block again, <Enter>
it should not increment the shots. <Enter>

_**End wiki.**_