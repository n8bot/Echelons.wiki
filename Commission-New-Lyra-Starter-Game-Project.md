# Introduction

Create a multiplayer-capable game project using [*Unreal Engine*](https://www.unrealengine.com) (**UE**), the [*Lyra Starter Game*](https://www.unrealengine.com/marketplace/product/lyra) (**Lyra**), and [*Epic Online Services*](https://dev.epicgames.com/services) (**EOS**).

This is the initial project setup for the game *Echelons of Deception and Survival* (**Echelons**), but the document can serve as general-purpose instructions to replicate a similar setup for any game project — replace project-specific values as noted.

The configuration described is intended for use by small teams who are relatively new to game development — **it is not suitable for a professional environment.** The expectation is that there is one lead maintainer who manages the overall project vision, architecture, devops, design, etc. — and outside collaborators are invited to contribute as needed or desired.

The goal is to establish a simple, secure, user-friendly, reliable, and performant workflow for developing multiplayer-capable games on top of UE/Lyra using Windows as the development platform — with multi-platform support for game packaging. The setup attempts to adhere as closely as possible to best-practices laid out by Epic Games, Perforce, and other software/service providers — however, it may diverge from what is commonly used, or omit certain elements of advanced workflows.

The result will be a development environment set up on a Windows PC. This main development PC will host the source of truth for the project, and will be where all packaging and release preparation is done.

**Project Architecture**

- Unreal Engine 5.1.1
- Lyra Starter Game 5.1.1
- EOS Online Subsystem for Peer2Peer cross-platform multiplayer (Windows and Linux currently tested to work)
  - Non-EOS build for account-less LAN/WAN IP networking

**Backups and Source Control**

- The project as a whole will be tracked by Perforce Helix Core version control, using a single-branch continuous-delivery-via-mainline development model.
- The project's C++ source code will be tracked by Git source control separately, to facilitate collaboration on GitHub. 
  - The state of the git repo will be tracked within the Perforce depot — the `.git/` folder will be submitted in a controlled, manicured state.
- Google Drive will perform real-time synchronization of the Perforce versioned files, checkpoints, journal, and log. Periodic manual backups must be performed by the administrator.
- The engine will follow Epic's releases, and will not reside in the project version control — this setup assumes no engine modifications (except minor build configuration changes as noted). 

### External References

> **Note:**
> 
> Throughout this document, there will be specific references to external guides and documentation that support the task being performed. It is advised to follow these links, in order to understand the whole process from all perspectives.
> 
> Below is a summary of sources that will be referenced. More granular links will direct to specific sections of these external sources.

#### Official Unreal Engine Documentation

- [Unreal Engine Documentation](https://docs.unrealengine.com)

- [Epic Developer Resources Documentation](https://dev.epicgames.com/docs)


#### Official Perforce Helix Core Documentation

- [Helix Core Quick Start Guide for Unreal Engine](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-home-quickstart.html)

- [Helix Core Quick Start Guide](https://help.perforce.com/helix-core/quickstart/Content/quickstart/Home-quickstart.html)

- [Helix Core Server Administrator Guide](https://www.perforce.com/manuals/p4sag/Content/P4SAG/Home-p4sag.html)

- [Helix Core Visual Client (P4V) Guide](https://www.perforce.com/manuals/p4v/Content/P4V/Home-p4v.html)

- [Helix Core Command-Line (P4) Guide](https://www.perforce.com/manuals/p4guide/Content/P4Guide/Home-p4guide.html)

- [Helix Core Command-Line (P4) Reference](https://www.perforce.com/manuals/cmdref/Content/CmdRef/Home-cmdref.html)

- [P4Admin User Guide](https://www.perforce.com/manuals/p4admin/Content/P4Admin/Home-p4admin.html)


# Install Unreal Engine

Both the [*Unreal Engine Source Code*](https://docs.unrealengine.com/downloading-unreal-engine-source-code) (**engine source**, **UE source**) and an [installed build](https://docs.unrealengine.com/using-an-installed-build-of-unreal-engine) of Unreal Engine, acquired from the [*Epic Games Launcher*](https://store.epicgames.com/download) (**launcher**), are required for project maintainers.
 
The launcher build will be the primary engine for the project. It is also needed to install plugins and content from the [*Epic Games Unreal Engine Marketplace*](https://www.unrealengine.com/marketplace/store) (**marketplace**) to transfer to the engine source when needed. It is used to build project binaries that will be checked into version control.

The engine source code is needed for full multiplayer-capable packaging of the **LyraGameEOS** project — the version of the project that uses an Epic Games account and EOS for Peer2Peer networking.

> **Note:**
> 
> The normal Unreal Engine version installed by the Epic Games Launcher is an installed build that has been prepared by Epic Games — there is no need to generate a new installed build, the above link is only for information.

> It is only necessary for the lead maintainer of the game project to acquire both the engine source and the launcher engine build — other contributors, who have no need to package the game project for distribution using EOS, do not require the engine source and can work solely with the launcher engine build of UE.
> 
> The launcher engine allows for EOS-enabled in-editor multiplayer testing. Non-EOS (null subsystem) project builds can also be packaged from the launcher engine, which allows for account-less play over LAN and direct WAN IP — albeit with no NAT punch-through and no WAN server browser.

## Objectives

- Install Unreal Engine from the Epic Games Launcher
- Clone Unreal Engine Source Code repository from GitHub


## Prerequisites

- [Visual Studio 2022 Community Edition](https://visualstudio.microsoft.com/vs/community) with [required workload configuration for UE](https://docs.unrealengine.com/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- [Epic Games Launcher](https://store.epicgames.com/download)
  - [Epic Games user account](https://www.epicgames.com/id/register)
- [Git for Windows](https://git-scm.com/download/win)
- [Unreal Engine Source Code access via GitHub](https://docs.unrealengine.com/downloading-unreal-engine-source-code)
  - [GitHub user account](https://github.com/join)
- At least 300 GB of free disk space

> **Note:**
> 
> The Windows 10 SDK does not include windows debugging tools, if installed via Visual Studio Installer. They may be added afterwards via **Windows System Settings -> Apps & features -> Windows SDK -> Modify**.
> 
> See [Epic Developer Community Tutorial — **How To build the Unreal Editor (GitHub) by Michael Muir (Epic Staff)**](https://dev.epicgames.com/community/learning/tutorials/k8Ve/unreal-engine-how-to-build-the-unreal-editor-github) for additional useful details on setting up the development environment.
 
> If the GitHub invitation email to the Epic Games organization is not immediately received, try un-linking the accounts, signing out and logging back into the Epic Games account, then re-trying the step to link the accounts on GitHub.


## Procedure

1. ### Install Unreal Engine from the Epic Games launcher

   1. Click the **`+`** icon next to the ENGINE VERSIONS heading to install UE

      > ![image](https://user-images.githubusercontent.com/22458343/219999415-d8cebc94-6025-49b0-8fb7-9faefb841b67.png)
      >>>> ---
      > **Note:** Unreal Engine should be stored on a fast disk for best real-time workflow performance. If drive space is a concern, install just the UE launcher build to an SSD — the UE source build may then be used solely to package the game, and can be kept on a secondary, slower storage disk if needed. This will increase packaging times, but save disk space on the main SSD.


1. ### Clone Unreal Engine Source Code repository from GitHub

   Refer to [Unreal Engine Documentation — **Downloading Unreal Engine Source Code**](https://docs.unrealengine.com/downloading-unreal-engine-source-code).

   > **Note:**
   > 
   > Use the **Git** command line — do *not* download any Git*Hub* software.

   > It is important for the engine source to be cloned close to the drive root to minimize the path lengths, e.g.: **`C:\UnrealEngine`** vs ~~`C:\Users\User\Documents\Unreal Projects\Perforce\workspace-1\`~~

   Use a terminal, such as PowerShell or Git Bash, with the present working directory set to the root of the drive: `C:\`, or `D:\`, etc.

   1. Run the following command to clone the entire Unreal Engine Source Code repository from GitHub

      ```
      git clone https://github.com/EpicGames/UnrealEngine.git
      ```

      > **Note:** This will take some time, as the repository download is more than 20 GB in size.

   1. When the above command is finished, navigate to the engine root directory and run the file `Setup.bat`.

      > **Note:** This will take some time...


# Install and Configure Perforce Server

The overall project's version control will be handled by a free-tier [*Perforce Helix Core*](https://www.perforce.com/products/helix-core) (**Perforce**) server (up to 5 users with 20 workspaces total) running on the lead maintainer's primary Windows development PC (or another PC in their physical control). The server will be accessed locally by the project lead, and remotely by a small team of up to 4 additional core collaborators.

> **Note:** 
> 
> Source control for the project's newly-added C++ source code, as well as any distributable text-based content, will be handled with a Git repository hosted on GitHub, in order to facilitate open-source collaboration and familiar workflows for outside collaborators (distributable binary assets will be shared via SDK `.zip` files in GitHub releases to outside collaborators — this excludes the 4 core collaborators, who have full access to all project files via Perforce).
> 
> Perforce will also track code changes, but at a less granular level. The local Git repo state (`.git/`) itself will also be tracked in Perforce.

> Everything that is being configured here may also be configured on a remote hosted server.

## Objectives

- Install Helix Core Server
- Install Helix Core Apps
- Login to P4V and set user permissions
- Secure the server
- Prepare server for Google Drive real-time backup
- Create depot
- Create TypeMap
- Create `mainline` stream
- Create workspace
- Create `lyra` stream
- Add project as `LyraStarterGame`and submit to `lyra` stream
- Merge `lyra` down to `mainline`
- Add project as `Echelons` and submit to `mainline` stream
- Create .p4ignore and submit to `mainline` stream
- Start Google Drive real-time backup


## Prerequisites

- [Epic Games Launcher](https://store.epicgames.com/download)
  - [Epic Games user account](https://www.epicgames.com/id/register)
- Google Drive
  - Google Drive user account with at least 100 GB free disk space (for future room to grow the depot)
- Unreal Engine Source cloned to `C:\UnrealEngine`
- Unreal Engine installed via the Epic Games Launcher


## Procedure

This section closely follows the official directions from Perforce and Epic Games found in these references:

[Helix Core Quick Start Guide for Unreal Engine](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-home-quickstart.html)

[Helix Core Quick Start Guide](https://help.perforce.com/helix-core/quickstart/Content/quickstart/Home-quickstart.html)

[Unreal Engine Documentation — **Using Perforce as Source Control**](https://docs.unrealengine.com/using-perforce-as-source-control-for-unreal-engine)

1. ### Install Helix Core Server

   Refer to [Helix Core Quick Start Guide — **Install Helix Server on Windows**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-install-server.html).

   1. Download and execute the Helix Core Server installer from [perforce.com/downloads/helix-core-p4d](https://www.perforce.com/downloads/helix-core-p4d)

   1. Accept default selection: Helix Server (P4D) and Helix Command Line (P4), and choose an install directory

      > ![image](https://user-images.githubusercontent.com/22458343/219999578-e1fff616-3537-4bf8-a900-de350ed322c3.png)
      >>>> ---

   1. Accept default port number: 1666 (or select a different one in the range 1024 through 32767), and choose a P4ROOT directory

      > ![image](https://user-images.githubusercontent.com/22458343/219999667-a88fe8a5-5c4e-4538-8d7b-cfde1e4c6eb6.png)
      >>>> ---

   1. Accept default server: 1666, choose a username, and select text editor

      > ![image](https://user-images.githubusercontent.com/22458343/215255864-e2b9ca7c-43df-41f6-a70c-8f45583e2936.png)
      >>>> ---
      > **Note:**
      > 
      > A Limitation in Windows can prevent useful text editor launch. See [Helix Core Server Administrator Guide — **Resolving issues with P4EDITOR or P4DIFF**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/windows.p4editor.html) 
      >
      > For information on the Server setting, see:
      > 
      > [Helix Core Server Administrator Guide — **Using P4PORT to control access to the server**]( https://www.perforce.com/manuals/p4sag/Content/P4SAG/superuser.advanced.p4port.html)
      > 
      > [Helix Core Command-Line (P4) Reference — **P4PORT**](https://www.perforce.com/manuals/cmdref/Content/CmdRef/P4PORT.html)



1. ### Install Helix Core Apps

   Continue referencing [Helix Core Quick Start Guide — **Install Helix Core Visual Client (P4V)**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-install-p4v.html).

   1. Download and execute the Helix Core Apps **EXE** installer from [perforce.com/downloads/helix-visual-client-p4v](https://www.perforce.com/downloads/helix-visual-client-p4v)

   1. Accept default selection: all options, and choose an install directory

      > ![image](https://user-images.githubusercontent.com/22458343/222073429-607bb362-54b4-4f64-997b-e07d913d8c1f.png)
      >>>> ---

   1. Accept default values: Server, User Name, Text Editor

      > ![image](https://user-images.githubusercontent.com/22458343/222073575-7b862178-4b15-4ae7-a674-4454295439cf.png)
      >>>> ---


1. ### Login and set user permissions

   Continue to reference both Perforce guides:

   [Helix Core Quick Start Guide — **Login to P4V**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-login-p4v.html)

   [Helix Core Quick Start Guide for Unreal Engine — **Set up admin account and stream depot**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-set-up-admin-account-and-stream-depot.html)

   1. Open *Helix Core Visual Client* (**P4V**) from the Windows Start Menu

      Keep the default values from the Open Connection window after opening P4V for the first time — do **not** click ok yet.

      > ![image](https://user-images.githubusercontent.com/22458343/220000373-c67435d1-4884-4b7a-be73-7a36f1ed8b34.png)
      >>>> ---

   1. Click the **New...** button beside the User field in order to create a new user account, fill in the details, then click **Save**

      > ![image](https://user-images.githubusercontent.com/22458343/215256281-6cef14ab-c4fb-4c37-9a57-b4565e6b57b8.png)
      >>>> ---
      > **Note:**
      > 
      > Although the dialog indicates that no password is required, a security configurable will be set by command line in the following steps which *requires* that the superuser has an initial password set — failure to set a password here is a critical mistake.
      > 
      > Ensure the initial password that that is set here is 32 characters long minimum and meets the strong password requirements as detailed here: [Helix Core Server Administrator Guide — **Password strength requirements**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/superuser.basic.password_strength.html)

   1. Click **OK** on the Open Connection window, leaving the Workspace field empty

   1. Answer yes to check for new versions

      > ![image](https://user-images.githubusercontent.com/22458343/214796092-c83f67e4-6dee-4c41-b0c6-e48947737f30.png)
      >>>> ---

   1. Answer no to usage data

      > ![image](https://user-images.githubusercontent.com/22458343/214796584-8e8ff5a5-da4b-48b7-b865-50b2311ff7fb.png)
      >>>> ---

   1. In P4V, select from the menu bar **Tools -> Administration**

   1. Click **Yes** to accept superuser access

      > ![image](https://user-images.githubusercontent.com/22458343/214797141-97e6cf41-a1c9-4401-95be-06b015b3473a.png)
      >>>> ---
      > **Note:** P4Admin may need to be restarted in order to see superuser permission changes, and in order to see the protections table and to make the edit in the next step.

   1. Close P4Admin and open it again via the P4V Tools Menu or Windows Start Menu

   1. In P4Admin, set default user **Access Level** to **list**, then click **Save Edits**

      > ![image](https://user-images.githubusercontent.com/22458343/220000769-8e4ab6f1-c8fe-4ff0-957c-d13650f7a7d9.png)
      >>>> ---


1. ### Secure the server

   Continue with direction from the following references:

   [Helix Core Quick Start Guide — **Configure security**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-configure-security.html)

   [Helix Core Server Administrator Guide — **Securing the server**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/chapter.security.html)

   [Helix Core Server Administrator Guide — **Restrict access to changelists**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/security.changelists.html)

   [Helix Core Server Administrator Guide — **Password strength requirements**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/superuser.basic.password_strength.html)

   1. Use a terminal to set security-related configurables for the server by running the below listed commands

      These commands will do the following:

        - Set Password Security Level to 3 (strong passwords required w/ ticket-based auth)
        - Restrict initial password creation to superuser
        - Force new users to reset their initial password
        - Prevent automatic user account creation
        - Hide sensitive information from unauthorized users
        - Hide user details from unauthenticated users
        - Hide information contained in 'keys' from non-admins
        - Default changelist set as restricted
        - Set minimum password length to 32

      ```
      p4 configure set security=3
      p4 configure set dm.user.setinitialpasswd=0
      p4 configure set dm.user.resetpassword=1
      p4 configure set dm.user.noautocreate=2
      p4 configure set dm.info.hide=1
      p4 configure set run.users.authorize=1
      p4 configure set dm.keys.hide=2
      p4 configure set defaultChangeType=restricted
      p4 configure set dm.password.minlength=32
      ```


1. ### Prepare server for Google Drive real-time backup

   Relocate the directory that checkpoints and the log file are stored, to make Google Drive real-time backup more convenient.

   Refer to:

   [Helix Core Server Administrator Guide — **Checkpoint files**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/backup-recovery-checkpoint.html)

   [Helix Core Command-Line (P4) Reference — **P4LOG**](https://www.perforce.com/manuals/cmdref/Content/CmdRef/P4LOG.html)

   [Helix Core Command-Line (P4) Reference — **P4JOURNAL**](https://www.perforce.com/manuals/cmdref/Content/CmdRef/P4JOURNAL.html)

   1. Set `journalPrefix` to `p4checkpoints/p4espinete` by running the following command in a terminal

      ```
      p4 configure set journalPrefix=p4checkpoints/p4espinete
      ```

      > **Note:** Replace `espinete` with the prefix for checkpoints to be named, e.g. `p4espinete.ckp.1` where `espinete` could be the server name or computer name that p4 runs on.

   1. Set `P4JOURNAL` to `p4checkpoints/journal` for P4D with the following command

      ```
      p4 set -s P4JOURNAL=p4checkpoints/journal
      ```

      > **Note:** This only sets the value of `P4JOURNAL` for when a local computer user manually creates a checkpoint. The next step sets the value for when the server itself initiates a checkpoint via script or a remote Perforce admin user.

   1. In a terminal **with administrator privileges**, set `P4LOG` to `p4checkpoints/log`, and `P4JOURNAL` to `p4checkpoints/journal`, for P4S, by running the following commands

      ```
      p4 set -S Perforce P4LOG=p4checkpoints/log
      p4 set -S Perforce P4JOURNAL=p4checkpoints/journal
      ```

   1. **Restart the computer**

   > **Note:** These steps, under the heading *Prepare server for Google Drive real-time backup*, must be performed again if helix server is ever uninstalled and re-installed — so, too, should all other `p4 set` and other commands be verified to be correctly retained after reinstalling helix server.


1. ### Create depot

   Continue using these references:

   [Helix Core Quick Start Guide for Unreal Engine — **Set up admin account and stream depot**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-set-up-admin-account-and-stream-depot.html)
   
   [Helix Core Quick Start Guide — **Create a stream depot**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-create-depot.html)

   1. In P4Admin, delete the default depot

      > ![image](https://user-images.githubusercontent.com/22458343/220001141-8c744d4f-8b2c-462e-bb80-d0a030e1a05c.png)
      >>>> ---
      > **Note:** P4Admin needs to be restarted to remove the old depot from the list.

   1. Create a new depot (**File -> New -> Depot**)

      > ![image](https://user-images.githubusercontent.com/22458343/220001595-f50d9568-f85a-4602-8d4c-b9cce7e4e0bd.png)
      >>>> ---

      Name it.

      > ![image](https://user-images.githubusercontent.com/22458343/215258318-b7d31096-6db2-40fc-9626-060bbdedc125.png)
      >>>> ---
      > **Note:** This name cannot be changed — replace the name of the project, `Echelons`, as needed.

   1. Accept the defaults, while adding `-p4versioned` suffix to the storage location (to make it more clear what the directory is, when syncing to Google Drive)

      > ![image](https://user-images.githubusercontent.com/22458343/215258421-e1639a56-5919-4571-98dc-60d9dcc83820.png)
      >>>> ---
      > **Note:** Assuming the project name `Echelons` — change as needed.


1. ### Create TypeMap

   Continue with help from the following references:

   [Helix Core Quick Start Guide for Unreal Engine — **Configure TypeMap settings**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-configure-typemap-settings.html)

   [Unreal Engine Documentation — **Using Perforce as Source Control**](https://docs.unrealengine.com/using-perforce-as-source-control-for-unreal-engine)

   1. Create a `typemap.txt` file

      ```
      # Perforce File Type Mapping Specifications.
      #
      #  TypeMap:	a list of filetype mappings; one per line.
      #		Each line has two elements:
      #
      #  		Filetype: The filetype to use on 'p4 add'.
      #
      #  		Path:     File pattern which will use this filetype.
      #
      # See 'p4 help typemap' for more information.

      TypeMap:

          # Project directories that may have generated contents
          +w //.../Binaries/...
          +w //.../Build/...
          +w //.../DerivedDataCache/...
          +w //.../Intermediate/...
          +w //.../Saved/...

          # Application binary files
          binary+w //....exe
          binary+w //....dll
          binary+w //....lib
          binary+w //....app
          binary+w //....dylib
          binary+w //....stub
          binary+w //....ipa
          binary+w //....so
          binary+w //....pdb

          # Unreal binary files
          binary+l //....uasset
          binary+l //....umap
          binary+l //....upk
          binary+l //....udk
          binary+l //....ubulk

          # Git/Github directories and files
          +w //.../.git/...
          +w //.../.github/...
          +w //....gitattributes
          +w //....gitignore
          +w //....gitmodules

          # Text files tracked by Git
          +w //.../Documentation/...
          +w //.../Source/...
          +w //...LICENSE
          +w //....archive
          +w //....bat
          +w //....c
          +w //....config
          +w //....cpp
          +w //....cs
          +w //....csv
          +w //....h
          +w //....hpp
          +w //....ini
          +w //....json
          +w //....m
          +w //....manifest
          +w //....md
          +w //....mm
          +w //....po
          +w //....py
          +w //....sh
          +w //....txt
          +w //....uplugin
          +w //....uproject
          +w //....xml
          +w //....yml

          # Special cases
          binary //....pdf
          binary //....rtf
          binary+F //....7z
          binary+F //....gz
          binary+F //....rar
          binary+F //....zip

          # Art sources stored uncompressed
          +lF //.../ArtSource/...
      ```

      > **Note:**
      > 
      > The inclusion of `Binaries/` (tracking built binaries in version control) is optional and up to the workflow of the team using the server.

      > The `.git` related entries are oly needed if Git SCM will be used inside the depot to track code separately from/alongside Perforce. The inclusion of Git repositories directly inside the depot might not be a typical setup.
      >
      > Setting all `Source/` directories and text files as writable is optional, to facilitate Git-like workflows for coders.

      > Art sources — original files used in digital content creation to export game assets — are stored in separate directories alongside the `.uasset`. They are stored uncompressed to facilitate retrieval from backups. Many of these formats have their own compression anyway.

   1. Open a terminal in the same directory as `typemap.txt` and run the following command to apply the TypeMap to the server

      ```
      cat typemap.txt | p4 typemap -i
      ```


1. ### Create mainline stream

   Continue using the following references:

   [Helix Core Quick Start Guide for Unreal Engine — **Create the main stream**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-create-stream.html)

   [Helix Core Quick Start Guide — **Create the mainline stream**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-create-stream.html)

   1. Enable the **Streams** tab in P4V

      > ![image](https://user-images.githubusercontent.com/22458343/220002159-f36504ea-949f-447a-bbf6-3d61a09bca82.png)
      >>>> ---

   1. In P4V, create a new mainline type stream, named `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/220002409-c3a8d9c3-d4be-4d55-bcc9-c342cb465556.png)
      >>>> ---

      Keep all the defaults, but **uncheck** the two boxes at the bottom: **Create a workspace to use with this stream** and **Populate the mainline stream after it is created**.

      > ![image](https://user-images.githubusercontent.com/22458343/220192710-60513a28-dcb8-436a-a741-63307f45ef86.png)
      >>>> ---
      > **Note:** The name `mainline` is used to distinguish it from Git `main` branches which will be used for project codebases — this naming scheme is optional.


1. ### Create workspace

   Continue using

   [Helix Core Quick Start Guide for Unreal Engine — **Create a workspace**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-create-workspace.html)

   [Helix Core Quick Start Guide — **Admin: Create a workspace**](https://help.perforce.com/helix-core/quickstart/Content/quickstart/admin-create-workspace.html)

   1. Enable the **Workspaces** tab

      > ![image](https://user-images.githubusercontent.com/22458343/220002903-554f4e4e-c426-4786-8a7b-b0b8cd936538.png)
      >>>> ---

   1. In P4V, create a new workspace

      > ![image](https://user-images.githubusercontent.com/22458343/220003266-8ff29a0c-4646-4e6a-ba08-bad097e8e5a3.png)
      >>>> ---

      On the **Basic** tab, click **Browse...** to select the stream — choose `mainline`.

      > ![image](https://user-images.githubusercontent.com/22458343/220196038-970994e2-d887-4bc3-a1d7-b4ba1ebf6a24.png)
      >>>> ---

      Choose a workspace name similar to `n8bot-admin-Echelons-ws1`, make the workspace root `C:\UnrealEngine\Echelons`, and **check** the two boxes at the bottom: **Switch to new workspace immediately** and **Automatically get all revisions**.

      On the **Advanced** tab, accept the defaults, but **check** the box **Rmdir**, and choose **Revert unchanged files** for the **On submit** selection.

      > ![image](https://user-images.githubusercontent.com/22458343/220195673-4446dacb-d7ce-4b7f-8983-c8698c59471d.png)
      >>>> ---
      > **Note:** Optionally, the workspace can be **Locked** so only the owner can edit its settings.


1. ### Create `lyra` stream

   The Lyra Starter Game from Epic Games is the stable release that populates the project's initial state.

   1. Enable the **Stream Graph** tab

      > ![image](https://user-images.githubusercontent.com/22458343/220190796-47235fd0-5536-4c38-be57-632a1474b465.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220191030-5de5bf7a-6f3c-41da-89be-cbd2cf4bcfea.png)
      >>>> ---

   1. Create a new release-type stream as a child of `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/220191168-496cd04e-38d8-4acc-9720-2cf8c6d12cb9.png)
      >>>> ---

      Accept all defaults except as follows:

      Name it `lyra` and **check** the **Change propagation** box for **To parent** *only*.

      On the **Advanced** tab, **Check** both boxes for **Locked** and **Submitting files to the stream restricted to stream owner**.
      
      > ![image](https://user-images.githubusercontent.com/22458343/220191764-c087947f-ffb7-4a1e-94c5-9cfa3bc8fbc9.png)
      >>>> ---
      > **Note:** Branching files on creation doesn't matter at this point as the depot is totally empty.


1. ### Add project as `LyraStarterGame`and submit to `lyra` stream

   Use as reference:

   [Helix Core Quick Start Guide for Unreal Engine — **Add project files**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-add-project-files.html)

   [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine) (Find the section ***Installing and Configuring Lyra***)

   1. Switch the workspace to the `lyra` stream by dragging-and-dropping the workspace icon from `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/218383619-c18f119e-0f4a-4d22-95f2-c23603b49396.png)
      >>>> ---

   1. In the Epic Games launcher, navigate to the **Unreal Engine -> Samples** section, find **Lyra Starter Game**

      > ![image](https://user-images.githubusercontent.com/22458343/220196367-65db53ac-b2b0-4b1f-ad63-ce5059bfd248.png)
      >>>> ---

      Click **Create Project**.

      > ![image](https://user-images.githubusercontent.com/22458343/220197052-02baa906-a45f-445e-a5ca-24b9c90ba644.png)
      >>>> ---

      Install it into `C:\UnrealEngine\LyraStarterGame` while keeping the default project name.

      > ![image](https://user-images.githubusercontent.com/22458343/220196833-76df9b0b-329d-4d49-a59e-f1fdd85cd4fc.png)
      >>>> ---
      > **Note:** The destination directory needs to be empty.

      Move the contents of the **LyraStarterGame** directory into the **Echelons** workspace directory.

      > ![image](https://user-images.githubusercontent.com/22458343/220197992-ed1b64e0-bad0-4c53-9818-d81975f6539b.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218385619-5b19b14d-7c27-4fc9-833d-e8186204c39b.png)
      >>>> ---
      > **Note:** The empty `LyraStarterGame` directory can be deleted after the contents are moved.

   1. Select **Reconcile Offline Work** from the menu after right-clicking the workspace root

      > ![image](https://user-images.githubusercontent.com/22458343/220198273-29c14e8b-3c32-462e-9a49-ec647769900c.png)
      >>>> ---

      Reconcile everything.

      > ![image](https://user-images.githubusercontent.com/22458343/220198463-956b1995-fcb9-4417-9367-72a8ca5aa921.png)
      >>>> ---
      > **Note:**
      > 
      > No `.p4ignore` file exists in this stream, so all content from the LyraStarterGame project will be added — including the `Binaries/`, `Intermediate/`, and `DerivedDataCache/` directories. This is intentional — do not add an ignore file to the `lyra` stream.
      > 
      > It is important to be careful not to inadvertently submit generated files to the workspace, especially at this initial stage — **avoid opening Unreal Editor or Visual Studio until both `lyra` and `mainline` streams are fully populated.**

   1. Submit the default changelist

      > ![image](https://user-images.githubusercontent.com/22458343/220198889-a970594c-3be2-4d6a-ac9a-a68a0271da31.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220199639-859ac9f5-079d-4145-892a-d3aef08118e0.png)
      >>>> ---


1. ### Merge down `lyra` to `mainline`

   1. Switch the workspace to the `mainline` stream, double-click on the `lyra` stream, and click **Merge changes** to merge down the initial Lyra Starter Game project

      > ![image](https://user-images.githubusercontent.com/22458343/220200324-ff3ebb74-16f1-49b1-ad3b-a27ac32e9886.png)
      >>>> ---
      > **Note:** The green arrow and line indicates that changes are available for merge.

      > ![image](https://user-images.githubusercontent.com/22458343/220200636-d192520d-1859-4080-a5a2-d18db712e695.png)
      >>>> ---
      > **Note:** Click **Cancel** if this notification is received. The workspace has not been switched to the `mainline` stream. Do it now — a new workspace must not be created.

   1. Expand the options section of the **Merge/Integrate** dialog

      > ![image](https://user-images.githubusercontent.com/22458343/220200990-bbb4e4b7-dbf9-4f4a-a4c2-eec381d28d90.png)
      >>>> ---

      **Check** the box for **Automatically resolve files after merging**, accept the defaults (automatic resolve — no merging), then click **Merge**.

      > ![image](https://user-images.githubusercontent.com/22458343/220201028-02c2a6bb-62c3-4921-90f1-3cd00657a17d.png)
      >>>> ---

   1. Submit the changelist

      > ![image](https://user-images.githubusercontent.com/22458343/220201116-5e504dc3-663c-49a1-84d0-c19c9a4f599d.png)
      >>>> ---


1. ### Add project as `Echelons` and submit to `mainline` stream

   1. With the workspace in the `mainline` stream, delete the entire contents of the workspace from Windows Explorer

      > ![image](https://user-images.githubusercontent.com/22458343/218384455-96e047a2-3336-4953-bf6f-63ceb107b957.png)
      >>>> ---

   1. Add **Lyra Starter Game** from the launcher again, but this time install directly it into the workspace directory, `C:\UnrealEngine\Echelons`, and name it `Echelons`

      > ![image](https://user-images.githubusercontent.com/22458343/220201340-f98766ec-4e30-434c-b212-a5cccd518108.png)
      >>>> ---

   1. Reconcile offline work and submit changes to the `mainline` stream

      > ![image](https://user-images.githubusercontent.com/22458343/220201411-283b2a33-0990-4d9a-a53d-79ca09a4b5eb.png)
      >>>> ---


1. ### Create .p4ignore and submit to depot

   Refer to [Helix Core Quick Start Guide for Unreal Engine — **Set up and create the ignore file**](https://help.perforce.com/helix-core/quickstart-unreal/Content/quickstart/game-set-up-create-ignore-file.html).

   1. In a terminal, set `P4IGNORE` to `.p4ignore`

      ```
      p4 set P4IGNORE=.p4ignore
      ```

   1. Create a text file called `.p4ignore`

      ```
      # User-specific folders or temporary files that should not be versioned.
      Saved/
      DerivedDataCache/
      # Visual Studio user settings files that should be ignored.
      .vs/
      *.vsconfig
      *.sln
      ```

   1. Add the `.p4ignore` file to the workspace, then submit it to the depot

      > ![image](https://user-images.githubusercontent.com/22458343/220201492-aebd0073-6b74-4a45-b092-0989ca30f7be.png)
      >>>> ---


1. ### Start Google Drive real-time sync

   1. In Google Drive, add the `-p4versioned` directory and the `p4checkpoint` directory

      > ![image](https://user-images.githubusercontent.com/22458343/220201802-4c96c6e0-193f-4107-badd-844ef7e25b3d.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220201818-5680884b-6b91-4c82-aa25-2f73e1a6e41f.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220201734-c703c1a6-352d-4ac6-8744-a3708d14c158.png)
      >>>> ---
      > **Note:** This step is performed last just in case the server setup process does not go as planned — there is no reason to start Google Drive backups until the server is confirmed to be working.

## Perforce Configuration Notes

The basic configuration of the Perforce server is complete.

Please be advised of the following:

- [Notes on Windows config precedence](https://www.perforce.com/manuals/p4sag/Content/P4SAG/configuring.windows.params.html)
- Notes on how Windows administrators running Helix Server as a service set the value of a variable:
  - [`p4 set -S Perforce`](https://www.perforce.com/manuals/cmdref/Content/CmdRef/envars.html)
  - [`p4 set`](https://www.perforce.com/manuals/cmdref/Content/CmdRef/p4_set.html)
  - [`p4 configure (set)`](https://www.perforce.com/manuals/cmdref/Content/CmdRef/p4_configure.html)

If the server needs to be opened or blocked to remote (WAN) access, port-forwarding may require configuration in the network's router firmware settings.

If at any point the Server value (P4PORT) needs to be changed, use a terminal with administrator privileges and run:

```
p4 set -S Perforce P4PORT=1666
```

**Backup and maintenance**

Refer to [Helix Core Server Administrator Guide — **Backup and recovery**](https://www.perforce.com/manuals/p4sag/Content/P4SAG/chapter.backup.html).

TL;DR: Create checkpoint/rotate journal routinely:

> **Note:** This command must be sent with the perforce root set as the present working directory.

```
D:\P4ROOT\> p4d -jc
```

Verify weekly:
```
p4 verify -q //...
```

> **Note:**
> 
> Google Drive real-time sync is not a suitable long-term backup solution. Real-time backups are a first line of defense, and offer convenience in case of small disruptions.
> 
> A minimum backup workflow would entail zipping the versioned files and saving them, along with the checkpoints/journals, in multiple places in addition to Google Drive. The backups, and the recovery procedure, need to be regularly tested in actual practice.


# Configure Project

The project needs some final configuration before it is ready for development, testing, and deployment.

## Objectives

- Install UnrealVS extension
- Install Visual Studio Integration Tool from Epic Games launcher and copy into UE source
- Install Linux Cross-Compilation Toolchain
- Build project and open Unreal Editor
- Connect Unreal Editor to Perforce
- Enable Visual Studio Integration Tool in Unreal Editor


## Prerequisites

- [Visual Studio 2022 Community Edition](https://visualstudio.microsoft.com/vs/community) with [required workload configuration for UE](https://docs.unrealengine.com/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- Unreal Engine Source cloned to `C:\UnrealEngine`
- Unreal Engine installed via the Epic Games Launcher
- Lyra Starter Game project added to engine source


## Procedure

The rest of the configuration is almost exactly as described in [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine). Some of these tasks have already been completed, and some of these remaining steps might be described in a different order. Follow the order of the directions below.

1. ### Install UnrealVS extension

   1. Locate the extension in `C:\UnrealEngine\Engine\Extras\UnrealVS\VS2022`, and double-click it to begin installation

      > ![image](https://user-images.githubusercontent.com/22458343/217361164-c25d66c6-11fa-477a-b278-4c21720ddacf.png)
      >>>> ---


1. ### Install Visual Studio Integration Tool from Epic Games launcher and copy into UE source

   1. Search the Unreal Engine Marketplace for **Visual Studio Integration Tool** and click **Install to Engine**

      > ![image](https://user-images.githubusercontent.com/22458343/220202289-9e96b392-4656-4961-905f-f31fb69ec236.png)
      >>>> ---
      > **Note:** The plugin can also be compiled from source, see [GitHub: **microsoft / vc-ue-extensions**](https://github.com/microsoft/vc-ue-extensions#readme).

   1. Copy the newly installed Visual Studio Integration Tool from the launcher build into the UE source plugins directory

      The tool will be located in `C:\Program Files\Epic Games\UE_5.1\Engine\Plugins\Marketplace`. Copy the entire `VisualStudioTools` directory to `C:\UnrealEngine\Engine\Plugins`.

      > ![image](https://user-images.githubusercontent.com/22458343/217357272-895cfecc-d736-4927-ab17-1e3e5b291a35.png)
      >>>> ---


1. ### Install Linux Cross-Compilation Toolchain

   Refer to [Unreal Engine Documentation — **Linux Development Requirements**](https://docs.unrealengine.com/linux-development-requirements-for-unreal-engine).

   1. Download and install the linux toolchain as described in the above referenced article

      **For Unreal Engine 5.1**, download here: [cdn.unrealengine.com/CrossToolchain_Linux/v20_clang-13.0.1-centos7.exe](https://cdn.unrealengine.com/CrossToolchain_Linux/v20_clang-13.0.1-centos7.exe)

      **For Unreal Engine 5.2**, download here: [cdn.unrealengine.com/CrossToolchain_Linux/v20_clang-13.0.1-centos7.exe](https://cdn.unrealengine.com/CrossToolchain_Linux/v21_clang-15.0.1-centos7.exe)


1. ### Build project and open Unreal Editor

   Refer back to [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine).

   1. Run `GenerateProjectFiles.bat` from `C:\UnrealEngine`

      > ![image](https://user-images.githubusercontent.com/22458343/217360879-20c46c8a-dc4c-40e0-a3e1-67918413feaf.png)
      >>>> ---

   1. Locate `UE5.sln` in `C:\UnrealEngine` and double-click it to open it in Visual Studio

      > ![image](https://user-images.githubusercontent.com/22458343/217362514-2d4afe09-973e-40b4-90bd-92fdc4904b51.png)
      >>>> ---

   1. In the **Solution Explorer** tab of Visual Studio, right click the main project `Echelons`, and select **Set as Startup Project**

      > ![image](https://user-images.githubusercontent.com/22458343/220202730-85c6478f-8045-4229-b7e9-44ce4e5fcee3.png)
      >>>> ---

   1. In Visual Studio, click the button with the play icon labeled **Local Windows Debugger** to build the project and open it in Unreal Editor

      > ![image](https://user-images.githubusercontent.com/22458343/220203182-407f3213-b436-4fca-9c40-267b57562165.png)
      >>>> ---
      > **Note:**
      > 
      > If the Engine has not previously been built, it will also build now. This might take some time.
      >
      > To build the project without launching the editor, right click the `Echelons` project, and select **Build**.


1. ### Connect Unreal Editor to Perforce

   Refer to [Unreal Engine Documentation — **Source Control**](https://docs.unrealengine.com/source-control-in-unreal-engine).

   1. Open the project in Unreal Editor

   1. Click the **Source Control** button in the bottom-right corner of the Unreal Editor window and choose **Connect to Source Control...**

      > ![image](https://user-images.githubusercontent.com/22458343/220203584-5b070b7b-f16c-4491-aadf-648d1052ccdc.png)
      >>>> ---

      Select **Perforce** as the provider, configure, then select the workspace.

      > ![image](https://user-images.githubusercontent.com/22458343/217622152-aa684c83-6e0a-4729-a6a0-74e98d57306c.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220203776-713f9992-1ecd-4f37-860d-28a334711f29.png)
      >>>> ---


1. ### Enable Visual Studio Integration Tool in Unreal Editor

   1. From the Unreal Editor main menu bar select **Edit -> Plugins** search for `Visual Studio Integration Tool` and enable the plugin

      > ![image](https://user-images.githubusercontent.com/22458343/220203950-9407f61a-50ee-4423-be5c-448b56ea6082.png)
      >>>> ---
      > **Note:** Unreal Editor will automatically save the project `.uproject` file and add it to the default Perforce changelist.

   1. Restart Unreal Editor

   1. From Unreal Editor, submit the default changelist to the Perforce depot by selecting from the bottom-right corner **Source Control -> Submit Content**

      > ![image](https://user-images.githubusercontent.com/22458343/220204064-e781ddc4-eefc-46c9-aa0d-b6afc01eed9e.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220204147-ddb7c949-65e3-4db7-bb46-9f7293c171fc.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220204264-046c4408-6360-4896-a1bb-56db4e101abc.png)
      >>>> ---
      > **Note:** The changelist may also be submitted from P4V.


## Project Configuration Notes

The game project is now ready for single-player development. Continue to the next section to enable multiplayer testing and packaging.


# Configure LyraGameEOS

The project will be prepared for multiplayer capabilities using [*Epic Online Services*](https://dev.epicgames.com/services) (**EOS**).

## Objectives

- Set up EOS Dev Organization
- Set up EOS Product
- Install EOS Artifact
- Configure EOS Packaging for Linux


## Prerequisites

- [**Two** Epic Games user accounts with 2fa enabled](https://www.epicgames.com/id/register) — second account for testing online features
- [Visual Studio 2022 Community Edition](https://visualstudio.microsoft.com/vs/community) with [required workload configuration for UE](https://docs.unrealengine.com/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- Unreal Engine Source cloned to `C:\UnrealEngine`
- Lyra Starter Game project added to engine source and configured


## Procedure

Complete the EOS-related steps from [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine).


1. ### Set up EOS Dev Organization

   1. In a web browser, navigate to [EOS Developer Portal](https://dev.epicgames.com/portal)

      > **Note:** Ensure the primary Epic Games account is logged in and has two-factor authentication enabled.

   1. Accept licenses, and when prompted select to start **As an Organization**

   1. Invite the secondary Epic Games account to the organization, with **Community Tools** role access

      > **Note:** Accept the invite on the secondary account then continue with the primary account for all configuration.


1. ### Set up EOS Product

   1. Create a new product exactly as described in the above referenced documentation

   1. Add new a client and **Peer2Peer** client policy exactly as described in the above referenced documentation

   1. Link project with Epic Account Services exactly as described in the above referenced documentation

   1. Enable permissions for **Online Presence** and **Friends** exactly as described in the above referenced documentation

   1. Link the client to the application exactly as described in the above referenced documentation


1. ### Install EOS Artifact

   This will be the first in-editor/nightly deployment artifact.

   1. In P4V, right-click the `DefaultEngine.ini` file, which is located in the project folder at `C:\UnrealEngine\Echelons\Config\Custom\EOS`, and choose **Check Out and Open...**

      > ![image](https://user-images.githubusercontent.com/22458343/220254267-cc859ed4-8f59-4065-bd98-7e68c19c4f6b.png)
      >>>> ---

      Uncomment the artifact line and copy/paste the applicable values from the EOS Dev Portal... exactly as described in the above referenced documentation.

      ```
      ;+Artifacts=(ArtifactName="OSSv1EOS",ClientId="xxxx",ClientSecret="xxxx",ProductID="xxxx",SandboxId="xxxx",DeploymentId="xxxx",EncryptionKey="0")
      ```

   1. Save `DefaultEngine.ini`

   1. Submit the changelist

      > ![image](https://user-images.githubusercontent.com/22458343/220204463-9161fb88-c189-4118-8bf1-76779db58302.png)
      >>>> ---


1. ### Configure EOS Packaging for Linux

   > **Note:**
   > 
   > The next two steps involve modifying the Unreal Engine source. These changes must be maintained as the engine source is upgraded from version to version. Keep track of the changes in a branch of the UE source on git/GitHub or just track and apply them manually.

   1. Add `Linux` as a whitelisted platform for **OnlineSubsystemEOS** in the Unreal Engine source code plugins directory 
   
      `Engine\Plugins\OnlineSubsystemEOS\OnlineSubsystemEOS.uplugin @@ -17,11 +17,12 @@`:
      ```diff
                "Type": "Runtime",
                "LoadingPhase": "Default",
                "PlatformAllowList": [
                   "Win64",
                   "Mac",
      -            "Android"
      +            "Android",
      +            "Linux"
                ]
             },
             {
                "Name": "OnlineSubsystemEOSPlus",
                "Type": "Runtime",
      ```

   1. Copy and rename the **MacEOSHelpers.h** file from **\Engine\Plugins\Online\OnlineSubsystemEOS\Source\OnlineSubsystemEOS\Private\Mac**

      Rename the file to `LinuxEOSHelpers.h` and place it in a directory called `Linux`: `\Engine\Plugins\Online\OnlineSubsystemEOS\Source\OnlineSubsystemEOS\Private\Linux`

      > **Note:** The next step is in the game project itself and should be checked into perforce.

   1. Copy and rename the **WindowsEngine.ini** project configuration file from **\Echelons\Config\Windows\Custom\EOS**

      Rename the file to `LinuxEngine.ini` and place it in a directory called `Linux\Custom\EOS`: `\Echelons\Config\Linux\Custom\EOS`


## LyraGameEOS Configuration Notes

Lyra Starter Game is now set up for multiplayer testing with EOS.


# Configure Git

The project's source code and other distributable text-based files are tracked by Git, to facilitate collaboration on GitHub.

## Objectives

- Create local Git repository
- Configure local Git username, email, and settings
- Create `.gitignore`
- Create `.gitattributes`
- Create `README.md`
- Add and commit all files
- Create public Git repository on GitHub
- Push to GitHub
- Reconcile `.git/` and submit to Perforce depot


## Prerequisites

- [Git for Windows](https://git-scm.com/download/win)
- [GitHub user account](https://github.com/join)


## Procedure

1. ### Create local Git repository

   1. Open **Git GUI** from the Windows Start Menu

      > ![image](https://user-images.githubusercontent.com/22458343/221390396-d08f9ab0-b401-4b87-93f8-e1d6ba6f3695.png)
      >>>> ---

   1. Click **Create New Repository**

      > ![image](https://user-images.githubusercontent.com/22458343/221390451-c6d70252-44f7-4356-86ca-f2591b7537e9.png)
      >>>> ---

   1. Select the project directory `C:/UnrealEngine/Echelons`

      > ![image](https://user-images.githubusercontent.com/22458343/221390463-2f6dc051-4c71-41bc-8072-0c3c5b6cae76.png)
      >>>> ---


1. ### Configure local Git username, email, and settings

   1. Open Git Gui Options via **Edit -> Options...**

      > ![image](https://user-images.githubusercontent.com/22458343/221390507-f05bc86e-1b5f-4ee0-bea8-d8d52b4fdb8c.png)
      >>>> ---

   1. Enter GitHub Username and the *private email address provided by GitHub*

      > ![image](https://user-images.githubusercontent.com/22458343/221390532-8a111de6-5c96-4df7-98e5-213c5a0b4357.png)
      >>>> ---
      > **Note:** Do not put a real email address unless absolutely certain this is the correct choice — use the GitHub-provided email instead.

      > ![image](https://user-images.githubusercontent.com/22458343/221390649-da36995c-6d88-416c-b5cd-afee36cd9073.png)
      >>>> ---
      > **Note:** Locate this on the GitHub website under **Settings -> Emails -> Keep my email addresses private** 

      > ![image](https://user-images.githubusercontent.com/22458343/221390713-3d7c1558-9161-4d5e-b8c6-6a493b0796d8.png)
      >>>> ---
      > **Note:** Find the email address ending with `@users.noreply.github.com` next to the checkbox option to enable private email addresses.

   1. In a terminal, run the following command to ensure that EOL characters are never adjusted automatically

      ```
      git config --global core.autocrlf false
      ```

      > **Note:** This sets the option globally for all git repositories on the computer.

      > ![image](https://user-images.githubusercontent.com/22458343/225173250-b570ceed-610c-419d-98b6-3f0a91a9fcb5.png)
      >>>> ---
      > **Note:** This option can be set when git is first installed.



1. ### Create `.gitignore`

   1. In the project root directory `C:\UnrealEngine\Echelons`, create a `.gitignore` file

      ```
      # Lyra Starter Game project directories
      /Binaries/
      /Build/
      /Config/
      /Content/
      /DerivedDataCache/
      /Intermediate/
      /Platforms/
      /Plugins/AsyncMixin/
      /Plugins/CommonGame/
      /Plugins/CommonLoadingScreen/
      /Plugins/CommonUser/
      /Plugins/GameFeatures/ShooterCore/
      /Plugins/GameFeatures/ShooterExplorer/
      /Plugins/GameFeatures/ShooterMaps/
      /Plugins/GameFeatures/ShooterTests/
      /Plugins/GameFeatures/TopDownArena/
      /Plugins/GameplayMessageRouter/
      /Plugins/GameSettings/
      /Plugins/GameSubtitles/
      /Plugins/LyraExampleContent/
      /Plugins/LyraExtTool/
      /Plugins/ModularGameplayActors/
      /Plugins/PocketWorlds/
      /Plugins/UIExtension/
      /Saved/
      /Source/

      # Visual Studio files and directories
      /.vs/
      *.sln
      .vsconfig

      # Perforce ignore file
      .p4ignore

      # Bnary file formats
      *.exe
      *.dll
      *.lib
      *.app
      *.dylib
      *.stub
      *.ipa
      *.so
      *.pdb
      *.uasset
      *.umap
      *.upk
      *.udk
      *.ubulk
      *.png

      # Directories always ignored anywhere
      **/ArtSource/
      **/Binaries/
      **/Intermediate/
      ```

      > **Note:**
      > 
      > This will ignore the initial contents of the Lyra Starter Game project. This `.gitignore` file will need to be kept up to date to ignore specific content as it is added to the project. See Git Configuration Notes later in this document.


1. ### Create `.gitattributes`

   1. In the project root directory `C:\UnrealEngine\Echelons`, create a `.gitattributes` file

      ```
      #
      # This file contains rules that control how Git handles binary and text files, including line endings
      #


      # Make sure Windows batch files preserve CR/LF line endings, otherwise they may not be able to execute.  Windows
      # batch files require a CR/LF for labels to work properly, otherwise they may fail when labels straddle 512-byte
      # block boundaries.  This is important when files are downloaded through a zip archive that was authored on a
      # Linux machine (the default behavior on GitHub)

      *.bat eol=crlf
      *.sh eol=lf
      ```

      > **Note:** This file is identical to the one found in the Unreal Engine source code repository.


1. ### Create `README.md`

   1. In the project root directory `C:\UnrealEngine\Echelons`, create a `README.md` file

      ```
      # Echelons of Deception and Survival

      This is the official GitHub repository for the above-titled game.

      Issue tracking, source-code version control, pull-requests, SDK (binary distributable asset) releases, and Wiki documentation are conducted here.
      ```

      > **Note:** This file is just a placeholder and will later be used to describe the project to new visitors on GitHub.


1. ### Add and commit all files

   1. In a terminal with the present working directory set as the project root `C:\UnrealEngine\Echelons`, run the following commands to stage all files and commit them locally

      ```
      git add -A
      git commit
      ```

      > **Note:**
      > 
      > A text editor will appear — enter a commit message, save the file, and close the text editor window.
      > 
      > Ensure that only the three files that were just created have been staged for commit.


1. ### Create public Git repository on GitHub

   1. Click the `+` icon next to the user profile picture in the top right corner of the GitHub website and select **New repository**

      > ![image](https://user-images.githubusercontent.com/22458343/221389428-0aabc88a-4dc1-4734-804f-e80617048891.png)
      >>>> ---

   1. Name the repository and accept the defaults

      > ![image](https://user-images.githubusercontent.com/22458343/221389731-84e8a90b-1bd9-4acd-8484-ddbb3e41d8d9.png)
      >>>> ---
      > **Note:** Do not add any of the files or license options listed under **Initialize this repository with** — import the existing repository instead.


1. ### Push to GitHub

   1. In a terminal, run the following commands to add the GitHub repo

      These commands will add the GitHub repository as a remote tracked repository, ensure the current branch is named `main`, and then push the files to GitHub.

      ```
      git remote add origin https://github.com/n8bot/Echelons.git
      git branch -M main
      git push -u origin main
      ```

      > **Note:** 
      > 
      > Replace `n8bot` with the GitHub username and `Echelons` with the project/repository name as shown on the GitHub page.
      > 
      > Git credential manager, or some other form of authentication, needs to already be configured. See [GitHub Documentation — **Caching your GitHub credentials in Git**](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git).


1. ### Reconcile `.git/` and submit to Perforce depot

   Every time changes are pushed to the GitHub repository, the Perforce depot should have the `.git/` folder reconciled and submitted. This must always be done after pushing to GitHub — the Git repo must be in a finalized state before submitting to Perforce, to avoid multiple unnecessary changelists.

   > **Note:** Some care and attention should be paid to the state of the Git repo when submitting to the Perforce depot — cleaning, compressing, etc. While not critical, this can help prevent bloating of the perforce depot versioned files.

   1. In P4V, right-click on the empty area of the **Workspace** tab and choose **Filter Workspace Tree -> Show Hidden Files**

      > ![image](https://user-images.githubusercontent.com/22458343/221394199-322e88ba-e85e-4739-8ca7-b103cc3ab3e5.png)
      >>>> ---

   1. Right-click the `.git` directory, which is now visible, and choose **Reconcile Offline Work...**

      > ![image](https://user-images.githubusercontent.com/22458343/221394165-4e1d3d93-7340-44df-8e35-89218b93d379.png)
      >>>> ---

   1. Submit the changelist to the depot


## Git Configuration notes

The Unreal Engine source code is already tracked by a Git repository, and the project folder is contained within this repository — there are now nested Git repositories.

Visual Studio 2022 17.4+ supports multiple git repositories in a convenient manner, so changes may be pushed to the project repo only, when using the engine source. However, when working in Visual Studio with the project-only `Echelons.sln`, the engine-repo is not of any concern anyway.

As content is added to the project, it will be important to update the `.gitignore` file to properly exclude all binary content, and any non-distributable text files. This can help crafting an ignore list for the SDK streams (see later sections of this document). SDK streams can mirror `.git/` and source code for convenience — no need for SDK users to also pull from github. The `.gitignore` file needs to be updated to ignore all binary assets, while the SDK ignore needs to be updated to ignore only un-distributable binary assets.


# Working with the Project

The project is ready to use. There are several main project task roles that will work with the project.

1. **Maintainer**
1. **Developer**
1. **Designer**

The roles can be placed on a table of environment setup combinations as follows:

|                           | UE Source | Launcher Engine |
| ------------------------: | --------- | --------------- |
|    **With Visual Studio** | Maintainer | Developer      |
| **Without Visual Studio** |           | Designer        |

The main methods of interaction can be seen in these ways:

1. Content-Creation
   1. Development (C++)
   1. Design (Binary Art)
1. Distribution
   1. Packaging with EOS Online Subsystem
   1. Packaging with Null Online Subsystem

These interaction methods can be achieved with the environment setup combinations as follows:

|                           | UE Source | Launcher Engine |
| ------------------------: | --------- | --------------- |
|    **With Visual Studio** | **- Packaging with EOS** *or* null subsystem<br />- Development *and* Design (C++/Binary Art) | - Packaging with null subsystem *only*<br /> **- Development *and* Design (C++/Binary Art)** |
| **Without Visual Studio** |           | **- Design *only* (Binary Art)** |

> **Note:** Items above in bold mark the primary purposes of that environment setup combination. 

The project can be opened in Visual Studio and Unreal Editor in the following ways according to environment setup combination:

|                           | UE Source | Launcher Engine |
| ------------------------: | --------- | --------------- |
|    **With Visual Studio** |  Open `UE5.sln` in Visual Studio, then press Debug/Play to Open Unreal Editor | Open `Echelons.sln` in Visual Studio, then press Debug/Play to Open Unreal Editor |
| **Without Visual Studio** |           | Open Unreal Editor directly by double-clicking `Echelons.uproject` in Windows Explorer |

The project can also be opened in Unreal Editor directly, by passing the `Echelons.uproject` path and filename to the desired `UnrealEditor.exe` (either UE source-built or launcher engine).

A Windows shortcut would have something similar to this as the target:
```
"C:\Program Files\Epic Games\UE_5.1\Engine\Binaries\Win64\UnrealEditor.exe" C:\UnrealEngine\Echelons\Echelons.uproject
```

## Objectives

**Immediate Procedures**

- Install EOS Dev Auth Tool
- Test EOS multiplayer in-editor

**Ongoing Procedures**

- Package EOS build for Windows
- Package EOS build for Linux
- Update and merge upstream changes to Lyra
- Slip-stream in between mainline and Lyra to make portable changes to Lyra
- Create virtual stream to limit scope with mainline-only workflow
- Package release builds
- Create virtual stream for zipping SDK of sharable binary assets


## Prerequisites

- Epic Games Launcher
  - Epic Games user account
- Unreal Engine From Epic Games Launcher
- Unreal Engine Source (if packaging nightly or release builds)
- VS 2022 (if packaging nightly or release builds)
- P4V and perforce server setup like in this doc


## Immediate Procedures

The following are important procedures for setting up the testing and development environment.

1. ### Install EOS Dev Auth Tool

   1. In Windows Explorer, navigate to `C:\UnrealEngine\Engine\Source\ThirdParty\EOSSDK\SDK\Tools`, open the file `EOS_DevAuthTool-win32-x64-1.1.0.zip`, and extract its contents into any location

      > ![image](https://user-images.githubusercontent.com/22458343/217639935-848b52cc-f757-491a-aa69-b624a6fd5283.png)
      >>>> ---
      > **Note:** This is a portable application and can be run from any location with appropriate privileges — no installation needed


1. ### Test EOS multiplayer in-editor

   Follow the directions from the section **Testing EOS in an Editor Build** in [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine).

   Play-in-Editor EOS multiplayer testing can be achieved as follows, depending on the environment setup combination:

   |                           | UE Source | Launcher Engine |
   | ------------------------: | --------- | --------------- |
   |    **With Visual Studio** | Add EOS arguments to UnrealVS toolbar (`UE5.sln`) |Add EOS arguments to UnrealVS toolbar (`Echelons.sln`) | 
   | **Without Visual Studio** |           | Add EOS arguments to Windows `UnrealEditor.exe` shortcut

   With any environment setup/combination, when launching the game in-editor as **Standalone Game**, the EOS arguments can be passed in editor preferences: **Edit -> Editor Preferences...** navigate to the **Level Editor -> Play** section, and find **Play in Standalone Game -> Command Line Options**.

   > **Note:** When testing the null subsystem, no special procedures or arguments are required.

   For initial testing, open either `.sln` file in Visual Studio.

   1. In the UnrealVS toolbar Command-line box enter the following arguments and click the debug play button

      ```
      -game -customconfig=EOS
      ```

      > ![image](https://user-images.githubusercontent.com/22458343/217646107-8dd3ddba-bff0-4ad9-8b74-58f75fbb1615.png)
      >>>> ---
      > **Note:** This will result in an expected **Login Failure** dialog upon entering the Lyra Main Menu.

   1. Close Lyra and the Unreal Editor, run the Developer Authentication Tool from the previous step, and enter port `6666`

   1. Click login, authenticate with the primary Epic Games account, and name the credential

   1. Repeat authentication with the secondary Epic Games account

   1. Back in Visual Studio, in the UnrealVS Command-line, add the following arguments while replacing `Player1` with the named credential for the primary Epic Games account

      ```
      -AUTH_LOGIN=localhost:6666 -AUTH_PASSWORD=Player1 -AUTH_TYPE=developer
      ```

      > **Note:** Also keep the `-game -customconfig=EOS` argument.

   1. Click the debug play button to launch Lyra with the primary account logged-in

   1. Start an online game in Lyra

   1. Keep Lyra open, go back to Visual Studio, and from the VS main menu bar select **Debug -> Detach All**

   1. Replace the credential name from the `-AUTH_PASSWORD` part of the argument in the UnrealVS Command-line with the credential name given to the secondary Epic Games account

   1. Click the debug play button to launch Lyra with the secondary account logged-in

      > **Note:** There will be two game windows open.

   1. Browse for the session hosted by the primary account and join

   1. Pew pew


## EOS Authorization Notes

Using the `AccountPortal` method of authentication will allow a user to login to their Epic Games account from directly within the game executable if they do not wish to use the EOS Dev Auth Tool. They will need to log in each time the game is launched.

To use the AccountPortal method, instead of passing the `-AUTH_LOGIN=localhost:6666 -AUTH_PASSWORD=Player1 -AUTH_TYPE=developer` arguments to the executable, pass the following argument only, **excluding** the `-AUTH_LOGIN` and `-AUTH_PASSWORD` arguments altogether:

```
-AUTH_TYPE=accountportal
```

See [Unreal Engine Documentation — **The EOS Online Subsystem (OSS) Plugin**](https://docs.unrealengine.com/online-subsystem-eos-plugin-in-unreal-engine/) for more information.


## Ongoing Procedures

The following procedures are meant to demonstrate how these actions would be performed as they become necessary — do not perform these actions now.

A release-type stream is used to hold the Lyra Starter Game, which can be merged back into the project as Lyra is updated by Epic. Merging `lyra` down into `mainline` is also how `mainline` is initially populated.

An intermediate stream can be slipped in-between `mainline` and `lyra`, if any changes made to the Lyra Starter Game itself are intended to be pushed upstream, or re-used in other projects.

A continuous-delivery-via-mainline model is used — with a single mainline branch being the only working stream. All submissions to the game project are directed to mainline. See [YouTube: GDC — **Adopting Continuous Delivery (In Sea of Thieves)**](https://youtu.be/cKfz2nEgaX8) for a general ideology. Virtual Streams can be used to limit scope for different disciplines i.e. design, dev, etc.

Nightly releases can be made directly from mainline. Cycle EOS artifact of mainline after doing so — in-editor artifact is always ahead of (newer than) nightly artifact. Nightly users play with former in-editor artifact.

> **Note:** For more information about using the EOS Deployments, see [Epic Developer Resources Documentation — **Product, Sandbox, and Deployment IDs**](https://dev.epicgames.com/docs/en-US/dev-portal/product-management) and [Unreal Engine Documentation — **The EOS Online Subsystem (OSS) Plugin**](https://docs.unrealengine.com/5.1/en-US/online-subsystem-eos-plugin-in-unreal-engine/)

Full release-type streams are copied up to make a full branched stream. The EOS Artifact is changed for each release — not part of the nightly/editor cycle — the release artifacts will have never been used in-editor or for nightly builds. Small patch changes can be made to releases in rare circumstances, in which case the artifact can remain the same and the same stream can be reused. A release stream is major.minor — a patch can be done from the previous major.minor stream. Any resulting bugfixes or changes need to be carefully manually merged — editing the stream spec to allow this, careful not to merge the release EOS artifact. Ideally, bugfixes are just done on `mainline` and put into the next release, but sometimes a patch might be desirable. This will be done on a manual case-by-case basis.

> **Note:** Client compatibility is very sensitive to any changes in packaged content. Any time a release stream is used to create a patch for an existing release, a new EOS artifact ***must*** be cycled in.

A virtual stream for SDK export limits the scope of mainline or a release stream, to facilitate easy zipping up of the binary assets (along with the code and git repos — everything that *can* be shared) in the true state of the stream at the time the nightly or release build was made. (Nightly is less reliable, because theoretically some changes might be made to depot if not careful but just be careful to export SDK at the right time, without getting latest.). The SDK streams can be cycled similar to the EOS artifact. Update the nightly SDK virtual stream as content is added to the project, then cycle that stream in for the release build. That SDK stream now becomes attached to that releases stream, while a new one is copied over for a new nightly sdk stream.

1. ### Package EOS build for Windows

   Find the **Packaging LyraGameEOS** section in [Unreal Engine Documentation — **Using Lyra with Epic Online Services**](https://docs.unrealengine.com/using-lyra-with-epic-online-services-in-unreal-engine).

   > **Note:** Packaging the game with EOS, or as a dedicated server, requires doing so from the UE source build.

   1. Totally clean the perforce workspace (do not apply p4ignore when cleaning)

      > **Note:**
      > 
      > It is a good idea to make a new workspace just for nightly/weekly packaging. This way, the binaries and intermediate files can be carried over to save time, and then cleaning the workspace is not necessary.
      > 
      > A third maintainer workspace could be created when packaging full release builds, too, so that the nightly/weekly intermediate files are retained for maximum time savings.

   1. Run `GenerateProjectFiles.bat` from `C:\UnrealEngine`

      > **Note:** This must be done when building from source, because the `Intermediate/` project files submitted to the depot are generated from the launcher engine build.

   1. Open `UE5.sln` into Visual Studio

   1. Remove the added arguments to the UnrealVS Command-line so it shows only the project name

      > ![image](https://user-images.githubusercontent.com/22458343/217667763-852fab23-4093-4aee-b545-092774770f9e.png)
      >>>> ---

   1. Click the debug play button to open the project in Unreal Editor

   1. In Unreal Editor, click the **Platforms** dropdown toolbar button above the main viewport, and choose **Windows -> LyraGameEOS** to select the **BUILD TARGET** 

   1. From that same **Platforms** menu, select **Windows -> Package Project** and choose a destination directory

      > **Note:** 
      >
      > Building a full release for distribution requires additional steps and possibly also modification to project files themselves. See instructions later in this document.
 
      > If packaged builds are launched from the Epic Games Launcher (in the future, published), the user credentials and authentication method will be passed to the game executable automatically. In order to pass credentials from the EOS Dev Auth Tool, supply the following arguments to the game executable, as with the in-editor testing:
      > 
      > ```
      > -AUTH_LOGIN=localhost:6666 -AUTH_PASSWORD=Player1 -AUTH_TYPE=developer
      > ```
      > 
      > Replace `Player1` with the credential name given to an Epic Games account that is currently logged-in to the EOS Dev Auth Tool.
      > 
      > Optionally, use the `AccountPortal` method of authentication as described in the above section's notes instead of the EOS Dev Auth Tool.


1. ### Package EOS build for Linux

   1. Follow the same steps as above for packaging EOS build, but select **Linux** from the **Platforms** menu instead of Windows

      > **Note:** The EOS Dev Auth Tool does not come pre-compiled for Linux. Users wishing to test multiplayer on Linux using a packaged build of the project should use a different authentication method, or can run the DevAuth server from a Windows machine using the precompiled windows binaries found in the Unreal Engine source on GitHub.


1. ### Update and merge upstream changes from Lyra

   1. Switch the workspace to the `lyra` stream by dragging-and-dropping the workspace icon from `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/218383619-c18f119e-0f4a-4d22-95f2-c23603b49396.png)
      >>>> ---

   1. Delete the entire contents of the workspace directory from Windows Explorer

      > ![image](https://user-images.githubusercontent.com/22458343/218384455-96e047a2-3336-4953-bf6f-63ceb107b957.png)
      >>>> ---
      > **Note:** Some of these files are not in the `lyra` stream on the depot — they are user-specific temporary content that can be re-generated.

   1. Install the updated version of Lyra Starter Game from the Epic Games launcher into `LyraStarterGame` then move it into the workspace directory

      > ![image](https://user-images.githubusercontent.com/22458343/220196833-76df9b0b-329d-4d49-a59e-f1fdd85cd4fc.png)
      >>>> ---
      > **Note:** The destination directory needs to be empty.

      > ![image](https://user-images.githubusercontent.com/22458343/220197992-ed1b64e0-bad0-4c53-9818-d81975f6539b.png)
      >>>> ---
      
      > ![image](https://user-images.githubusercontent.com/22458343/218385619-5b19b14d-7c27-4fc9-833d-e8186204c39b.png)
      >>>> ---
      > **Note:** The empty `LyraStarterGame` directory can be deleted after the contents are moved.

   1. Select **Reconcile Offline Work** from the menu after right-clicking the workspace root

      > ![image](https://user-images.githubusercontent.com/22458343/218385874-90420e3e-a757-47a4-a572-9c9588cb4a94.png)
      >>>> ---
      
      > ![image](https://user-images.githubusercontent.com/22458343/220198463-956b1995-fcb9-4417-9367-72a8ca5aa921.png)
      >>>> ---
      > **Note:** No `.p4ignore` file exists in this stream, so all content from the LyraStarterGame project will be added — including the `Binaries/`, `Intermediate/`, and `DerivedDataCache/` directories.

   1. Submit the default changelist
      
      > ![image](https://user-images.githubusercontent.com/22458343/218386504-1e3e82d4-9374-4670-a4de-5ecf33a5c0da.png)
      >>>> ---

   1. Switch the workspace to the `mainline` stream, double-click on the `lyra` stream, and click **Merge changes** to merge down the update

      > ![image](https://user-images.githubusercontent.com/22458343/220200324-ff3ebb74-16f1-49b1-ad3b-a27ac32e9886.png)
      >>>> ---
      > **Note:** The green arrow and line indicates that changes are available for merge.

      > ![image](https://user-images.githubusercontent.com/22458343/220200636-d192520d-1859-4080-a5a2-d18db712e695.png)
      >>>> ---
      > **Note:** Click **Cancel** if this notification is received. The workspace has not been switched to the `mainline` stream. Do it now — a new workspace must not be created.

   1. Check the box for **Automatically resolve files after merging**, accept the defaults (no merging), then click **Merge**

      > ![image](https://user-images.githubusercontent.com/22458343/218387299-75d04495-eb3f-4c1e-bbb9-c4128ab1e36f.png)
      >>>> ---

   1. Some conflicts will arise — click **OK**

      > ![image](https://user-images.githubusercontent.com/22458343/218387443-dede939f-8016-47e5-9e50-f0aeb2fba7d8.png)
      >>>> ---

      Find the referenced changelist, right-click, and select **Resolve Files...**.

      > ![image](https://user-images.githubusercontent.com/22458343/218387896-53d5c488-13ff-4013-af17-fcc3ed48d49a.png)
      >>>> ---

   1. Choose **Automatic resolve (allow merging)** this time, then click **Auto Resolve**

      > ![image](https://user-images.githubusercontent.com/22458343/218388053-5aa5abac-b639-4e92-a0d0-ae256b47c494.png)
      >>>> ---

   1. At least one conflict will remain — switch to the **Interactively resolve files one at a time** mode, then click **Run Merge Tool**

      > ![image](https://user-images.githubusercontent.com/22458343/218388101-9f071da3-16fb-467c-aebc-9437628301f2.png)
      >>>> ---

   1. The Merge Tool window will appear — select which version of the change to use by clicking on the corresponding icon in the top left

      > ![image](https://user-images.githubusercontent.com/22458343/218389431-a172ce6b-364f-4513-ab5a-6c6a030e140a.png)
      >>>> ---

      Click **Yes**.

      > ![image](https://user-images.githubusercontent.com/22458343/218389496-4a47bc62-81db-439c-a8f4-0367e472d762.png)
      >>>> ---

      Click save and close the merge tool.

      > ![image](https://user-images.githubusercontent.com/22458343/218389550-471719e0-46a9-447c-a1c9-4222f246fc0b.png)
      >>>> ---

      Click **Yes**.

      > ![image](https://user-images.githubusercontent.com/22458343/218390599-61cb891e-b9ba-48c7-ba9c-aa1d7a2d6a89.png)
      >>>> ---

   1. Submit the changelist

      > ![image](https://user-images.githubusercontent.com/22458343/218390317-2f293202-7db8-4c71-aa25-eb2b563b4c98.png)
      >>>> ---


1. ### Insert stream in between `mainline` and `lyra` to make portable changes to Lyra Starter Game

   If changes need to be made to Lyra Stater Game, and they are suitable for submitting as a pull request to Epic Games, or for use in other projects, it might be a good idea to make those changes in an intermediate stream between `lyra` and `mainline`.

   1. Create a new release-type stream as a child of `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/218400016-554ce234-7a75-4f84-8241-668ecc0687da.png)
      >>>> ---

      Name it `lyra-custom`, ensure the box for **Branch files from parent stream on creation** is **unchecked**, and set **Change propagation** as allowed **To parent** *only*. Accept other defaults.

      > ![image](https://user-images.githubusercontent.com/22458343/220214620-0888794e-5862-4bb9-87be-19e2e92e9179.png)
      >>>> ---
      > **Note:**
      > 
      > Optionally, on the **Advanced** tab, **check** the boxes for **Locked** and **Submitting files to the stream restricted to stream owner**. When using the continuous-deployment-via-mainline model, this is a good practice, to avoid inadvertent changes.

      > In order to see the newly-created stream in the Stream Graph, check the box for it, and click **Apply**

   1. Reparent the `lyra` stream onto `lyra-custom` from the Stream Graph by clicking `lyra` and dragging-and-dropping it ontop of `lyra-custom`

      > ![image](https://user-images.githubusercontent.com/22458343/218401877-f4d32d34-c894-461f-b473-b8bd2e3f8577.png)
      >>>> ---

   1. Switch the workspace to the new `lyra-custom` stream

      Click **Yes** when asked to get latest.

      > ![image](https://user-images.githubusercontent.com/22458343/220247539-0e019b58-dbc4-45a4-a844-cccf0b18224e.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218402248-98e0027f-31e1-4c0a-85fa-5013ca49decf.png)
      >>>> ---
      > **Note:** There might be errors about clobbering time — **check** the box for **Ignore additional errors** and click **OK**.

   1. Click **Get latest** again to try and fore Perforce to refresh and delete the old stuff

      > ![image](https://user-images.githubusercontent.com/22458343/218402434-01356eb9-9379-4a65-98be-0490db548a5e.png)
      >>>> ---

      Click **Continue** when asked to delete the files.

      > ![image](https://user-images.githubusercontent.com/22458343/218402506-0d7edda1-d23f-478b-8296-eca9e41f20b9.png)
      >>>> ---

   1. Merge down the `lyra` stream to populate the `lyra-custom` stream with the current version of lyra

      > ![image](https://user-images.githubusercontent.com/22458343/218403024-fe474699-d3f1-43ae-a626-e6a117c61990.png)
      >>>> ---
      > **Note:** Double-click the `lyra` stream to bring up the **Merge Changes** option.

      > ![image](https://user-images.githubusercontent.com/22458343/218403262-1df93bbb-5521-4a8d-9085-62a2bb3a1429.png)
      >>>> ---

   1. Submit the changelist

      > ![image](https://user-images.githubusercontent.com/22458343/218404083-9ea46c30-1ee7-4535-ae4d-d54dbbc6c047.png)
      >>>> ---

   1. Modify a file

      > ![image](https://user-images.githubusercontent.com/22458343/218404309-409576a3-081b-45f1-8082-50382ec607d6.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218404423-f8a376f7-2d10-433c-9d63-51dc7ae1b952.png)
      >>>> ---

   1. Merge down to `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/218404744-1d2d3008-acf5-4eea-88e9-c6f88edeafea.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218404895-3dbfc4a6-da18-4878-9760-ee8e7bd9bd59.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218405137-62ae3426-ae10-4628-ae5f-9702a19011a1.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218405284-6837e71e-1cc5-4f28-ab64-52133fd3399f.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218405463-fb1a113f-77ee-4f24-895e-b05e3e3777a1.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218405501-584942cb-6bd9-4c14-8246-1216f444dda7.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/218405571-3227a00d-696d-49cc-9519-58383e7f16ad.png)
      >>>> ---


1. ### Create virtual stream to limit scope with mainline-only workflow

   Use virtual streams to provide restricted views for different disciplines, such as excluding source code from design streams.

   > **Note:** Virtual Streams submit files directly to their parent streams — no files are duplicated in the depot.

   1. Create a virtual stream as a child of the `mainline` stream

      > ![image](https://user-images.githubusercontent.com/22458343/218406224-4e4e8355-28da-4075-acfa-bc7d97515b20.png)
      >>>> ---

      Name it something like `design`, and in the **Ignored** text area, define the ignore patterns to exclude from the view, e.g.:

      ```
      Source/...
      ```

      > ![image](https://user-images.githubusercontent.com/22458343/220214864-192b2226-0086-4ad4-9099-0074b29c0393.png)
      >>>> ---

   1. Switch the workspace to the new `design` stream
   
      > ![image](https://user-images.githubusercontent.com/22458343/218407774-006a048d-367f-472a-8a13-b4b477d962e2.png)
      >>>> ---

      Click **Yes** to get latest revisions.

      > ![image](https://user-images.githubusercontent.com/22458343/220247539-0e019b58-dbc4-45a4-a844-cccf0b18224e.png)
      >>>> ---
      > **Note:** All directories with the name `Source` and all of their contents are now ignored in the virtual stream view.


1. ### Package release build

   Release builds are made from fully-branched release-type streams, so that the exact state of the project is captured discretely. Small modifications needed — such as installing a different EOS artifact, or changing build/version info — can be made to this stream with no intention of merging down. In rare circumstances, small patches can be submitted directly to a release stream and then can be considered for manually-overridden merge-down by the project maintainer.

   The release streams continue to exist as long as they are needed to reference. Once the release has reached end-of-life, the decision can be made to remove the stream or not and/or obliterate its files from the depot.

   Each time a `<major>.<minor>` release is prepared, a new stream is made: `1.0`, `1.1`, `1.2`, `1.3`, etc. 

   1. Create a new release-type stream as a child of `mainline`

      > ![image](https://user-images.githubusercontent.com/22458343/218408980-8466ad16-b318-4fff-ba4b-d54dc06e019b.png)
      >>>> ---

      Name it something like `release-0.1`, **check** the box for **Branch files from parent stream on creation**, and disable all **Change propagation** — **uncheck** both **To parent** and **From parent**.

      On the **Advanced** tab, **check** the boxes for **Locked** and **Submitting files to the stream restricted to stream owner**.

      > ![image](https://user-images.githubusercontent.com/22458343/220215121-fefe2360-6c65-46be-a914-b2b876909d99.png)
      >>>> ---

   1. Switch the workspace to the new release-type stream
   
      > ![image](https://user-images.githubusercontent.com/22458343/218410118-447a88a4-30a9-4446-b237-c2afe8d9d3bf.png)
      >>>> ---

   1. Totally clean the perforce workspace (do not apply p4ignore when cleaning)

   1. Run `GenerateProjectFiles.bat` from `C:\UnrealEngine`

      > **Note:** This must be done when building from source, because the `Intermediate/` project files submitted to the depot are generated from the launcher engine build.

   1. Make any changes that need to be made for release, and submit them directly to the release stream — changes such as EOS artifact rotation or version identification.

   1. Build the project from UE source

   1. Before packaging, when everything is ready to package, reconcile the workspace and submit changes

      This ensures that the release stream left in the minimal state to commence packaging, without the added bloat of the resulting generated content.

      > **Note:** Submit `Binaries/` (including from all plugins), `Build/`, `Intermediate/`, and optionally `DerivedDataCache/` — anything generated in preparation for the packaging.

   1. Package the game, then clean the workspace if desired

      > **Note:** Do not submit any resulting files after packaging is performed.


1. ### Create virtual stream for zipping SDK of sharable binary assets

   The binary assets of the game project are not stored in the public GitHub repo. Instead, they are packaged into a `.zip` file for distribution to outside collaborators via GitHub Releases.

   These binary asset SDKs need their scope filtered to prevent the distribution of content contrary to the license agreement of said content. Instructions will be provided to outside collaborators on how to reproduce the project's binary asset contents — installing Lyra from the launcher, acquiring free marketplace content, creating and acquiring the MetaHumans.

   1. Create a new virtual stream as a child of the release-type stream

      > ![image](https://user-images.githubusercontent.com/22458343/218410878-aa85571d-d0e1-40d4-8e6e-e57b7ac29294.png)
      >>>> ---

      Lock the stream, and add share paths only to the content that should be distributed via the SDK.

      > ![image](https://user-images.githubusercontent.com/22458343/220215277-ebb6ae4e-2265-45af-819e-c5fcf132dd4f.png)
      >>>> ---

      > ![image](https://user-images.githubusercontent.com/22458343/220215524-c4e08851-fac1-4d18-a1eb-ab769b1bfc65.png)
      >>>> ---

      The same virtual SDK stream can be used to zip an SDK from `mainline` for nightly builds. It might be best to keep these attached to their respective release-type stream, to enhance record-keeping. They could be named to specify exactly which release they belong to — `SDK-0.1`, `SDK-0.2` `SDK-nightly`, etc.

      The paths that are shared in the SDK will need to be manually updated as content that needs to be shared is added to the project.

      Nightly SDK specs could be updated, then copied to the release SDKs

      > ![image](https://user-images.githubusercontent.com/22458343/218411557-a03df536-028e-457b-adeb-fa5dc182edb2.png)
      >>>> ---


## Stream Notes

Make sure to clean the workspace when switching streams, and be aware of what the .p4ignore is doing. `DerivedDataCache` and `Saved` directories are ignored, so they will not be cleaned. To clean those workspace directories, disable p4ignore for the reconcile/clean.

When building binaries for individual use or for checking-in, always start with a perfectly cleaned workspace — including cleaning the `DerivedDataCache` and `Saved` directories. Building from source and from launcher engine require different intermediate files, so the `GenerateProjectFiles.bat` file needs to be run to build from source.

The `DerivedDataCache` checked into the depot is from stock Lyra. Never check-in any other DDC unless there is an explicitly known reason. `Binaries/`, `Build/` and `Intermediate/` directories will be carefully managed — built and submitted only from clean/reconciled states.

Be very careful about what is checked-into the depot. Never submit binaries, build, or other important files unless absolutely certain it is the correct time to do it.


# Final Notes

The Git repo for the UE source will now have untracked files and folders from the project. There is no need to fork the UE source repo on GitHub, or to push any of these changes to keep (except possibly the Linux EOS configuration changes). You may disregard them, or add the project folder to the UE source `.gitignore`

`GenerateProjectFiles.bat` needs to be run when new content is added to the project, in order for them to appear in VS 2022 solution explorer.

Perforce stores all text files with only LF (Linux-style) line endings. They are automatically converted to the client's OS style when syncing. This is something to be aware of.
