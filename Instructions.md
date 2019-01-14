# Getting started
## pyqt5-packer

Python script which generates the necessary files to run a QT user interface using python and corrects the output from pyqt5 tool so that it doesn't have errors. Optimised for the Raspberry Pi but works well on any linux system.

## Requisites
You will need to have installed **pyqt5** package and, obviously, **Python 3**. Note that you **will need** the qt5 run-time installed on your target machine in order for the output files to be run.

# Instructions
### Simple usage
The easiest way to use this script is just placing it into the working directory and not specifying any extra argument. Just place it there, and type "python3 pack.py". The output will be generated in a new directory called "build". Please note that the optional argument **--mainfile needs to be passed if you want the 'main.py' python file** (the one which you can execute and the QT interface will be displayed) to be generated as well.

### Advanced usage
You can set the working directory (where your QT project is, say 'qtproj') by passing a parameter like this: python3 pack.py --dir /home/user/qtproj

Open a terminal window, go to the location of pack.py and type 'python3 pack.py --help' for more details.