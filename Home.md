Welcome to the Pixel-ASCII_Animation_Web wiki!

# Table of Contents

- [Project Overview](#project-overview)
- [Development Environment](#development-environment)
- [Web Page Functions](#web-page-functions)
- [Function Implementation](#function-implementation)
- [Developer Team](#developer-team)


# Project Overview

This project is an innovative website, it allows users to upload video and convert it to character video format. The project uses advanced image processing technology, each video frame is analyzed and mapped to a specific A pattern composed of characters, created a unique character version of the video.

# Development Environment

The project uses Python 3.10 and depends on the following packages and plugins:  

Werkzeug: Provides WSGI utilities.  

Flask: Used to build the web framework.  

OpenCV: For image and video processing, supporting various versions.  

Numpy: Provides numerical computation functions.  

PIL: For image processing.  

FFmpeg: A plugin used to process and convert video files.


# Web Page Functions

**1.Guide page**:  

Serves as the website cover, guiding users to the homepage.

**2.Home page**:Includes a navigation bar and buttons  

"Me": Expands the left sidebar, displaying information about the production team and the project source code link.  

"Information": Expands the left sidebar, displaying project information, version information, references, and developer notes.  

"Contact Us": Pops up a window allowing users to send a message to the developer team.  

"Home Page": Returns to the homepage.

**3.Sample page**:  
Displays a large image provided by the developer, dividing it into three parts: original picture, character image, and pixel image. Users can adjust the proportions by dragging dividing lines.

**4.Upload page**:  
Provides a window to upload videos and a button to download them. Users can preview, pause, and play the video, and use the left and right keys to rewind or fast forward.

**5.History page**:  
Displays historical projects, including a cover, name, and modification time. Clicking on a project plays the video on the right side.

# Function Implementation
**app.py:** Uses the Flask framework to set up routing, render webpages, and call main.py.  

**main.py:** Initializes var.py and processes videos based on user requirements.  

**command.py:** Encapsulates functions to call FFmpeg commands.  

**function.py:** Encapsulates video processing algorithms and auxiliary functions.  

**var.py:** Records variables used in the project.  

**globals.py:** Initializes variables from var.py and provides functions to modify and call them.

# Developer Team
**Web Page Design:** Hailan.Sun, Jiheng.Hou, Jiaqi.Shen  

**Code Repository Management, Technical Documentation, and Calibration:** Siqi.Zhang  

**Flask Framework Construction:** Jiheng.Hou  

**Algorithm Implementation:** Zhuangsheng.Li, Chenxu.Zhu  

**Algorithm Function Writing and Encapsulation:** Zhuangsheng.Li  

