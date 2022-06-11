# Features
Git plugin provides the Godot editor with the backend hooks to:
* View diffs for files already committed in Git
* Stage files to commit
* Commit files to Git

# Prerequisites
* Install Git from https://www.git-scm.com/
* Configure your username and email in Git

```shell
$ git config --global user.name "your name"
$ git config --global user.email your@email.com
```

# Installation

You can install this plugin from the Godot Asset Library [here](https://godotengine.org/asset-library/asset/1061) or you can use the manual process mentioned below.

1. [Download the latest v1.x release](https://github.com/godotengine/godot-git-plugin/releases).

2. Windows users should ensure they have [the VC 2019 redistributable runtime](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads) installed.

3. MacOS users may need to perform a one-time workaround as described [here](https://github.com/godotengine/godot-git-plugin/issues/58#issuecomment-793451881) to be able to load the plugin in Godot.

4. Extract the .zip contents under the `res://addons/` directory of your Godot project. Please ensure that the plugin does not get extracted inside `res://addons/godot-git-plugin-vx.x.x/godot-git-plugin`, the plugin requires itself to be kept at `res://addons/godot-git-plugin`. 

5. Open your project using the Godot Project manager.

# Usage
When the project loads up, you are greeted with the Godot editor that you know and love. However, you now have the option to set up a VCS plugin from the editor.

1. Open `Project` > `Version Control`. Select `Set Up Version Control`.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/008.png)

2. A popup will ask you which VCS plugin would you like to use. In our case we are using Git, so select `GitAPI` from the drop-down menu. Then click `Initialize` and close the popup. The `.gitignore` and `.gitattributes` files that this plugin will automatically create are picked up from [here](https://github.com/github/gitignore/blob/main/Godot.gitignore).

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/009.png)

_If you are not able to see a `GitAPI` option then check if you copied the correct folder to `res://addons/` according to the installation instructions._

3. Open the `Commit` tab that you may see alongside the `Inspector` and `Node` tabs. At first, you will see that every file in the project folder is counted as a new addition to the repository since we have started from a VCS-less project. If you already have Git running on your project then the plugin should be able to just use your existing repository. 

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/010.png)

* The `.gitignore` and `.gitattributes` are Git specific configuration files and creating them in the project folder is handled by the Git plugin, without any consultation from the Godot editor. You can edit them afterwards for a customized Git experience. If you are using an existing Git repository then the Git plugin will use your existing Git configuration files by default.

* To manually enforce a change in the project files, we have also provided a `Refresh` button that detects changes manually. If your file change is not showing up in the staging area, then consider checking `.gitignore` to see if your file has been ignored by Git in the first place. 

4. Stage the files that you would like to commit to in the next version by checking the required files and clicking `Stage Selected`. If you are working in a new Git repository then `Stage All` will stage all the files present in the staging area. 

5. After staging, the staging area will acknowledge the file changes with a green tick.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/011.png)

Alternatively, if you would like to not stage `default_env.tres` (for example) then you should be able to just uncheck `default_env.tres` and press `Stage Selected`. Thus, you may get a view similar to the one below.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/012.png)

This way, `default_env.tres` will not get committed in the next version.

6. Add a nice commit message and click `Commit Changes`.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/013.png)

You may also notice that the number of staged files is also reported. This is for your utility where you may like to confirm if you are committing the correct project files.

7. After clicking `Commit Changes` you can start working on the next version of your project!

8. When you are done, you can choose to shut down the VCS API with the selected plugin by selecting `Project` > `Version Control` > `Shut Down Version Control`. This will take away the VCS integration-related GUI and return you to the normal state of the editor without the VCS integration.

## Useful features

### Stage Status

At every Git index change, you are notified of the number of files in the stage, the number of files committed and any errors that you may like to fix before committing the next version in history.

### Diff Viewer

You would have also noticed the `Version Control` dock at the bottom of the Godot Editor.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/014.png)

While staging files to the next version, you can view the file changes in the diff viewer. Just click on the file name in the Staging Area and you will see the diff appear in the bottom Version Control dock. Git doesn't show a diff for new files, thus to test this you will have to commit a file first before making changes to it. 

For example, let's say we committed `new_script.gd` once, and then made some changes to it. After saving the changes, we shall see the following view.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/015.png)

Clicking the file name in the Staging Area will show us the following diff.

![](https://raw.githubusercontent.com/IronicallySerious/gsoc-godot-vcs-devlogs/master/images/016.png)

The diff area also has a manual refresh button on the top right of the Version Control panel to refresh the diff if you feel your changes have not been reflected in the diff shown.
