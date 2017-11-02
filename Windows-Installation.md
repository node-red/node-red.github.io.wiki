This page gives specific instructions on setting up Node-RED in a Microsoft Windows environment. The instructions are specific to Windows 10 but should also work for Windows 7 and Windows Server from 2008R2. It is not advisable to use versions prior to Windows 7 or Windows Server 2008R2 due to lack of current support.

### Node.JS

It is recommended to use the currently supported LTS (Long Term Support) version of Node.JS for Node-RED, check on the main [Node-RED installation page](https://nodered.org/docs/getting-started/installation) for the currently recommended release (v6.x as of the time of writing).

Standard installations of Node.JS on Windows require local administrator rights. Download the appropriate version from the official [Node.JS download page](https://nodejs.org/en/download/). You can use either 32bit or 64bit versions, if you are using 64bit Windows, it is recommended to use the 64bit version of Node.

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



