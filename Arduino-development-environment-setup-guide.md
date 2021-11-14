# Arduino development environment setup
This will help you to get your arduino environment setup so you can seamlessly work on the project :)
### 1) Download the Arduino IDE
---
We'll use this to flash the board with our code, but we won't use it to write the code\
[Arduino Downloads Page](https://www.arduino.cc/en/software)
    
### 2) You need to turn on "Use external editor":
---
This will make writing the code much easier
1. Open the File tab and select preferences.
2. About two thirds down the page there's a checkbox for "Use external editor", click it
3. Click "ok" and exit preferences

### 3) Import the ESP32 board files:
---
This is necessary to actually upload to the ESP32
1. Click the File tab and click preferences.
2. In the "Additional Boards Manager URL, enter the following URL"
   [ESP32 Boards](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json)
3. Click Ok and exit the menu.
4. Click the Tools tab and hover over the board select flyout
5. At the very top, click the "Boards Manager"
(Once you open that, it will likely load for a little bit)
6. You then need to search "esp32" and find "esp32 by Espressif Systems"
7. Select the newest version and click install
8. When that finishes you can click close
9. Go back to the boards flyout under Tools and select "DOIT ESP32 DEVKIT V1"
10. Select upload speed of 921600
11. Select flash frequency of 80MHz
12. Select the correct port after plugging in the esp32, then you can upload a sketch!
    
> Helpful arduino keyboard shortcuts:\
> `CTRL+R` to compile\
> `CTRL+U` to upload\
> `CTRL+SHIFT+M` to open the serial monitor\

### 4) Download VSCode if you don't already have it
---
You could use any editor, but VSCode is used in industry so it's recommended\
[VSCode Downloads Page](https://code.visualstudio.com/download)

We'll use it since it has GitHub support and is way better than coding in the arduino IDE. We'll need to run the IDE and VSCode at the same time to upload programs, but fortunately neither program takes up hardly any resources.
We'll just use this as an editor, so set it up however you want your coding environment.

### 5) Download Git 
---
We'll use this as our source control to keep track of file history and document the whole process.
Simply download and install this on your computer.\
[Git Downloads Page](https://git-scm.com/downloads)

### 6) Get the project from GitHub:
---
Our most recent code will live on GitHub\
[Knightro's Gambit GitHub](https://github.com/ucfai/team-knightros-gambit)
1. We need to clone the project, so open your git bash shell
2. Navigate to a folder where you want the project to exist in the shell
3. Run `git clone https://github.com/ucfai/team-knightros-gambit.git`
4. Now you have the most recent version of the project!
> Note: You can get the URL for the git file from the green button on the home page, but I have it here for simplicity's sake.

### 7) In VSCode, open the folder
---
Under the file tab, click the "open folder" button and select the firmware folder in the project folder you just made with git clone.
Now VSCode will recognize the project as a git project and can treat it that way.

For now, all you need to worry about is running `git pull` in the project directory to get the most recent version of the code. I recommend doing this before you start working on the project after a bit, just to make sure you have the most recent code and so we don't have to clean up merge conflicts.

Also, if VSCode suggests the arduino plugin for .ino files, dismiss that. We want the arduino IDE to manage uploads.

> **NOTE: The hardware team is only working out of the firmware sub-directory, please do NOT change anything outside of that folder**

_Written by: Lucas Saber (10/19/21)_