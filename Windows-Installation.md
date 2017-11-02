This page gives specific instructions on setting up Node-RED in a Microsoft Windows environment. The instructions are specific to Windows 10 but should also work for Windows 7 and Windows Server from 2008R2. It is not advisable to use versions prior to Windows 7 or Windows Server 2008R2 due to lack of current support.

### Node.JS

It is recommended to use the currently supported LTS (Long Term Support) version of Node.JS for Node-RED, check on the main [Node-RED installation page](https://nodered.org/docs/getting-started/installation) for the currently recommended release (v6.x as of the time of writing).

Standard installations of Node.JS on Windows require local administrator rights. Download the appropriate version from the official [Node.JS home page](https://nodejs.org/en/). It will offer you the best version. You can use either 32bit or 64bit versions, if you are using 64bit Windows, it is recommended to use the 64bit version of Node. If for some reason, you need a different installation option, you can use the [Downloads Page](https://nodejs.org/en/download/).

If the version recommended by Node-RED isn't the same as the current LTS release, you can use the [Releases page](https://nodejs.org/en/download/releases/) to find the appropriate release number.

Run the downloaded MSI file and accept the defaults.

It is generally best to reboot after installation to make sure that all of the environment variables are correctly picked up. You will, at least, need to log out and back in again.

Once installed, open a cmd or PowerShell prompt and run the following command:
```
node --version && npm --version
```

You should receive back output that looks like:

```
v6.11.3
3.10.10
```

Node.js also installs the npm package manager. You may see some Internet instructions that recommend installing later releases of npm than the one that comes with the Node.JS release - this is **not** recommended as it is too easy to later end up with an incompatible version. Node.js releases are very regular and that is sufficient to keep npm updated.

#### Alternative Node.JS Installations

### Install Node-RED

The easiest way to install Node-RED is to use node's
package manager, npm. To do so, run in a <a href="https://technet.microsoft.com/en-gb/library/cc947813%28v=ws.10%29.aspx">command shell as Administrator</a>.  Then you can install it as a global module which adds the command `node-red` to your system path:

    npm install -g --unsafe-perm node-red

<div class="doc-callout">
<em>Note</em>: During the install some errors may be reported by the <code>node-gyp</code>
command. These are typically <em>non-fatal</em> errors and are related to optional dependencies
that require a compiler in order to build them. <b>Node-RED will work without these
optional dependencies</b>, but you may find additional node modules that require the
ability to compile native code. You can find out how to install the <code>node-gyp</code>
compiler dependencies <a href="https://github.com/TooTallNate/node-gyp#installation">here</a>.
</p>
</div>



