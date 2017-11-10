This page gives specific instructions on setting up Node-RED in a Microsoft Windows environment. The instructions are specific to Windows 10 but should also work for Windows 7 and Windows Server from 2008R2. It is not advisable to use versions prior to Windows 7 or Windows Server 2008R2 due to lack of current support.

> <div class="doc-callout">
> <em>Note</em>: Some of the following instructions mention the "command prompt". Where this is used, it refers to either the Windows cmd or PowerShell terminal shells. It is <a href="https://support.microsoft.com/en-us/help/4027690/windows-powershell-is-replacing-command-prompt">recommended to use PowerShell</a> on all newer versions of Windows as this gives you access to commands and folder names that are closer to those of Linux/Mac.
> </div>

### Quick Start

#### 1. Install Node.js

Download the latest 8.x LTS version of Node.js from the official [Node.js home page](https://nodejs.org/en/). It will offer you the best version for your system.

Run the downloaded MSI file.  Installing Node.js requires local administrator rights; if you are not a local
administrator, you will be prompted for an administrator password on install.  Accept the defaults when installing.  After installation completes, close any open command prompts and re-open to ensure new environment variables
are picked up.

Once installed, open a command prompt and run the following command to ensure Node.js and npm are installed correctly. 

Using Powershell: `node --version; npm --version`

Using cmd: `node --version && npm --version`

You should receive back output that looks similar to:

    v8.9.0
    5.5.1

#### 2. Install Node-RED

Installing Node-RED as a global module adds the command `node-red` to your system path.  Execute the following at the command prompt:

    npm install -g --unsafe-perm node-red

#### 3. Run Node-RED

Once installed, you are ready to [[run Node-RED|Running on Windows]].

### Alternative Installations on Windows

In this section, we provide you with information on alternative ways to install Node.js, npm and the Windows Build Tools needed to install some Nodes for Node-RED on Windows.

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

When you install Node.js, you are also installing the npm package manager. You may see some instructions on the web that recommend installing later releases of npm than the one that comes with the Node.js release.  This is **not** recommended as it is too easy to later end up with an incompatible version. Node.js releases are very regular and that is sufficient to keep npm updated.

#### Changing the npm Global File Location
`MAB - should this be called 'Sharing global packages between users' since this seems to be the problem it is trying to solve?`

Node.js is installed into the `Program Files` folder as you would expect. However, if you install a global _package_ using `npm -g`, it is installed into the `$env:APPDATA\npm` folder (`%APPDATA%\npm` using cmd) for the **current** user.  This is less than helpful if you are installing on a device with multiple user logins or on a server and installing using an admin login rather than the login of the user that will run Node application.

> <div class="doc-callout">
> <em>Note</em>: To see what a folder name like <code>%APPDATA%</code> translates to, you can simply type it into the address bar of the Windows File Explorer. Alternatively, in PowerShell, type the command <code>cd $Env:APPDATA</code>(<code>cd %APPDATA%</code> using cmd).
> </div>

To fix this, either give permissions to the folder to other users and make sure that the folder is included in their `path` user environment variable. 

Alternatively, change the global file location to somewhere accessible by other users. Use the following commands (using PowerShell) to do this. Make sure that you use the user that will be running Node-RED to make these changes.  For example, to change the location to `$env:ALLUSERSPROFILE\npmglobal`:

    mkdir $env:ALLUSERSPROFILE\npmglobal
    npm config set prefix $env:ALLUSERSPROFILE\npmglobal

If using the above changes, you can add the new _prefix_ folder to the _Path_ System variable and remove the old folder from the user Path variable as follows:

    mkdir $env:ALLUSERSPROFILE\npmglobal-cache
    npm config set cache $env:ALLUSERSPROFILE\npmglobal-cache --global

> <div class="doc-callout">
> <em>Changing the Path Environment variable</em>: Type <code>environment</code> into the start menu or Cortana and choose "Edit Environment Variables".
> </div>

`MAB - not sure this should be a callout.  Can we just provide the commands to add to the path?`

If you have multiple user profiles running Node-RED, check that the settings for the other users are correct.

#### Installing Node.js Windows Build Tools

Many Node.js modules used by Node-RED or installed nodes have binary components that will need compiling before they will work on Windows. To enable npm to compile binaries on the Windows platform, install the windows-build-tools module using the [command prompt as an Administrator](https://technet.microsoft.com/en-gb/library/cc947813%28v=ws.10%29.aspx):

    npm install --global --production windows-build-tools

If you wish to have the built-in Python v2.7 install exposed for use, use the command:

    npm install --global --production --add-python-to-path windows-build-tools

> <div class="doc-callout">
> <em>Notes</em>: 
> <ul>
> <li>Not all Node.js modules will work under Windows, check the install output carefully for any errors.</li>
> <li>During the install some errors may be reported by the <code>node-gyp</code>
> command. These are typically <em>non-fatal</em> errors and are related to optional dependencies
> that require a compiler in order to build them. <b>Node-RED will work without these
> optional dependencies</b>. If you get fatal errors, first check that you installed the <code>windows-build-tools</code> module and that you have closed and opened your command prompt window.</li>
> </ul>
> </div>


