A standard Windows back-end developer setup will contain the following components:

- Git
- Python 3.7.4
- Pycharm IDE

### Installing Git

Download the Git for Windows executable [here](https://gitforwindows.org/), and run it. The defaults should suffice, so just install as you would any Windows program. Once its complete, open up a Windows terminal (type `command prompt` into your search bar on the bottom of your screen, and open `Command Prompt`). Once the prompt is open, type `git`. You should see something similar to the following:

![Properly installed Git](https://i.imgur.com/lA5scIG.png)

If you get a message about git not being an executable on your system, you may need to restart your system before your command prompt recognizes Git as an installed program.

### Installing Python

Download the Python for Windows 64bit executable [here](https://www.python.org/ftp/python/3.7.3/python-3.7.3-amd64.exe)

As with Git, go ahead and open the downloaded installer. You will be presented with a couple of options:

![The first step of the Python installer](https://i.imgur.com/d8sLYgD.png)

We're going to customize a few things with our install. Before we do anything else though, be sure and check the box at the bottom of the installer window that reads `Add Python 3.7 to PATH`. If you missed this, go back in the installer and check it before moving forward.

Next, select `Customize Installation`.

On the following screen, leave everything checked, and move forward:

![Install options](https://i.imgur.com/ag2sxnP.png)

On the next screen, be sure and check `Add Python to Environment Variables`, alongside the defaults.

![](https://i.imgur.com/n9ACTzy.png)

Finally, hit `Install`.

After the installer is done, you'll be presented with one more choice:

![](https://i.imgur.com/mdL9288.png)

Go ahead and click the `Disable path length limit` button. This will prompt you for admin privileges, so grant them. This option will make sure python is properly registered to your path.

Finally, hit close, and we're done.

As we did with Git, we're going to verify that python was properly installed. Go ahead and open a command prompt window, and type `python`.

You should see the following:

![](https://i.imgur.com/OcFJauB.png)

(if you get an error instead, restart your machine and try again).

Python is now fully installed on your machine. You type `exit()` to exit the python REPL and return to your command prompt.

### Installing Pycharm

Pycharm is a free, Python, specific IDE (integrated development environment) that we'll be using to assist in writing python code.

You can download and install Pycharm Community Edition from [here](https://www.jetbrains.com/pycharm/download/#section=windows)

We'll go into creating virtual environments in a different article.





