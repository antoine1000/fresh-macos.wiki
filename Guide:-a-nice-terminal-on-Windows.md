This is a guide for everyone who wants a nice terminal (according to me) on Windows!

Main reference : https://davidtranscend.com/blog/windows-terminal-workflow-guide/

The idea is to emulate a **ZSH shell**, via the BASH shell from **Bash on Ubuntu on Windows**, and start this ZSH shell from **Hyper** (mainly for aesthetic purpose and plugins). Main steps are : 

* **Download and enabled Ubuntu for Windows** via the Windows Store. We will have access to a bash shell from there.
* **Install ZSH and Oh-My-ZSH** via the Ubuntu terminal.
* Define **ZSH as our default shell**, via the Ubuntu terminal. It will automatically launch ZSH when we start BASH.
* **Download Hyper**, and configure it in a way that **it use the ZSH shell by default**.
* Tweak some **preferences**, add some plugins, and that's it!

### 1. Download Ubuntu for Windows (also called WSL : Windows Subsystem for Linux)
- Go to the Microsoft Store and download Unbuntu
- You now need to enable Ubuntu in your computer. Active the *developer mode* in your **Update Preferences** (in your computer's parameters). Then go to "Applications and functionnality" and scroll down to "Programs and features". On the side bar on the left, click on "Activate or desactivate Window features", check "Windows Linux Subsystem" and restart your computer.
- Type "bash.exe" in your windows search bar and launch it

### 2. Install ZSH and Oh-My-ZSH


