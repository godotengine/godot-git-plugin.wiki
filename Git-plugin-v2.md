# Prerequisites
* Install Git from https://www.git-scm.com/
* Configure your username and email in Git

```shell
$ git config --global user.name "your name"
$ git config --global user.email your@email.com
```

# Installation

You can install this plugin from the Godot Asset Library [here](https://godotengine.org/asset-library/asset/1061) or you can use the manual process mentioned below.

1. [Download the latest release](https://github.com/godotengine/godot-git-plugin/releases).

2. Windows users should ensure they have [the VC 2019 redistributable runtime](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads) installed.

3. MacOS users may need to perform a one-time workaround as described [here](https://github.com/godotengine/godot-git-plugin/issues/58#issuecomment-793451881) to be able to load the plugin in Godot.

4. Extract the .zip contents under the `res://addons/` directory of your Godot project. Please ensure that the plugin does not get extracted inside `res://addons/godot-git-plugin-vx.x.x/godot-git-plugin`, the plugin requires itself to be kept at `res://addons/godot-git-plugin`. 

5. Open your project using the Godot Project manager.

# Usage
When the project loads up, you are greeted with the Godot editor that you know and love. However, you now have the option to set up a VCS plugin from the editor.

1. Open `Project` > `Version Control`. Select `Set Up Version Control`.

![](https://user-images.githubusercontent.com/31801364/149372009-d4411459-76e1-452d-8a4e-15f921d29b92.png)

2. A popup will ask you which VCS plugin would you like to use. In our case we are using Git, so select `GitAPI` from the drop-down menu. Then click `Initialize`, and optionally enter your remote details to use the network features of this plugin, and then click `Apply`. The `.gitignore` and `.gitattributes` files that this plugin will automatically create are picked up from [here](https://github.com/github/gitignore/blob/main/Godot.gitignore).

![](https://user-images.githubusercontent.com/31801364/149372337-1463f71f-3a10-47e2-a205-473622de36b3.png)

_If you are not able to see a `GitAPI` option then check if you copied the correct folder to `res://addons/` according to the installation instructions._

# Features
Git plugin provides the Godot editor with the backend hooks to:

* View diffs for files and commits in Git. Both unified and split views are supported by the Godot editor.

![](https://user-images.githubusercontent.com/31801364/149373046-1ee64866-ff05-4684-a2d0-5f7ebce4883d.png)

![](https://user-images.githubusercontent.com/31801364/149373175-8bd246bd-6f51-4da3-8815-0a429c3f8d38.png)

* Stage and unstage files. Double click the file names to move them from the staged to the unstaged area or vice-versa.

![](https://user-images.githubusercontent.com/31801364/149372527-32e68b5a-e86c-4449-90f6-99bf74b3d52d.png)

* Commit changes to Git

![](https://user-images.githubusercontent.com/31801364/149372793-15be5c9d-3490-4a7e-93b5-93e6c26f94ca.png)

![](https://user-images.githubusercontent.com/31801364/149372878-657df600-0063-4d12-9f95-71e39da7fff4.png)

* Branches, use multiple remotes and push/pull/fetch new changes to a Git remote (e.g. a Github repository) with HTTPS or SSH transport. Performing network operations may freeze the editor till the network operation is complete, so you can watch the console logs to view their progress.

![](https://user-images.githubusercontent.com/31801364/149374561-6c07afe1-14f0-4010-bbe8-96f429e51a24.png)

![](https://user-images.githubusercontent.com/31801364/149373347-347c9f09-f998-4a4c-ad89-3ed968cdf7da.png)

![](https://user-images.githubusercontent.com/31801364/149373416-1d973f28-a11b-4a7a-82c6-02ea54be671f.png)

* Commit history along with author and other metadata

![](https://user-images.githubusercontent.com/31801364/149372878-657df600-0063-4d12-9f95-71e39da7fff4.png)

# FAQs

<details>
  <summary>Why isn't my remote password/SSH passphrase getting saved in the editor?</summary>
  
  Currently, the Godot Editor will not save your passwords locally on disk to avoid exposing your passwords to malicious parties. All other remote login settings will be retained.
</details>


<details>
  <summary>How to setup network features of this plugin?</summary>

  After initializing the plugin, enter the remote login settings and hit Apply. You may want to ensure that your SSH public/private key files are having the appropriate permissions for this plugin to be able to load them in.

  If you are using Github, HTTPS passwords will not work and they will need to be replaced with a Github PAT linked to your Github account. More information on creating a Github PAT is [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

  Open the Commit tab and create a new remote with the SSH endpoint to your Git remote. It should look like the image below.

  ![](https://user-images.githubusercontent.com/31801364/149619184-47c3cbb7-d0ad-4276-b17b-33996e912581.png)

  Note the `git@github.com:<organization>/<repository>.git` format in the remote URL.

  Now Godot should use your specified credentials while pushing new commits to this remote.

</details>
