Status: **work in progress**

### Running on Windows

Once installed, the simple way to run Node-RED is to use the `node-red` command in a command prompt:
If you have installed Node-RED as a global npm package, you can use the node-red command:

    C:>node-red

This will output the Node-RED log to the terminal. You must keep the terminal open in order to keep Node-RED running.

Note that running Node-RED will create a new folder in your `%HOMEPATH%` folder called `.node-red`. This is your `userDir` folder, think of it as the home folder for Node-RED configuration for the current user. You will often see this referred to as `~/.node-red` in documentation. `~` is shorthand for the user home folder on Unix-like systems. You can use the same reference if using PowerShell as your command line as recommended. If you are using the older `cmd` shell, that won't work.

### Using PM2

If you are using Windows to develop Node-RED flows or nodes, you may find it helpful to use [PM2](http://pm2.keymetrics.io/) to run Node-RED. This can be configured to automatically restart when files change, always keep Node-RED running and manage log output.

### Configuring Windows to run Node-RED on Startup

If you want to use Windows as a production platform for Node-RED, you will want to have a Windows Task Scheduler job set up. To do so:

1. Go to the start menu and type "task scheduler" and click on the result.
1. Click on "Create Task..." in the right-hand menu. Follow the steps to create a new task.

Make sure that you use the user login that you've used to set up and do the initial run of Node-RED. You can use an "At startup" trigger to always run Node-RED at system startup. Use the Action "Start a program" with details set to `C:\Users\<user>\AppData\Roaming\npm\node-red.cmd` (replace `<user>` with your actual user

You may wish to make sure that it only starts if the network is available. You may also wish to restart if the job fails. Perhaps restarting every minute but only 3 times - if it won't start by then, the error is fatal and will need some other intervention. You can check for failures by looking in the event log. If you want to access to the logs when running this way, you should amend the node-red.cmd file to redirect std and error outputs to a file (creating an alternative startup file would be better so that it isn't overwritten on updates).