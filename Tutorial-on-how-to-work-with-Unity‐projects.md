Welcome to a tutorial on working with Unity projects on Hyperskill!

### ! Testing on **MacOS is not supported** yet !

# Table of contents

- [Table of contents](#table-of-contents)
- [Software installation](#software-installation)
  - [Git](#git)
  - [Unity](#unity)
  - [Rider](#rider)
  - [Connecting Unity and Rider](#connecting-unity-and-rider)
  - [(Linux Only) xdotool](#linux-only-xdotool)
- [Getting started](#getting-started)
  - [Add a project](#add-a-project)
  - [Environment](#environment)
  - [Working with a project](#working-with-a-project)

# Software installation

## Git

Installing **Git** (minimum version 2.14.0) for working on Unity projects is mandatory because the test libraries are not included in the project template, but are imported from git-repositories.

1. Go to the official [Git](https://git-scm.com/downloads) website and locate the download page. Choose the appropriate installer for your operating system.
  
2. Once the Git installer is downloaded, locate the file and run it. The installer will guide you through the installation process.
  
3. **(Windows Only)** The Git installer will ask you to choose how Git should be integrated into your system. It's necessary to select the default option, which adds Git to your system's *PATH* variable, enabling you to use Git from the command line.
  
4. Wait for the installation process to complete.
  
5. Once the installation is finished, verify if Git is installed correctly by opening a terminal or command prompt and typing the `git --version` command. If Git is installed properly, it will display the version number. This confirms that Git is successfully installed on your system.
  

## Unity

Visit the [Unity](https://unity.com/download) website and download the Unity Hub installer for your operating system. Unity Hub is a management tool that allows you to download and manage different versions of Unity. It also provides access to various Unity services and tools. Once the Unity Hub installer is downloaded, run the installer and follow the on-screen instructions to install Unity Hub on your computer. After installation, launch Unity Hub.

Sign it or create a Unity ID, that is necessary to use Unity.

Next, in Unity Hub, navigate to the **Installs** tab. Click on the **Install Editor** button to install a new Unity version. You'll see a list of available Unity versions. Choose the version you want to install that is higher than **2020.3.10f1** and click **Install->Continue**. Unity Hub will download and install the selected Unity version and components.

Once the installation is complete, you can launch Unity by going to the **Projects** tab in Unity Hub.

## Rider

Go to the [JetBrains Rider](https://www.jetbrains.com/rider/) website and download the installer for your operating system. Once the Rider installer is downloaded, locate the file and run it. The installer will guide you through the installation process.

If you have a license, enter your JetBrains account credentials to activate it. If you don't have a license, you can choose to evaluate Rider for a limited period.

Once the installation is complete, you can launch Rider.

## Connecting Unity and Rider

Installing both Unity and Rider and connecting them is a great combination for game development. Here is a step-by-step fuide to help you connect them:

### Install Unity Plugin in Rider

1. In Rider, go to **File->Settings** to open the settings window.
  
2. In the left-hand sidebar of the settings window, navigate to **Plugins**.
  
3. Search for **Unity Support** and install the plugin from JetBrains.
  
4. After the installation, restart Rider for the changes to take effect.
  

### Connect Unity with Rider

To connect Unity with Rider, you need to configure Unity to use Rider as the default script editor.

1. In any Unity project, go to **Window->Package Manager** to open the package manager window.
  
2. In the top sidebar switch **Packages: In Project** option to **Packages: Unity Registry**.
  
3. Click on the **All** tab to view all the packages that can be installed.
  
4. Search for **JetBrains Rider Editor** package and make sure you've installed it.
  
5. Close the **Package Manager** window and go to **Edit->Preferences**.
  
6. In the preferences window, navigate to **External Tools** tab
  
7. Under the **External Script Editor** dropdown, select **Rider** as the preferred script editor.
  
8. Restart the Unity Editor for the changes to take effect.
  

## (Linux Only) xdotool

Installing **xdotool** for working on Unity projects on Linux is mandatory as it is used to perform virtual input. The method of installing xdotool depends on your operating system. Open a terminal and run the following commands to install **xdotool** for:

- Ubuntu and Debian-based systems:
  

```
sudo apt-get update
sudo apt-get install xdotool
```

- Fedora and CentOS systems:

```
sudo dnf install xdotool
```

- Arch Linux and Arch-based systems:

```
sudo pacman -Sy xdotool
```

Once the installation is complete, verify if xdotool is installed properly. Open a terminal and run the following command:

```
xdotool --version
```

If xdotool is installed correctly, it will display the version number. This confirms that xdotool is successfully installed on your system.

# Getting started

## Add a project

To start working on a project follow this step-by-step instruction on how to open it:

1. Download and unzip the archive from the description of the first stage in a project.
  
2. Open Unity Hub and in the **Projects** tab click the Open(Add) button.
  
3. In the file dialog, open the folder with unzipped template and select the folder, that exactly replicates the project name.
  
4. Click **Open**.
  
5. Once the project is up and running you can get to work on it.
  

### Frequent problems with starting a project

You may encounter different problems when running the template.

- **Project failed to open** ("This project is not valid")
  
  ![1](https://github.com/hyperskill/tamago/assets/48078801/3ae06040-a8a5-4a08-b8ce-e20f799c4783)

  This error might occur if you choose an incorrect path to the project folder. Make sure that you've opened the folder, that exactly replicates the project name.
  
- **Missing Editor Version** ("To open your project install Editor version...")
  
  ![2](https://github.com/hyperskill/tamago/assets/48078801/bf0031e4-01a0-46ee-8d6d-074b9a3e6251)
  
  There is no need to install the exact Unity Editor version with which the template is created unless otherwise stated in the project description. Choose your installed version from the list below that is higher than 2020.3.10f1 and click **Open with ...** button. In further windows agree with the wish to change the version of the project.
  
- **Unity Package Manager Editor** ("An error occured while resolving packages: ... No 'git' executable was found")
  
  ![3](https://github.com/hyperskill/tamago/assets/48078801/ef591105-71b9-4ca1-8a62-dfd1b616855a)
  
  This error might occur if **Git** was not installed correctly. Go back to Git installation guide and make sure that you've followed it correctly and verified Git installation. After that restart the **Unity Editor** and **Unity Hub** for the changes to take effect.

## Environment

First time you'll open a project you might see in console window the *"Rebuilding Library because the asset database could not be found"* message. It's totally normal.

The default layout of Unity interface looks like this:

![4](https://github.com/hyperskill/tamago/assets/48078801/08d20308-63f9-4f22-b2ec-526c66e9586c)

It consists of several panels and windows that allow you to navigate and work on your Unity projects:

- Scene View: This is the primary workspace where you design and build your game scenes.
  
- Game View: The Game View displays a real-time preview of your game as it would appear to players.
  
- Hierarchy: The Hierarchy window displays a hierarchical list of all the objects in your scene. It provides a structure of your game's scene.
  
- Project: The Project window displays the files and assets in your Unity project. There already might be some of them depending on a project.
  
- Inspector: The Inspector window provides detailed information and properties of the currently selected object in the scene or the Project window.
  
- Console: The Console window displays log messages, warnings, and errors generated by your game or Unity itself.
  
---

**ForStages** folder might have useful assets (sprites, sounds etc.) that can be used in your project. **Scenes** folder contains scenes assets and is default for each project.

Notice, that by default the opened scene is **"Untitled"** and has no asset until you save it. Depending on the project, scenes will probably need a different names like **"App"** or **"Game"**. Another important thing for the testing process is that you'll need to add used scenes to a **build settings**. Here is an example of tests' feedback that indicates this:

![5](https://github.com/hyperskill/tamago/assets/48078801/a7e2a8af-bcde-43c9-8c89-01ee403b8064)

To add a scene to the build settings use the menu **File->Build Settings**. Click the **Add Open Scenes** button or drag the scene asset from Project window to **Scenes In Build** field:

![6](https://github.com/hyperskill/tamago/assets/48078801/3efb9906-adf0-4788-b6df-b8945c4ec5c2)

## Working with a project

To get started with a project, first action you need to perform is to attach an additional **"Check"** window to the interface. Use the menu **Window->Check** to open it and attach it anywhere. It contains three important elements:

- **"Check" button:** When you think you're ready with your solution for a stage, click this button and test execution will start.
  
- **"Stage" slider:** Use it to switch between stages. When a new stage is completed, you can switch the project to the next one.
  
- **"Result" text field:** Here you will get feedback after the tests are finished: The code to pass the stage if the solution is correct or information on what should be fixed.

| All tests passed | Failed in test #N |
| --- | --- |
| ![7](https://github.com/hyperskill/tamago/assets/48078801/b3c9a02a-69a7-4af9-8580-06d45b0759ff) | ![8](https://github.com/hyperskill/tamago/assets/48078801/7d205fcf-cccf-42d2-9bd9-7b36437f4063) |

Worth noting that the following requirements should be satisfied when submitting the code to Hyperskill:

- The generated code should be submitted within 5 minutes. Do not delay submitting the unique code; it may expire.
  
- The code should be submitted for the same stage, the testing was performed.

It is recommended to playtest your game before clicking the **"Check"** button.

### Virtual Input

While checking your solution, the tests for the stage are "playing" your game and all the input (mouse/keyboard) is performed by virtual devices. Because of that, **use your main monitor** and **do not interact with any input devices**, and do not focus on other applications while tests are running. Otherwise, you could disrupt the correct execution of the tests.