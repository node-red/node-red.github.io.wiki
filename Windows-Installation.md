This page gives specific instructions on setting up Node-RED in a Microsoft Windows environment. The instructions are specific to Windows 10 but should also work for Windows 7 and Windows Server from 2008R2. It is not advisable to use versions prior to Windows 7 or Windows Server 2008R2 due to lack of current support.

> <div class="doc-callout">
> <em>Note</em>: Some of the following instructions mention the "command prompt". Where this is used, it refers to either the Windows cmd or PowerShell terminal shells. It is <a href="https://support.microsoft.com/en-us/help/4027690/windows-powershell-is-replacing-command-prompt">recommended to use PowerShell</a> on all newer versions of Windows as this gives you access to commands and folder names that are closer to those of Linux/Mac.
> </div>

### Quick Start

#### 1. Install Node.js

`DCJ:: Let's just test this on 8.9 LTS and then change wording to be just 8.x LTS - and then remove the notes below`

Download the appropriate MSI file install version of Node.js from the official [Node.js home page](https://nodejs.org/en/). It will offer you the best version for your system.

Run the downloaded MSI file and accept the defaults.

> <div class="doc-callout">
> <em>Notes</em>:
> <ul>
> <li>It is recommended to use the currently supported LTS (Long Term Support) version of Node.js for Node-RED, check on the main <a href="https://nodered.org/docs/getting-started/installation">Node-RED installation page</a> for the currently recommended release (v6.x as of the time of writing).</li>
> <li>If the version recommended by Node-RED isn't the same as the current LTS release, you can use the <a href="https://nodejs.org/en/download/releases/">Releases page</a> to find the appropriate release number.</li>
> </ul>
> </div>

`DCJ:: is this really necessary... uurgh
Tested: - you don't need to reboot IF you open the command prompt AFTER installation completes.`

Reboot after installing Node.js to make sure that all of the environment variables are correctly picked up.

Once installed, open a command prompt and run the following command to ensure Node.js and npm are installed correctly:

    node --version && npm --version

You should receive back output that looks similar to:

    v8.9.0
    5.5.1

`DCJ:: let's aim for 8.9 at least... and will the && syntax work if not in Powershell ??
Tested: - actually it seems to work in command prompt - but NOT in powershell - please confirm`

#### 2. Install Node.js Windows Build Tools

`DCJ:: You need to run this bit as admin so need some words about starting command prompt using right click etc`

Many Node.js modules used by Node-RED or installed nodes have binary components that will need compiling before they will work on Windows. To enable npm to compile binaries on the Windows platform, install the windows-build-tools module using the command:

    npm install --global --production windows-build-tools

`DCJ:: would a quick start user know why they would want this (python line below) ? should it be here ?`

If you wish to have the built-in Python v2.7 install exposed for use, use the command:

    npm install --global --production --add-python-to-path windows-build-tools

#### 3. Install Node-RED

Installing Node-RED as a global module adds the command `node-red` to your system path.  Execute the following at the command prompt:

`DCJ:: Do you need to be admin to do this step ???`

    npm install -g --unsafe-perm node-red

> <div class="doc-callout">
> <em>Notes</em>: 
> <ul>
> <li>Not all Node.js modules will work under windows, check the install output carefully for any errors.</li>
> <li>During the install some errors may be reported by the <code>node-gyp</code>
> command. These are typically <em>non-fatal</em> errors and are related to optional dependencies
> that require a compiler in order to build them. <b>Node-RED will work without these
> optional dependencies</b>. If you get fatal errors, firstly check that you installed the <code>windows-build-tools</code> module (in step 2) and that you either restarted or logged out and back in first.</li>
> </ul>
> </div>

#### 4. Run Node-RED

Once installed, you are ready to [[run Node-RED|Running on Windows]].

### Alternative Installations on Windows

In this section, we provide you with information on alternative ways to install Node.js and npm for running Node-RED on Windows.

> <div class="doc-callout">
> <b>Note</b>: You should <em>not</em> use an administrative (AKA "elevated") command prompt unless specifically instructed to. You will very likely need to be quite familiar with command prompts as you learn about Node-RED and Node.js and it will be worth while reading some of the <a href="https://docs.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/using-windows-powershell">Microsoft articles on PowerShell</a>. the <a href="http://powershelltutorial.net/">PowerShell Tutorial</a> and <a href="https://www.red-gate.com/simple-talk/sysadmin/powershell/powershell-one-liners-help,-syntax,-display-and--files/">PowerShell One-Liners</a> sites may also be helpful.
> </div>

Standard installations of Node.js on Windows require local administrator rights. Download the appropriate version from the official [Node.js home page](https://nodejs.org/en/). It will offer you the best version. While you can use either 32 bit or 64 bit versions on 64 bit Windows, it is recommended to use the 64bit version of Node. If for some reason, you need a different installation, you can use the [Downloads Page](https://nodejs.org/en/download/).

There are two potentially useful alternatives to installing Node.js with the MSI installer.

1. Using the Chocolatey package manager

   [Chocolatey](https://chocolatey.org/) is a package manager for Windows similar to APT or yum on Linux and brew on the Macintosh platforms. If you are already using Chocolatey, you may want to use this tool to install Node.js (e.g. using the `nodejs-lts` package).  Note however, that many packages have uncertain management and that these packages may use different folder locations than those mentioned above.

2. Using a Node version manager

   Using a Node.js version manager such as [nvm-windows](https://github.com/coreybutler/nvm-windows) can be very helpful if you are doing Node.js development and need to test against different versions. Keep in mind that you will need to reinstall global packages and may need to re-install local packages when when you switch the version of Node you are using.

> <div class="doc-callout">
> <em>Note</em>: Microsoft maintain a parallel version of Node that uses the Microsoft Chakra Core JavaScript engine instead of V8. This is not recommended for Node-RED as it has not been tested.
> </div>

#### npm on Windows

When you install Node.js, you are also installing the npm package manager. You may see some Internet instructions that recommend installing later releases of npm than the one that comes with the Node.js release - this is **not** recommended as it is too easy to later end up with an incompatible version. Node.js releases are very regular and that is sufficient to keep npm updated.

#### Changing the npm Global File Location

Node.js is installed into the `Program Files` folder as you would expect. However, if you install a global _package_ using `npm -g`, it is installed into the `%AppData%\npm` folder for the current user.  This is less than helpful if you are installing on a device with multiple user logins or on a server and installing using an admin login rather than the login of the user that will run Node application.

> <div class="doc-callout">
> <em>Note</em>: To see what a folder name like <code>%APPDATA%</code> translates to, you can simply type it into the address bar of the Windows File Explorer. Alternatively, in a command prompt, type the command <code>cd %APPDATA%</code>.
> </div>

Should you need to change the global file location, use the `npm --global config set prefix` command from a command prompt to change the location to somewhere accessible by the appropriate users. You will also need to change the global cache location with `npm config set cache <new cache location> --global`. Finally, change the `path` to use the new prefix location. You will need to log out or restart after this.




