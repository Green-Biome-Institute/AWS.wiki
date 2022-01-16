[Back to Section 8: Basics of Bash Scripting](https://github.com/Green-Biome-Institute/AWS/wiki/Section-8:-The-Basics-of-Bash-Scripting)

[Go back to tutorial overview](https://github.com/Green-Biome-Institute/AWS/wiki/The-Command-Line-Tutorial-(For-Scientists!))

## Conclusion

You've finished the Command Line Training Module for Scientists! Nice work! Let's see if you can answer all of the review questions without going back to the wiki pages related to them... This time the questions don't have the answers immediately underneath. They are at the bottom of this page, so refrain from scrolling down to test yourself. Copy and paste the questions into a text document (like word) and try answering them!


## Questions

1. How does the CLI compare to the graphical user interface of your computer? 

2. Why is the CLI a practical and important skill? 

3. How can the command line make your experiments more efficient? 

4. How do you review past commands?

5. When you log onto an EC2 instance within your CLI window, do your commands get sent to your own computer or a virtual computer in the AWS cloud?

6. What is the command line prompt?

7. Can you access the internet via the command line?

8. What is your current working directory?

9. How do you find out what your current working directory?

10. How do you list the contents of your directory?

11. How do you change directories to a subdirectory named "example-dir"?

12. How do you move back to your home directory?

13. What are directories?

14. What is a subdirectory vs a parent directory?

15. What are text and data files used for?

16. What is an executable?

17. How can you find out more information about a given command?

18. What is a command option?

19. What command can you use to gain administrator privileges on the CLI session?

20. What is a variable?

21. What is the path of a directory?

22. What command is useful for when we are a bit lost and don't know where we are on the computer?

23. What command do you use to create a new directory?

24. What command do you use to create empty text or data files?

25. How do you move files to different locations?

26. How can you get the path of a location that you want to move a file into?

27. How do you edit files?

28. How do you read files into the CLI window?

29. How do you copy files?

30. How do you delete files?

31. What command displays the amount of free storage space in our EC2 instance?

32. What is a block device similar with your own computer to in the context of an EC2 instance?

33. What command lists the block devices?

34. What command shows us a real-time view of the softwares that our EC2 instance is currently running?

35. What command shows us the number of newlines, words, and bytes in a specific file (or multiple files!)?

36. What command searches for patterns within files or directories?

37. What command takes the output of one command and allows you to use it as the input of a second command?

38. What command can search for and change a pattern inside of a file?

39. What are commands that you can use for downloading software packages?

40. Which commands download files from web servers?

41. What command would you use to uncompress a `.tar` or `.tar.gz` file?

42. What command would you use to uncompress a `.gz` file?

43. What command would you use to uncompress a `.zip` file?

44. What commands can you use to download python packages?

45. How do you download a Github repository to your current working directory?

46. Which character is symbolic of "all files" (for instance, "list all files in the current directory", or "list all files that end with ".txt")?

47. Which character redirects the the output of a command into a new file and overwrites any other file that might already exist with the name you gave it?

48. Which character redirects the the output of a command into a new file and but, instead of overwriting another file, appends that output to the end of the file instead?

49. Which command allows for you to create a secure connection to another computer host (like an EC2 instance)?

50. What is a private keypair used for?

51. Which command would you use to copy a file from your computer to another computer?

52. What information besides the keypair is required to log into another computer system with SSH? What extra information do you need for using SCP?

53. What happens when you use the command `(Control + C)` when a program is running?

54. What command would you use to create a virtual terminal for running programs on behind the scenes on your EC2 instance?

55. What do you press to log out of a `tmux` virtual terminal?

56. Which `tmux` options do you use to reattach to a virtual terminal?

57. What are 2 tools you can use for finding software that is relevant to doing analysis that you are interested in?

58. Where should you look to find out how to download and install a third party software? 

59. Where can you find out more information about how to use the software? What command or option is useful for doing this?

60. What information should you include when you ask a question on an online forum (or any time you ask a question for that matter!)?

61. What is Bash?

62. What is a bash script?

63. What is a variable?

64. What is a `for` loop?

65. If you try to operate a script and it tells you you don't have the correct permissions, what command can you use to change the permissions of the file so that you can execute it?

66. Is scripting / programming something that you are capable of learning?

_**Of course!! All it takes is practice.**_ (I thought I'd just give you the answer to this one)


***

***


## Answers


1. _You can do many of the same things on the command line as you can with your mouse. You can open and navigate around folders, create and edit files, and use programs._

2. _It is an important skill for many fields of science that require analyzing large datasets, for have a larger set of tools to analyze data with because many programs don't have GUIs, and for furthering your career as a scientist._

3. _You can set up multiple data analyses to run one after another to change variables in between runs, meaning that you don't have to manually do that yourself and free up your own time._

4. _You press the up arrow._

5. _They get sent to a computer in the cloud! Your personal computer will not receive any of the commands you send it!_

6. _It is the area for you to enter text and commands that will be sent to the computer. The prompt contains text that holds information regarding the user who is logged into the computer, the name of the computer (the host), the current working directory (where you **are** on the computer, and the type of user you are._

7. _Yes!_

8. _It is the location on your computer that your CLI session currently resides and decides what files and directories you have immediate access to._

9. _You use the command `pwd`._

10. _You use the command `ls`._

11. _You use the command `cd` with the folder named after it: `cd example-dir`._

12. _You use the command `cd` or `cd ~`_

13. _They are like folder and they store other files or more directories._

14. _A subdirectory is inside of a parent directory._

15. _Text and data files hold information! They can have a variety of different filetypes, like excel files (.xls), comma-separated values (.csv), or the text-based format for storing both a biological sequence and its corresponding quality scores (.fastq), etc._

16. _An executable is a file whose contents holds instructions for the computer to follow. Can be thought of as a "program"._

17. _Use the manual! To read the manual, use the command `man [command-name]`, example for `ls`: `man ls`. You can also sometimes use the option `--help` after the command, ex: `[command] --help`_

18. _A command option is a feature for customizing a command. Sometimes commands can be run in different ways (like using ls to list in different ways) or the options are used to input datafiles._

19. _The command `sudo` is used for gaining administrator privileges, but is dangerous to use because you can potentially overwrite important files!_

20. _A variable is a storage container for information._

21. _A directories path is the series of directories that lead the computer to that directory. For example, in `dir1/dir2/dir3/dir4/file.txt.`, the path to the file `file.txt` is `dir1/dir2/dir3/dir4/`._

22. _The command `pwd` is useful for finding out what our current working directory is._

23. _You can use the `mkdir [directory-name]` command to build new directories._

24. _You can use the `touch [filename]` command to create empty text or data files_

25. _You use the `mv` command to move files or directories to different locations._

26. _You can either use `/..` to signify that you want to move the file into the parent directory, or you can navigate into the directory you want to move the file into and use `pwd` to find its path. Then you put a ~ at the beginning of the path because that will tell the computer that it should look for that path within the home directory._

27. _To edit files you can open them in the Nano editor by using the command `nano [filename]`._

28. _You use the command `cat [filename]` to read a file._

29. _You use the command `cp [filename1] [filename2]` copy `filename1 `into a new file with the name `filename2`._

30. _You use the command `rm [filename]` to delete files_

31. _`df -h`!_

32. _It is like an external hard drive, that when mounted (attached) onto the computer, adds storage space that you can save files to._

33. _`lsblk`_

34. _`top`_

35. _`wc`_

36. _`grep`_

37. _The pipe command `|`._

38. _`sed`_

39. _`apt`, `yum`, `dpkg`. For using `apt` the syntax is: `sudo apt install [package-name]`_

40. _`wget` and `curl`_

41. _`tar`_

42. _`gunzip`_

43. _`unzip`_

44. _`pip` and `conda` (but you can only use `conda` if the program Anaconda is installed, for our EC2 instances, you can use `conda` instead of `pip`!)_

45. _`git clone [desired-repository-url]`_

46. _`*`_

47. _`>`_

48. _`>>`_

49. _To use the Secure Shell Protocol, SSH, you use the command `ssh`._

50. _It acts like a password and is necessary to get permission to use SSH to log into another computer._

51. _To use the Secure Copy Protocol, SCP, you use the command `scp`._

52. _You need to have the username you will log into the other computer system with and the hostname of the computer. For SCP, you also need to have the path to the location you want to copy your file to or the path and the filename that you want to copy to your own computer._

53. _It force quits the program and send you back to the command prompt!_

54. _`tmux` or `screen`_

55. You press and release `(Command + B)` together and then press `D` 

56. `attach-session` to tell tmux you want to attach to a currently running virtual terminal and `-t [virtual-terminal-name` to tell tmux the name of that virtual termianl you want to attach to.

57. _Both a literature search and Google are good options for finding the names and use cases of analysis softwares._

58. _Look at the documentation pages for the software. This is usually in the Github repository or on the university / academic lab's website._

59. _Look at the documentation, README, or manual pages (these are all effectively synonymous). Use the command `man [software-package]` or the `--help` option after you have installed the software._

60. _Be sure to include:_
  _The question you are asking in as clear terms as you can word it,_
  _How you have already tried to answer the question, meaning other questions you have asked, webpages or sources you have looked at, and attempts at solving the problem you have already tried._

61. _Bash is the program that receives the commands you enter in the Command Line Interface window, looks for the instructions to operate those commands on the computer, and then executes those instructions._

62. _A bash script is a collection of instructions that Bash follows one after another. This is done to automate tasks instead of having to manually enter them yourself._

63. _A variable is a container used to temporarily store information. It can change when it is assigned another value (numbers or text)._

64. _A `for` loop is a set of instructions for the computer to follow until a condition is met. When the computer enters a for loop, it is given conditions (like "until the variable `i` is equal to 100, with `i` starting at 0, and `i` increasing by 1 every loop) that tell it when (if ever) to leave the `for` loop. For as long as it is inside of the for loop, it follow the instructions inside of it._

65. _`chmod +x [filename]`_





[Go back to tutorial overview](https://github.com/Green-Biome-Institute/AWS/wiki/The-Command-Line-Tutorial-(For-Scientists!))
