
Note: **If you struggle with installing using [Python](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/Compiling#using-python), you might find [GitHub Actions](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/Compiling#using-github-actions) easier**

***

# Using Python

**Before proceeding, you must install [Python](https://www.python.org/downloads/)**

Download the [LEB-ModTools source code](https://github.com/Legacy-Edition-Minigames/ModTools)
* *Click on [`⤓ Code`](https://github.com/Legacy-Edition-Minigames/ModTools/archive/refs/heads/main.zip) at the top and download as zip.*

Copy the `LEB-ModCompiler.py` file to your mod repository

Run the `LEB-ModCompiler.py` program, if done successfully a new file should of been generated

A new folder should be created named `output`, your compiled mod should be in there
* If the output file is a `.lebmod` file, you have successfully completed the steps!

# Using GitHub Actions

**Before proceeding, you must [create a GitHub account](https://github.com/signup)**

Go to the [Mod Template](https://github.com/Legacy-Edition-Minigames/Example-LEM-Mod) and select `Use this template`

Use your preferred method of interacting with git
* *If you don't know what i'm talking about, install [GitHub Desktop](https://desktop.github.com/)*

Clone your repository you made from the template to your pc using git
* If you're on GitHub Desktop, click the dropdown at the left and select `Add`

Open the repository in your file manager, delete the `src` folder in the GitHub repo and copy the `src` folder from the repository you set up earlier into the GitHub repo
* *To open the repo in your file manager on GitHub Desktop, go to `Repository` -> `Show in your File Manager`*

Create a commit and push it

Open the repository's page on GitHub's website

Click on the `Actions` tab

![image](https://user-images.githubusercontent.com/65347035/194661723-0389d008-7de1-4ece-9bd2-2a1aacbb004a.png)

Click on the latest commit, and click on the `Artifacts` file

Extract the `Artifacts.zip` file, and your `.lebmod` file should be there!

***

From this point, you may either install the lebmod to a LEB-ToolBox instance, or [submit it to be added to the public server](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/Submitting-a-mod-to-the-public-server)
