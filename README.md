<a name="readme-top"></a>

# Lab 4: Temp

Introduction

Lab 4 is your first Python script and it is a simple one. It is your first interactive script, meaning your script will prompt the user to enter a temperature in degrees Fahrenheit or Celsius and calculate the other, in a continuous loop until the user exits the program.
Requirements

Your script shall be named temp, be located in the root of your repo and be marked executable. Here is how you execute your script:

./temp

Your script shall interact with the user. The first thing it should print is exactly this:

Welcome to the CS 3030 Temperature Conversion Program

This welcome message should be printed only once.

Your program should then loop until the user enters 3, followed by ENTER to exit the program. Your script should prompt the user with this main menu (note the spacing, colons and number of commas):

	Main Menu

	1:Fahrenheit to Celsius
	2:Celsius to Fahrenheit
	3:Exit program

	Please enter 1, 2 or 3:

The user then enters 1, 2 or 3 (and hits ENTER)

If the user enter 3, the program exits. IMPLEMENT THIS FIRST.

If the user enters a 1, the user is prompted for degrees Fahrenheit with this prompt:

Please enter degrees Fahrenheit:

The user enters a number, which should not contain commas but can contain a decimal point or a minus sign. Assume the user enters 56.2. The program should respond with:

56.2 degrees Fahrenheit equals 13.4 degrees Celsius

In all cases, the calculated output should be displayed with one decimal place (e.g. 32.0), rounded rather than truncated. One good way to both round and print 1 decimal place is by using the "%.1f" formatter like so:

print ("\n%.1f degrees ... equals %.1f degrees ..." % (degrees, convertedDegrees))

The program then reprints the main menu and prompts the user again, in an endless loop.

If the user enters a 2, the user should be prompted for degrees Celsius with this prompt:

Please enter degrees Celsius:

The user enters a number as before, which should not contain commas but can contain a decimal point or a minus sign. Assume the user enters 91.8. The program should respond with (remember, rounded to one decimal point):

91.8 degrees Celsius equals 197.2 degrees Fahrenheit

If at any time the user enters anything non-numeric (including typing nothing and hitting just ENTER), your script should trap the error and at a minimum, print a message that includes:

Invalid entry

You should then reprint the main menu and start over at the beginning. Do not re-prompt for the degrees, start over at the top. Do not reprint the Welcome message.

Your script should include these two functions to calculate its results (yes, you should use floating point numbers):

def fahrenheitToCelsius(fahrenheit)

    converts degrees fahrenheit to degrees celsius using this formula: C = (F - 32.0) * (5.0/9.0)
def celsiusToFahrenheit(celsius)

    converts degrees celsius to degrees fahrenheit using this formula: F = (9.0/5.0) * C + 32.0

Hints

    I have placed the snippets of code talked about in the Module video for this assignment in your repo in the snippets folder.

    All caculated output should be rounded and displayed with one decimal point.

    Use try/except to trap errors when prompting the user or converting the incoming string to a number

    Always restart from the main menu when the user enters anything invalid

    Always restart from the main menu after calculating degrees

    Your script should expect the user to hit ENTER after each entry

    Exit immediately when the user enters 3 from the main menu

    Use whitespace and indenting to make your script readable

    Add comments to your script to document your logic

    Run cucumber to check your progress

    Because temp is interactive, the first thing you should implement and test is typing 3 to exit. The cucumber scripts rely on this feature and it must work.

Clone your private repo on github.com

In the assignment module in Canvas, find the link to the Canvas page entitled "Clone your Lab 4 Repo", click on it and follow the instructions.
Copy your private repo down to your Linux system

 git clone https://github.com/cowancs3030<SEMESTER>/lab4-YOURGITHUBUSERNAME

 cd lab4-YOURGITHUBUSERNAME

Write and test temp

Fire up your favorite text editor, and begin with your header:

#!/usr/bin/python3
# (Your name)
# Lab 4 - Temp
# CS 3030 - Scripting Languages

(Add your amazing, perfect code here)

Run your ./temp script manually and make sure the first option you implement is option 3, which should terminate your script.

If your temp script hangs when you run it, and you have to close and reopen your terminal session, it is possible that your script will continue to run in the background. It will then slowly consuming all available disk space. When this happens, your Linux system crashes. If at any time you suspect this might be the case, execute the ps command to display all of your running processes:

ps

You should get something that looks like this:
ps

The 5 digit numbers on the left are process IDs (pids). If you see any other processes than the ones in the above example, issue the kill command to terminate each process, substituting the pid number for PID (don’t kill the bash process or you will be logged out).

kill PID

	The cucumber files for this lab implements a random number generator for the °C and °F values. To ensure your program always produces the correct output, test your program many, many times with various input, MANUALLY. Then run cucumber a few times.

cucumber

Submit your assignment code for grading
	Remember, you must push your script in your private repo to github.com to receive any points, for all assignments in this course.

git add temp
git commit -m"COMMIT MESSAGE"
git push origin master

Files created for this lab

    temp

Grading

Here is how you earn points for this assignment:
FEATURES 	POINTS

Must-Have Features

Script is named correctly and found in its proper place in your repo
	

5

Script is executable
	

5

Required Features

Script prints “Welcome to the CS 3030 Temperature Conversion Program”
	

5

Script prints the Main Menu
	

5

Script correctly converts degrees Fahrenheit to degrees Celsius with 1 decimal place with option 1
	

10

Script correctly converts degrees Celsius to degrees Fahrenheit with 1 decimal place with option 2
	

10

Script exits with option 3
	

10

Script uses function fahrenheitToCelsius()
	

10

Script uses function celsiusToFahrenheit()
	

10

Script recovers from non-numeric entry at main menu
	

10

Script recovers from non-numeric entry when prompting for degrees Fahrenheit
	

10

Script recovers from non-numeric entry when prompting for degrees Celsius
	

10

Grand Total
	

100

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
