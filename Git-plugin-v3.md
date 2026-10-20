## Prerequisites

- Install Git from https://www.git-scm.com/
- Configure your username and email in Git:

```shell
git config --global user.name "Your Name"
git config --global user.email your.name@example.com
```

## Installation

You can install this plugin from the Godot Asset Library [here](https://godotengine.org/asset-library/asset/1581) or you can use the manual process mentioned below.

1. [Download the latest v3.x release](https://github.com/godotengine/godot-git-plugin/releases) (or [see below](#set-up-from-source) for installing from source).

2. Windows users should ensure they have [the Visual C++ redistributable runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version) installed.

3. MacOS users may need to perform a one-time workaround as described [here](https://github.com/godotengine/godot-git-plugin/issues/58#issuecomment-793451881) to be able to load the plugin in Godot.

4. Extract the .zip contents under the `res://addons/` directory of your Godot project. Please ensure that the plugin does not get extracted inside `res://addons/godot-git-plugin-vx.x.x/godot-git-plugin`, as the plugin requires itself to be kept at `res://addons/godot-git-plugin`. Downloading this plugin from the Asset Library will not require you to perform this step.

5. Open your project using the Godot project manager.

> [!NOTE]
>
> You do **not** need to manually enable the plugin in the `Project > Project Settings > Plugins` tab. In fact, you can't, as that tab is for script-based plugins. GDExtension plugins like this one are loaded automatically.

## Usage

When the project loads up, you are greeted with the Godot editor that you know and love. However, you now have the option to set up a VCS plugin from the editor.

1. Open **Project > Version Control**. Select **Version Control Settings**.

![image](https://user-images.githubusercontent.com/31801364/209392538-e5bf5d54-2403-4cca-898c-615c9a732a30.png)

2. A popup will ask you which VCS plugin would you like to use. In our case we are using Git, so select **GitPlugin** from the drop-down menu. Then click **Connect to VCS**, and optionally enter your remote details to use the network features of this plugin, and then click **Apply**.

![image](https://user-images.githubusercontent.com/31801364/209392492-c572ca6f-7cd2-4952-b893-1b557486fef6.png)

> [!NOTE]
>
> If you are not able to see a **GitPlugin** option, check if you copied the correct folder to `res://addons/` according to the installation instructions.

> [!WARNING]
>
> On versions 3.1.1 and prior of the Git plugin, there are [known issues](https://github.com/godotengine/godot-git-plugin/issues/215) with SSH authentication, so consider using HTTPS with a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) as your password. (GitHub doesn't support using your actual password in HTTPS authentication anymore, so you must create a PAT.)
>
> SSH authentication should work more reliably in 3.2.0 onwards and especially 3.3.0.

<details>
<summary>How to create a fine-grained Personal Access Token (PAT)</summary>

1. Click your profile photo, and select **Settings** (near the bottom).
2. Click **<> Developer Settings** in the left sidebar. (It’s the last option.)
3. Click **Personal access tokens** in the left sidebar.
4. Click **Fine-grained token**.
5. Click **Generate new token**.
6. **Name** it whatever project(s) for which you are making it.
7. Set the **Expiration** for as long as you like. (We don’t recommend over 90 days).
8. Make a note to yourself in the **Description** field. (We suggest, “Using the Godot GitHub plugin.”)
9. Select **Only select repositories** under **Repository access**, 
10. Click the **Select Repositories** dropdown button that just appeared, and select your repo(s). (You can add as many as you like.)
11. Open **Repository permissions** under the **Permissions** header.
12. Select **Read and Write** from the **Contents** dropdown.
12. Click the green **Generate token** button at the bottom of the page.
13. Copy your token and store it somewhere. (**You will need it every time you restart Godot.**) _You cannot come back to Git to see what it is later, and will have to make a new one if you lose this one._

</details

The `.gitignore` and `.gitattributes` files will be created automatically if not already present. Their contents are picked up from [here](https://github.com/github/gitignore/blob/main/Godot.gitignore).

> [!NOTE]
>
> In case your Git repository root is not the same as your project's root, then the plugin should detect the closest Git repository in the parent directories. If this file system walk fails, then the plugin will create a new Git repository in your project's root directory.

# Features

Once a VCS is set up in Godot, two tabs will appear:

- A **Commit** dock will appear next to the the Inspector dock.
- A **Version Control** bottom panel will appear in the editor. In Godot 4.7 and later, this bottom panel starts empty until you select a file or commit in the **Commit** dock.

The Git plugin provides the Godot editor with the backend hooks to:

- View diffs for files and commits in Git. Both unified and split views are supported by the Godot editor. Click on the file names or the commits to open their diffs.

![image](https://user-images.githubusercontent.com/31801364/209393325-d8da2c01-bbcf-4ddf-8f41-834457d46add.png)

![image](https://user-images.githubusercontent.com/31801364/209393097-7daeb710-72b3-4345-96c6-45ddcfc46f6e.png)

![image](https://user-images.githubusercontent.com/31801364/209393127-b23f7cfc-ae2a-4ee3-ad01-0c41559c92db.png)

- Stage and unstage files. Double click on the file names to move them from the staged area to the unstaged area or vice-versa.

![image](https://user-images.githubusercontent.com/31801364/209393207-91da3946-7ed3-4af6-92bf-edfb88b10013.png)

> [!NOTE]
>
> If you can't find this panel, try making your right sidebar wider or click on the right arrow at the top of the **Inspector**/**Node** dock. The default layout of Godot 4 has this sidebar too narrow for the **Commit** dock to appear.

- Commit changes to Git.

![image](https://user-images.githubusercontent.com/31801364/209393495-225aa591-97a1-49c1-810b-6f7016527a63.png)

![image](https://user-images.githubusercontent.com/31801364/209393584-4697b046-bf69-4be3-b2d6-e4840ada1296.png)

> [!TIP]
>
> Once you have written your commit message properly (use multiple lines if needed), you can use <kbd>Ctrl + Enter</kbd> (<kbd>Cmd + Enter</kbd> on macOS) to commit all staged files instantly or all unstaged files in case the staged area is empty. The **Commit** editor shortcut can be customized from the editor settings.

- Branches, use multiple remotes and push/pull/fetch new changes to a Git remote (e.g. a GitHub repository) with HTTPS or SSH transport. Performing network operations may freeze the editor till the network operation is complete, so you can watch the console logs to view their progress.

![image](https://user-images.githubusercontent.com/31801364/209394030-9008ef0e-829d-4d7e-8b98-81c3904c5e4a.png)

![image](https://user-images.githubusercontent.com/31801364/209393943-02352cf9-e4ff-4e6a-9484-4994482ed69e.png)

![image](https://user-images.githubusercontent.com/31801364/209394263-64586695-8613-4488-bc6d-c3270e54aa6f.png)

![image](https://user-images.githubusercontent.com/31801364/209393968-0ad45e6c-09ea-43d7-9029-a207fe0738e9.png)

![image](https://user-images.githubusercontent.com/31801364/209395236-cc88a687-f34f-4561-8347-0692a511652b.png)

![image](https://user-images.githubusercontent.com/31801364/209394007-c098a29b-4ac6-4fa2-aece-4029b7a89da9.png)

- Commit history along with author and other metadata

![image](https://user-images.githubusercontent.com/31801364/209394362-95a4341a-db4b-44f7-aa2b-bd0a377f7f48.png)

## Frequently asked questions

<details>
  <summary>Why isn't my remote HTTPS password/SSH passphrase getting saved in the editor?</summary>
  
  Currently, the Godot Editor will not save your passwords locally on disk to avoid exposing your passwords to malicious parties. All other remote login settings will be retained.
</details>

<details>
  <summary>How to setup network features of this plugin?</summary>

  After initializing the plugin, enter the remote login settings and hit Apply. You may want to ensure that your SSH public/private key files are having the appropriate permissions for this plugin to be able to load them in.

  Open the Commit tab and create a new remote with the SSH endpoint to your Git remote. It should look like the image below.

  ![](https://user-images.githubusercontent.com/31801364/149619184-47c3cbb7-d0ad-4276-b17b-33996e912581.png)

  Note the `git@github.com:<organization>/<repository>.git` format in the remote URL.

  Now Godot should use your specified credentials while pushing/pulling new commits to/from this remote.
</details>

<details>
  <summary>Can I use HTTPS remotes?</summary>

  HTTPS remotes will work normally for read access (pull). Write access requires just a little additional work.

  If you are using Github, HTTPS passwords will not work and they will need to be replaced with a Github PAT linked to your Github account. More information on creating a Github PAT is [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token). Simply paste your PAT in the password field.

  Other providers should work as well, but the instructions vary depending on the software. GitLab uses PATs as well, so it should be similar. But to be sure, check the provider's documentation. On the plugin side, you'll want to enter either a password or a token on the HTTPS password field.

  SSH authentication will require the SSH service on the remote server to use DH key exchange algorithms. Our SSH library - [libssh2](https://www.libssh2.org/) seems to only support `diffie-hellman-*` exchange algorithms for now.

</details>

<details>
  <summary>Why is my editor freezing when I push/pull/fetch new changes?</summary>

  Below is an example output of a fetch operation. The network features of this plugin are single-threaded, which means the editor will freeze while the network operations are taking place. To view the progress of the network operations, you can check the console logs for Git-like logs.

![image](https://user-images.githubusercontent.com/31801364/209394913-8be0d420-b1b3-4242-ac8f-4458a04ecd7c.png)

</details>

## Set up from source

To install from the project source:

1. Actual build instructions are in `README.md`.
2. The built plugin will be found at `addons/godot-git-plugin`. Copy the entire folder into your project's `addons` folder, or if you don't have one yet, save time by copying `addons` into your project.
3. Make sure you close the project (ideally the editor, to be safe) when installing or updating the plugin.

## Uninstalling

To safely uninstall the plugin:

- Open the Project Settings and go to the **Version Control** section in the **General** pane.
- Reset the values of `editor/version_control/plugin_name` and `editor/version_control/autoload_on_startup` to their defaults by clicking the revert icon next to their value.
- Exit the editor.
- Remove the `addons/godot-git-plugin/` folder from outside Godot, as it may crash the editor if done within the FileSystem dock.
- Start the editor.