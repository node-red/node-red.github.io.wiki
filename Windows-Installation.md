This page gives specific instructions on setting up Node-RED in a Microsoft Windows environment. The instructions are specific to Windows 10 but should also work for Windows 7 and Windows Server from 2008R2. It is not advisable to use versions prior to Windows 7 or Windows Server 2008R2 due to lack of current support.

<div class="doc-callout">
<b>Note</b>: Some of the following instructions mention the "command line" or "command prompt". Where this is used, it refers to either the Windows cmd or PowerShell terminal shells. It is <a href="https://support.microsoft.com/en-us/help/4027690/windows-powershell-is-replacing-command-prompt">recommended to use PowerShell</a> on all newer versions of Windows as this gives you access to commands and folder names that are closer to those of Linux/Mac.
</div>

### Quick Start

#### 1. Install Node.js

Download the appropriate MSI file install version of Node.js from the official [Node.js home page](https://nodejs.org/en/). It will offer you the best version for your system.

Run the downloaded MSI file and accept the defaults.

<div class="doc-callout">
<em>Notes</em>:
<ul>
<li>It is recommended to use the currently supported LTS (Long Term Support) version of Node.js for Node-RED, check on the main <a href="https://nodered.org/docs/getting-started/installation">Node-RED installation page</a> for the currently recommended release (v6.x as of the time of writing).</li>
<li>If the version recommended by Node-RED isn't the same as the current LTS release, you can use the <a href="https://nodejs.org/en/download/releases/">Releases page</a> to find the appropriate release number.</li>
</ul>
</div>

It is generally best to reboot after installing Node.js to make sure that all of the environment variables are correctly picked up. You will, at least, need to log out and back in again.

Once installed, open a command prompt and run the following command to ensure Node.js and npm are installed correctly:

    node --version && npm --version

You should receive back output that looks similar to:

    v6.11.3
    3.10.10

#### 2. Install Node-RED

The easiest way to install Node-RED is to use node’s package manager, npm. Installing Node-RED as a global module adds the command `node-red` to your system path.  Execute the following at the command prompt:

    npm install -g --unsafe-perm node-red

<div class="doc-callout">
<em>Notes</em>: 
<ul>
<li>Not all Node.js modules will work under windows, check the install output carefully for any errors.</li>
<li>During the install some errors may be reported by the <code>node-gyp</code>
command. These are typically <em>non-fatal</em> errors and are related to optional dependencies
that require a compiler in order to build them. <b>Node-RED will work without these
optional dependencies</b>. If you get fatal errors, firstly check that you installed the <code>windows-build-tools</code> module (see prerequisites above) and that you either restarted or logged out and back in first.</li>
</ul>
</div>

#### 3. Run Node-RED

Once installed, you are ready to [run Node-RED](https://nodered.org/docs/getting-started/running).

### Advanced

In this section, we provide you with more advanced information on installing, updating and troubleshooting Node.js and Node-RED on Windows.

<div class="doc-callout">
<b>Note</b>: You should _not_ use an administrative (AKA "elevated") command prompt unless specifically instructed to. You will very likely need to be quite familiar with command prompts as you learn about Node-RED and Node.js and it will be worth while reading some of the <a href="https://docs.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/using-windows-powershell">Microsoft articles on PowerShell</a>. the <a href="http://powershelltutorial.net/">PowerShell Tutorial</a> and <a href="https://www.red-gate.com/simple-talk/sysadmin/powershell/powershell-one-liners-help,-syntax,-display-and--files/">PowerShell One-Liners</a> sites may also be helpful.
</div>

#### Installing Node.js

It is recommended to use the currently supported LTS (Long Term Support) version of Node.js for Node-RED, check on the main [Node-RED installation page](https://nodered.org/docs/getting-started/installation) for the currently recommended release (v6.x as of the time of writing).

Standard installations of Node.js on Windows require local administrator rights. Download the appropriate version from the official [Node.js home page](https://nodejs.org/en/). It will offer you the best version. You can use either 32bit or 64bit versions, if you are using 64bit Windows, it is recommended to use the 64bit version of Node. If for some reason, you need a different installation option, you can use the [Downloads Page](https://nodejs.org/en/download/).

If the version recommended by Node-RED isn't the same as the current LTS release, you can use the [Releases page](https://nodejs.org/en/download/releases/) to find the appropriate release number.

Run the downloaded MSI file and accept the defaults.

It is generally best to reboot after installation to make sure that all of the environment variables are correctly picked up. You will, at least, need to log out and back in again.

Once installed, open a cmd or PowerShell prompt and run the following command:

    node --version && npm --version

You should receive back output that looks like:

    v6.11.3
    3.10.10

Node.js also installs the npm package manager. You may see some Internet instructions that recommend installing later releases of npm than the one that comes with the Node.js release - this is **not** recommended as it is too easy to later end up with an incompatible version. Node.js releases are very regular and that is sufficient to keep npm updated.

#### NPM Global File Locations

Node.js is installed into the `Program Files` folder as you would expect. However, if you install a global _module_ using `npm -g`, it is installed into the `%AppData%\npm` folder for the current user.

<div class="doc-callout" id="dollar-help">
<em>Note</em>: To see what a folder name like <code>%APPDATA%</code> translates to, you can simply type it into the address bar of the Windows File Explorer. Alternatively, in a command prompt, type the command <code>cd %APPDATA%</code>.
</div>

This is less than helpful if you are installing on a device with multiple user logins or on a server and installing using an admin login rather than the login of the user that will run Node application.

Should you need to change this, use the `npm --global config set prefix` command from a command prompt to change the location to somewhere accessible by the appropriate users. You will also need to change the global cache location with `npm config set cache <new cache location> --global`. Finally, change the `path` to use the new prefix location. You will need to log out or restart after this.

#### Alternative Node.js Installations

There are two potentially useful alternatives to the above approach.

1. Using the Chocolatey package manager

   [Chocolatey](https://chocolatey.org/) is a package manager for Windows that is supposed to compete with apt-get or Yum and similar in Linux. People write installers using PowerShell. If you are already using Chocolatey and can find a suitable, maintained package then this might be helpful. Note however, that many packages have uncertain management and that the packages will result in different folder layouts than those mentioned above.

2. Using a Node version manager

   Using a Node.js version manager can be very helpful if you are doing a lot of Node development and need to test against different versions. This was especially useful when Node was going through massive, rapid change. However that is less so now. Still, though, if you need to test against LTS and current streams a version manager will be helpful. You will need to reinstall global packages quite often however and will need to install against all versions of Node you are using.

3. Node Chakra Core

   Microsoft maintain a parallel version of Node that uses the Microsoft Chakra JavaScript engine instead of V8. This is not recommended for Node-RED as it has not been tested.

### Installing Prerequisites

Many Node.js modules have binary components that will need compiling before they will work on Windows. To enable npm to compile binaries on the Windows platform, you will want to install the [windows-build-tools](https://github.com/felixrieseberg/windows-build-tools) module using the command:

```
npm install --global --production windows-build-tools
```

If you wish to have the built-in Python v2.7 install exposed for use, use the command `npm install --global --production --add-python-to-path windows-build-tools` instead.

### Updating Node-RED

Once everything is installed, updating Node-RED is easy. From a command prompt, run:

```
npm update node-red -g
```

You should also be able to see if Node-RED needs updating by running:

```
npm outdated -g
```

### Running Node-RED

_Should this be moved to the running node red page?_

Once installed, the simple way to run Node-RED is to use the `node-red` command in a command prompt. This will output the Node-RED log to the terminal. You must keep the terminal open in order to keep Node-RED running.

Note that this will create a new folder in your `%HOMEPATH%` folder called `.node-red`. This is your `userDir` folder, think of it as the home folder for Node-RED configuration for the current user. You will often see this referred to as `~/.node-red` in documentation. `~` is shorthand for the user home folder on Unix-like systems. You can use the same reference if using PowerShell as your command line as recommended. If you are using the older `cmd` shell, that won't work.

If you are using Windows to develop Node-RED flows or nodes, you may find it helpful to use [PM2](http://pm2.keymetrics.io/) to run Node-RED. This can be configured to automatically restart when files change, always keep Node-RED running and manage log output.

If you want to use Windows as a production platform for Node-RED, you will want to have a Windows Task Scheduler job set up. Go to the start menu and type "task scheduler" and click on the result. Click on "Create Task..." in the right-hand menu. Follow the steps to create a new task. Make sure that you use the user login that you've used to set up and do the initial run of Node-RED. You can use an "At startup" trigger to always run Node-RED at system startup. Use the Action "Start a program" with details set to `C:\Users\<user>\AppData\Roaming\npm\node-red.cmd` (replace `<user>` with your actual user. You may wish to make sure that it only starts if the network is available. You may also wish to restart if the job fails. Perhaps restarting every minute but only 3 times - if it won't start by then, the error is fatal and will need some other intervention. You can check for failures by looking in the event log. If you want to get access to the logs when running this way, you should amend the node-red.cmd file to redirect std and error outputs to a file (creating an alternative startup file would be better so that it isn't overwritten on updates).



