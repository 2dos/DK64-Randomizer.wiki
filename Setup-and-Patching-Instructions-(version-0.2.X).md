## Prerequisites

In order to run the DK64 Randomizer program and patch your DK64 ROM, you must have Python (version 3.6 or later) installed on your computer.

[Click here](https://www.python.org/downloads/) to go to the Python download page.


## Setup

Once Python is installed, you can download the program from the [main code page](https://github.com/2dos/DK64-Randomizer) on GitHub, click the green "Code" button and then download the ZIP (or open one of the other listed methods if preferred). 

Before running the script, install **Pip** with Python. 

1. Open a CMD window.
2. Copy `pip --version` into the window and hit enter.
 - If it says **pip X.X.X** (X being a version number), go to step 3.
 - If you get an unknown command error, install Pip by typing the following:

   `curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py`

   `python3 get-pip.py`
3. Set the CMD folder to the DK64 Randomizer folder by typing `cd "directory"`
 - Example: `cd "C:\Users\2dos\Programs\DK64 Level Progression Randomizer\dk64-randomizer"`
4. Copy `pip install -r requirements.txt` into the window and hit enter. If you set it to the correct folder, it will install the rest of the requirements needed to run the program.
5. Either double click "GUI.py" or enter `python3 gui.py` into the CMD window to open the program.


## Using the Randomizer Script

The script currently has two tabs with various options to select from. Hover over the options for a description on what each one does. Once you are satisfied with the selected options, upload your DK64 ROM (can take Z64, N64 or V64 file types) and click "Generate Game" at the bottom of the window. A popup window will appear with a progress bar indicating that it's patching. Do not close the program until the popup window says it has completed the patching process. 

Either one or two files will generate: a Z64 file and a text file containing the spoiler log (if you selected the option to generate a log). They will also have the seed number appended to the end of the file name.  Nothing more needs to be done to the Z64 file, just run it with your preferred method of playing N64 games and enjoy!