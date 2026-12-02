# Lab 1 - Forking the project

This lab will go over how to fork a repository on GitHub, so that you can have your own copy of the labs, allowing you to store any work on GitHub.

## 1. Forking the project

To make a fork of the project that is tied to your personal GitHub account, first click on the 'Fork' button on the main page of the repository on GitHub.

![An image showing the fork button](Tutorial/Image/Fork/0.webp)

If you do not have a GitHub account, now would be a good time to go through the process of creating one.

On the screen that appears, feel free to set a new repository name and description if you wish, and then click 'Create fork'.

![An image showing the fork button part two](Tutorial/Image/Fork/1.webp)

## 2. Downloading the workshop

To download the forked project from GitHub, first select `Code`, and then the two squares next to the URL, as shown below.

![An image showing GitHub's download prompt.](Tutorial/Image/Download/0.webp)

Now open a file explorer window and navigate to `C:\Users\XXXXXX\workspace`, where `XXXXXX` is your six digit User ID.

Unlike your documents, downloads, etc folders, this folder exists locally on the machine you are currently working on, with the contents of it being deleted after around three days.

When in that directory, open a new command prompt window by clicking in the address bar of file explorer and typing `cmd`. Alternatively, open a command prompt by searching `cmd` in the start menu and using `cd C:\Users\XXXXXX\workspace` to move to your workspace folder.

Now that you have a command prompt window open in your workspace folder, use `git clone [repository URL]` to download the repository to your machine.

### 1.1. If you do not know your User ID

If you do not know your User ID, you can find it out by visiting [this](https://evision.hull.ac.uk/) website, logging in with your student email and then selecting `my Details` from the leftmost menu.

![An image showing the leftmost menu on evision](Tutorial/Image/Download/1.webp)

On the page that shows up, your User ID will be shown in the field titled `User ID`, an example is shown below:

![An image showing an example student's information](Tutorial/Image/Download/2.webp)

## 3. Opening the project

To then open the project, first start by opening the Unity Hub, which can be found via searching for it within the start menu.

Once open, you should be greeted by a screen similar to this one:

![An image showing the Unity Hub with no projects](Tutorial/Image/OpenProject/0.webp)

From here either select `Import projects` or `Add` &rarr; `Add project from disk`.

![An image showing the file to select](Tutorial/Image/OpenProject/2.webp)

In the file select prompt that shows up, navigate to your workspace folder, then enter the folder matching the name of the forked repository and then select `ShaderLab`.

![An imge showing the Unity Hub with one project](Tutorial/Image/OpenProject/1.webp)

The Unity Hub should now show the project, from which the project can be clicked on to begin opening it in Unity.

**NOTE:** Sometimes when opening the project, Unity will not open the last opened scene. Check to make sure that the scene name within the hierarchy says `SampleScene` and not something like `Untitled`.

You are now ready to proceed to the [next lab](../2_UnlitColour/lab.md).
