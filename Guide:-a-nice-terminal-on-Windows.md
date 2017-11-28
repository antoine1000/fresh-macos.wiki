# ZSH + Oh-My-ZSH + Hyper on Windows

This is a guide for everyone who wants a nice terminal (according to me) on Windows!

Main reference for this guide : https://davidtranscend.com/blog/windows-terminal-workflow-guide/

The idea is to emulate a **ZSH shell**, via the Bash shell from **Bash on Ubuntu on Windows**, and start this ZSH shell from **Hyper** (mainly for aesthetic purpose and plugins). Main steps are : 

* **Download and enabled Ubuntu for Windows** via the Windows Store. We will have access to a bash shell from there.
* **Install ZSH and Oh-My-ZSH** via the Ubuntu terminal.
* Define **ZSH as our default shell**, via the Ubuntu terminal. It will automatically launch ZSH when we start Bash.
* **Download Hyper**, and configure it in a way that **it use the ZSH shell by default**.
* Tweak some **preferences**, add some plugins, and that's it!


***

### 1. Download Ubuntu for Windows (also called WSL : Windows Subsystem for Linux)
- Go to the Microsoft Store and download Ubuntu
- You now need to enable Ubuntu in your computer. Active the *developer mode* in your **Update Preferences** (in your computer's parameters). Then go to "Applications and functionnality" and scroll down to "Programs and features". On the side bar on the left, click on "Activate or desactivate Window features", check "Windows Linux Subsystem" and restart your computer.
- Launch Ubuntu and type any key to start the installation. After installation, you will be asked to create a user account and password to use with this Bash environment. That's it, you have Bash on your computer. Now we need to install ZSH !

Precision : 
> your local drives are mounted on this Linux image so if you have a C:/ drive, you will need to access it from `/mnt/c/`.


***

### 2. Install ZSH and Oh-My-ZSH
- We can install git and curl, for later purposes. By default, they are already installed but it costs nothing to do it just in case. Type this command in your Bash terminal and press Enter : 

`sudo apt-get install git curl`

- Now we can install ZSH. Type this command and press Enter : 

`sudo apt-get install zsh`

- And same for Oh-My-ZSH : 

`sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`


***

### 3. Define ZSH as your default shell

- We need to define this in our `.bashrc` file (this is the configuration file for bash). Open it via this command : 

`nano ~/.bashrc`. 

(You can use `vim ~/.bashrc` if you prefer.)

- At the beggining of the document, add : 

```
# ZSH shell on start-up
if test -t 1; then
exec zsh
fi
```

⚠️ Important : **Don't modify `.bashrc` or `.zshrc` with any editor coming from Windows** (Sublime Text, Atom, Notebloc...etc). The files will be corrupted (because of the meta-data), and you will have to start from the beggining and reinstall everything... So, use only `nano` or `vim` from the Bash and/or ZSH temrinal. [See this issue](https://github.com/Microsoft/WSL/issues/87) for more details.


***

### 4. Install and configure Hyper terminal

- Install Hyper terminal from the [project's homepage.](https://hyper.is/).
- Launch Hyper and click on the menu, then Edit/Preferences
- It will open the configuration file of Hyper (named `.hyper.js`). Go to the line which says `shell: ''` and replace it by : 

`shell: 'C:\\Windows\\System32\\bash.exe'`

It will use Bash as the default shell in Hyper. But remember, we told Bash to launch ZSH by default, so in reality Hyper will run ZSH!

- Save `.hyper.js` and restart Hyper. Now it should start ZSH.


***

### 5. Install some themes/plugins to have a fancy terminal

All this work is certainly for having access to UNIX commands, but also for having a good looking terminal. You can stop the guide here if you don't care, but here is my collection of **Oh-My-ZSH** & **Hyper** themes and plugins.

##### Oh-My-ZSH
- theme : **theunraveler** → My favorite theme, very minimalist but show you the essential (try it with git)
- **zsh-syntax-highlighting** → A must have. Highlights every available commands in your terminal like `cd`, `git` or `npm`, for exemple.
- **z** → Allows you to find easily previously visited directories. For exemple, if you did `cd Documents/Pictures/Summer/my-dog`, you can type `z dog` and it will bring you to that folder directly.

***

###### Z

We first need to clone the repository in our Oh-My-ZSH plugins folder : 

`git clone https://github.com/Kerren/z.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/z`

Then, we open our .zshrc file :

`nano ~/.zshrc`

Add z to the plugins list in the .zshrc file, save and exit.

```
plugins=(
  [otherplugins...] z
)
```

Source .zshrc to "refresh" the file in your Hyper terminal : 

`source ~./zshrc`

Now z should be working !

⚠️ I use [a fork of the z project](https://github.com/Kerren/z) that fix some issues with Ubuntu on Windows, feel free to change the url by the [original repository](https://github.com/rupa/z) in the "git clone command"

***

### 💁‍♂️ Tips

Run `which` to know which app your terminal are using. For example, `which yarn` will tell you the path the terminal is using when using Yarn. It can ben helpful when you don't know if you run it from your computer or from the Linux Subsystem.

Run `whereis` to display all paths available for an app. For example, `whereis yarn` will tell you where Yarn are installed in your computer. Helpful for debugging!

Run `pwd` to know your current working directory.
