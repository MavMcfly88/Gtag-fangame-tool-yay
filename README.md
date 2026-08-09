YellowwallGT's GTag Configer

A setup tool made to make starting a Gorilla Tag fangame in Unity way faster.

If you've made GTAG fangames before, you probably know how annoying making a new project can be. You make the Unity project and then spend forever installing packages, changing XR settings, importing starter assets, setting up controller presets, switching Android settings, fixing project validation stuff, and doing a bunch of other things before you can even start working on the actual game.

I got tired of doing the same setup every time I made a new project, so I started making this.

YellowwallGT's GTag Configer is mainly made for Gorilla Tag fangame development. You give it a Unity project and it handles a bunch of the boring setup automatically.

Instead of having to remember every setting every time, the goal is basically:

> Create project → run Configer → start making your game.

---

# What is this?

YellowwallGT's GTag Configer is a Windows program that configures a Unity project for Gorilla Tag-style VR development.

This is NOT a Gorilla Tag mod menu and it does not modify the real Gorilla Tag.

It's meant for people making their own Gorilla Tag fangames/projects in Unity.

The program edits your Unity project's settings and creates an Editor setup script that finishes parts of the configuration from inside Unity.

The main reason I made it was because I kept having to do basically the exact same setup every time I made another GTAG project.

Doing it manually isn't impossible, it's just annoying.

There are a lot of little settings that are easy to forget too. Sometimes you don't notice you missed one until you build the game and something doesn't work.

This tries to take care of that.

---

# Main Goal

The main goal of this project is to eventually make setting up a Gorilla Tag fangame almost completely automatic.

I want somebody to be able to make a fresh Unity project, run this program, select the project, and have most of the normal GTAG development setup already done for them.

There will probably always be some stuff you have to do yourself depending on your game, but the repetitive project setup shouldn't take forever.

The tool is still being worked on, so more setup stuff will probably be added over time.

---

# What It Currently Sets Up

The Configer currently handles a bunch of the basic Unity/XR setup.

This includes things like:

- XR Plug-in Management
- Unity Input System
- OpenXR
- Oculus XR Plugin
- XR Interaction Toolkit
- Active Input Handling
- PC XR settings
- Android XR settings
- OpenXR loader setup
- Oculus loader setup
- Android build settings
- IL2CPP
- ARM64
- XR Interaction Toolkit Starter Assets
- Starter Asset presets
- Controller preset filters
- Some Project Validation fixes

The program is supposed to do the repetitive setup so you can spend more time actually making the game.

---

# Packages

The Configer automatically makes sure the project has the packages it needs.

The current setup uses:

### XR Plug-in Management

Used by Unity to manage which XR providers/loaders are enabled for each platform.

The Configer creates/configures XR settings for both PC and Android.

### Input System

The newer Unity Input System is needed by a lot of the XR setup and XR Interaction Toolkit stuff.

The Configer also changes:

**Active Input Handling → Both**

This helps avoid problems with projects/assets that still expect the old input system while also using the new one.

### OpenXR

OpenXR is used for the PC side of the current setup.

The Configer attempts to enable the OpenXR loader for Standalone/PC.

### Oculus XR Plugin

The Oculus XR Plugin is used for the Android/Quest side of the setup.

The Configer attempts to enable the Oculus loader for Android.

### XR Interaction Toolkit

The XR Interaction Toolkit is installed along with its Starter Assets.

The Starter Assets include useful input actions and controller presets that would normally have to be imported manually through Unity's Package Manager.

---

# XR Setup

One of the main things this tool is supposed to save time on is XR configuration.

Setting up XR manually isn't that bad once you've done it enough times, but doing it again for every new project gets old really fast.

The Configer creates XR settings for:

## PC / Standalone

The PC side uses OpenXR.

The setup attempts to configure:

- XR initialized on startup
- OpenXR loader
- OpenXR settings
- Controller interaction profiles
- PC VR settings

The project is intended to work with common PC VR controllers.

The setup currently includes support/settings for controllers such as:

- Oculus Touch
- Valve Index

Some XR/OpenXR settings are still being worked on and may need to be checked manually depending on your Unity/OpenXR package version.

---

# Android / Quest

The Android side is mainly meant for Meta Quest builds.

The Configer creates Android XR settings separately from the PC settings.

This is important because Unity stores XR configuration per build target.

The Android setup includes things like:

- Oculus XR loader
- Android XR configuration
- Oculus settings
- Multi Pass rendering configuration
- Low Overhead Mode
- Optimize Buffer Discards
- Symmetric Projection
- Quest target devices
- IL2CPP
- ARM64

The goal is for the project to already be close to Quest-ready after the Configer finishes.

---

# Quest Devices

The Oculus configuration currently attempts to enable the Quest devices used by the project.

This includes:

- Quest 2
- Quest Pro
- Quest 3
- Quest 3S

Support can change depending on the Oculus XR Plugin version and Unity version.

---

# Android Build Settings

The Configer also changes some important Android player settings.

## Scripting Backend

The Android scripting backend is changed to:

**IL2CPP**

## Target Architecture

The target architecture is changed to:

**ARM64**

These are common settings needed when making modern Quest builds.

---

# XR Interaction Toolkit Starter Assets

The tool imports the **Starter Assets** sample from XR Interaction Toolkit.

Normally you would have to go into:

Package Manager  
→ XR Interaction Toolkit  
→ Samples  
→ Starter Assets  
→ Import

The Configer tries to handle this automatically.

The Starter Assets contain input actions and presets that are useful when setting up XR controllers.

---

# Preset Manager Setup

After importing Starter Assets, the Configer goes through the presets and adds them to Unity's Preset Manager.

This is another thing that's easy to forget when setting up a new project.

The controller presets also get filters.

For example, the right controller preset gets:

`Right`

and the left controller preset gets:

`Left`

Other XRI presets are left without those filters where appropriate.

This makes Unity automatically apply the correct controller preset when components are created.

---

# Project Validation

XR packages can add warnings and recommended fixes to Unity's Project Validation window.

The Configer attempts to automatically run fixes that Unity marks as safe to fix automatically.

You should still check:

**Edit → Project Settings → XR Plug-in Management → Project Validation**

after setup.

If Unity shows something that can't be automatically fixed, you may still need to fix that one manually.

---

# How It Works

The Configer isn't just a giant Unity package.

It works in two parts.

## Part 1 - Windows Configer

The Windows program gets the Unity project path and checks that it's actually a Unity project.

It looks for folders such as:

`Assets`

`Packages`

`ProjectSettings`

If those aren't there, the program won't treat the folder as a valid Unity project.

The program can then modify the project's package manifest and some project settings before Unity opens.

## Part 2 - Unity Editor Setup

Some Unity settings shouldn't just be edited as random text files.

For those settings, the Configer generates an Editor script inside the Unity project.

Unity compiles the script and the script uses Unity's own Editor APIs to configure the project.

The generated setup script handles things such as:

- XR settings containers
- XR managers
- XR loaders
- OpenXR
- Oculus
- Starter Assets
- Presets
- Validation

This lets the Configer do stuff that would normally require clicking through Unity's Project Settings windows.

---

# Using It

Using the Configer is pretty simple.

## 1. Make a Unity project

Create the Unity project you want to use for your fangame.

The tool has mainly been developed/tested around Unity 2022.3.

## 2. Close stuff you don't need

It's usually easiest to run the first part before doing a bunch of work in the project.

If Unity is already open, make sure you save your project.

## 3. Run YellowwallGT's GTag Configer

Open the Configer.

Windows may show a SmartScreen warning on unsigned builds.

Read the warning and only run software you got from the official project/release page.

## 4. Paste your Unity project folder

The program will ask for your Unity project folder.

Example:

`C:\Users\YourName\UnityProjects\MyGTagGame`

Use the actual project folder, NOT the Assets folder.

Correct:

`C:\UnityProjects\MyGame`

Wrong:

`C:\UnityProjects\MyGame\Assets`

## 5. Let the first setup finish

The Configer will update the project and prepare the Unity-side setup.

## 6. Open Unity

Open the same project in Unity.

Unity may spend some time:

- resolving packages
- importing packages
- compiling scripts
- refreshing assets

Let it finish.

Don't start deleting generated setup files while Unity is still working.

## 7. Check the Console

The setup script writes messages beginning with:

`[YellowwallGT]`

These messages show what part of setup is currently running.

If something goes wrong, the Console is one of the first places you should check.

---

# Example Console Messages

You may see messages similar to:

`[YellowwallGT] Starting full GTAG configuration...`

`[YellowwallGT] PC + Android XR settings created.`

`[YellowwallGT] PC OpenXR checked = True`

`[YellowwallGT] Android Oculus checked = True`

and eventually a setup complete message.

The exact messages can change between versions.

---

# IMPORTANT: This Is Still Being Developed

This tool is not finished.

Some Unity settings can be annoying to automate because Unity changes how certain XR settings are stored between package versions.

Something working perfectly on one package version does not automatically mean it will work exactly the same on another.

If you use this, CHECK THE SETTINGS AFTERWARD.

Especially check:

- XR Plug-in Management
- OpenXR
- Oculus
- Project Validation
- Player Settings
- Preset Manager

The goal is to automate all of this reliably, but until then you should still know what the program changed.

---

# Current OpenXR Note

OpenXR configuration is one of the parts still being worked on.

Depending on the current version, you may need to manually verify:

**Project Settings → XR Plug-in Management → OpenXR**

Make sure the settings you need for your project are actually selected.

For PC development, also check your controller interaction profiles.

If Oculus Touch or Valve Index isn't enabled when your project needs it, add the profile manually.

This is something I want the Configer to handle completely automatically eventually.

---

# Backups

Before changing important Unity settings, some parts of the Configer create backup files.

Still, I REALLY recommend using version control for any serious project.

Git is way better than relying on random backup files.

If you're working on a game you've spent months on, don't test a new Configer version on your only copy.

Make a backup or commit your project first.

---

# What This Tool Is NOT

This project is for making your own Unity VR/fangame projects.

It is NOT intended to:

- cheat in Gorilla Tag
- inject code into Gorilla Tag
- bypass Gorilla Tag systems
- modify Gorilla Tag servers
- give players unfair advantages
- make public lobby cheats
- steal game assets
- bypass bans
- bypass anti-cheat

It's a Unity development/setup utility.

The name "GTag Configer" comes from the fact that the setup is mainly designed around the type of Unity project commonly used for Gorilla Tag-style fangames.

---

# Why I Made It

I make VR/GTAG-style projects and got tired of doing the setup over and over.

Every new project would turn into:

"Okay install this."

"Now enable this."

"Wait, Android isn't configured."

"Now change this to IL2CPP."

"Forgot ARM64."

"Import Starter Assets."

"Why isn't the controller preset working?"

"Go back into Preset Manager."

"Why isn't OpenXR enabled?"

"Why is Project Validation mad?"

After doing that enough times I decided I wanted one program that handled as much of it as possible.

That's where this came from.

It started as something for my own projects, but if it becomes reliable enough I want other fangame developers to be able to use it too.

---

# Why Not Just Make a Unity Template?

A Unity template could definitely solve some of these problems.

The reason I wanted a separate Configer is because it can eventually work on projects that already exist too.

Instead of everybody having to start from my exact Unity template, the idea is that the program can configure the project you give it.

It also makes it easier to update individual setup steps later.

---

# Planned Stuff

There is still a lot I want to add.

Some things I'm looking at include:

- better OpenXR configuration
- more reliable interaction profile setup
- better Oculus settings detection
- better error reporting
- automatic checks after setup
- cleaner setup progress
- detecting incorrect package versions
- fixing more Project Validation issues
- checking Android build requirements
- checking Quest-compatible settings
- better recovery if Unity closes during setup
- better detection of already-configured projects
- skipping steps that are already correct
- easier updating
- more fangame-specific setup
- optional networking setup
- optional Photon setup
- project presets
- automatic scene setup
- player rig setup

Not all of these are guaranteed.

They're just things I want to experiment with as the project gets better.

---

# Setup Philosophy

I don't want the Configer to blindly destroy settings just because it expects something different.

The long-term goal is:

1. Check the current setting.
2. Leave it alone if it's already correct.
3. Change it if it needs changing.
4. Verify that Unity actually accepted the change.
5. Tell the user if something couldn't be configured.

That's especially important with Unity XR because some settings don't immediately exist in a completely fresh project.

The Configer sometimes has to wait for Unity to create or import something before it can continue.

---

# Unity Version

The Configer is primarily being developed around:

**Unity 2022.3 LTS**

Using another Unity version may work, but it isn't guaranteed.

Unity changes APIs and package compatibility between versions, especially XR-related APIs.

If you're using a completely different Unity version and something breaks, mention your exact Unity version when reporting the problem.

Example:

`Unity 2022.3.62f1`

is much more useful than:

`latest unity`

---

# If Something Breaks

First, don't panic and don't start randomly deleting XR folders.

Check the Unity Console.

Look for messages starting with:

`[YellowwallGT]`

If there's an error, copy the ENTIRE error.

For example, don't just report:

`it doesn't work`

Send something like:

`Assets/YellowwallSetup/Editor/YellowwallGTSetup.cs(197,20): error CSxxxx: ...`

The file, line number, and complete error make bugs way easier to fix.

Screenshots of the relevant Project Settings page also help.

---

# Reporting Bugs

If you report a bug, try to include:

- Unity version
- Configer version
- Windows version
- whether the project was brand new or existing
- the full Unity Console error
- screenshot if the issue is visible in Project Settings
- which step failed
- whether Unity had finished importing packages

Please don't just send "broken."

I can't tell what broke from that lol.

---

# Antivirus / SmartScreen

Because the Configer is a small independently-made Windows program and releases may be unsigned, Windows SmartScreen may warn about the executable.

That warning by itself does not tell you whether a file is safe.

Only download releases from the official repository/release location.

You can also scan a release yourself before running it.

If antivirus software reports an actual malware detection, don't just disable your antivirus. Report the detection along with:

- Configer version
- file hash if available
- antivirus vendor
- exact detection name

I want releases to be as clean and transparent as possible.

---

# Building From Source

If you don't want to run a prebuilt executable, you can build the Configer yourself.

Clone/download the repository and open the solution in Visual Studio.

Then build the project yourself.

For a release build, select:

`Release`

instead of:

`Debug`

and build the solution.

The output location depends on the project configuration.

Building it yourself is also useful if you want to inspect exactly what the program does before running it.

---

# Source Code

The source is included so people can see what the Configer is actually changing.

That's important for a program that modifies Unity projects.

If you're worried about what an executable does, look at the source and build it yourself.

The Configer should not need to hide what it's doing.

---

# Contributing

If you know Unity Editor scripting or XR configuration and want to improve something, contributions are welcome.

Useful areas include:

- Unity XR Management
- OpenXR
- Oculus XR Plugin
- XR Interaction Toolkit
- Unity Package Manager
- Unity Editor scripting
- Android/Quest build settings

If you change something, please test it on a clean project too.

A setup script can appear to work on an existing project because the setting was already configured.

Fresh-project testing is really important for this project.

---

# Testing Changes

When testing a new version, I recommend using a blank test project first.

Don't immediately run an experimental build on your main game.

A good test is:

1. Create a brand-new Unity 2022.3 project.
2. Don't configure XR manually.
3. Run the Configer.
4. Open the project.
5. Let Unity completely finish importing.
6. Check the Console.
7. Check XR Plug-in Management.
8. Check PC.
9. Check Android.
10. Check OpenXR.
11. Check Oculus.
12. Check Preset Manager.
13. Check Project Validation.
14. Check Player Settings.
15. Try a build.

That makes it much easier to find something the Configer forgot.

---

# Don't Delete Random XR Files

If setup doesn't work, deleting random stuff from:

`Assets/XR`

or:

`ProjectSettings`

can make the problem worse.

If you're testing, use a backup or disposable project.

Unity's XR configuration uses multiple assets and settings that reference each other.

---

# Existing Projects

Eventually I want the Configer to be safe to use on existing projects too.

For now, be more careful when using it on a project you've already heavily configured.

A new blank project is the easiest environment for the Configer because there are fewer custom settings that could conflict with what it expects.

Always make a backup before running development/test versions on something important.

---

# Fangame Development

This tool doesn't make the actual fangame for you.

It handles project setup.

You still have to make things like:

- maps
- movement
- networking
- game modes
- cosmetics
- UI
- sounds
- moderation systems
- saving
- player models
- hand models
- gameplay
- optimization

The point is to get the annoying Unity configuration out of the way so you can start working on those things sooner.

---

# Gorilla-Style Locomotion

A Gorilla Tag-style game normally uses arm/hand-based locomotion instead of normal joystick walking.

Locomotion itself is separate from most of the XR configuration this tool performs.

Different developers may also use different locomotion implementations.

Because of that, don't assume running the Configer automatically gives you a finished playable Gorilla Tag clone.

It prepares the development environment.

Your actual game is still your game.

---

# Networking

Networking isn't currently the main purpose of the Configer.

A lot of fangames use Photon, but networking setup requires game-specific information and credentials.

I may add optional networking setup later rather than forcing one networking solution on every project.

If it gets added, I want it to be something you can choose instead of something the Configer silently installs into every project.

---

# Security

Never put private API keys, passwords, account tokens, or other secrets directly into a public GitHub repository.

If future versions of the Configer support services that require credentials, those credentials should be handled separately.

If you fork this project, check your commits before pushing them publicly.

---

# Credits

Created by **YellowwallGT**.

Made mainly for Gorilla Tag fangame developers who are tired of doing the same Unity setup every time they start a project.

Thanks to the Unity/VR development community and everyone who tests the Configer and reports what breaks.

---

# Disclaimer

This is an independent development tool.

It is not an official Gorilla Tag tool.

It is not made, sponsored, approved, or endorsed by Another Axiom.

"Gorilla Tag" and related names belong to their respective owners.

Use this tool for your own projects and make sure you have permission to use any third-party assets, packages, code, or content you add to your game.

---

# Final Note

This project exists for one reason:

**I don't want to spend forever setting up the same Unity settings every time I make another fangame.**

If the Configer can turn a bunch of repetitive setup into a couple minutes of waiting, it's doing its job.

It's still a work in progress, so expect stuff to change.

If you find something broken, report it.

If you know how to make something better, feel free to contribute.

And most importantly:

**go make your game.**
