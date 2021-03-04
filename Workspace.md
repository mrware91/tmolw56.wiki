# Setting up a workspace on your local linux machine

The content, files, and data for this experiment are split across Github, the psana server, the Google Drive, and, likely, your local environment.
To seamlessly integrate these resources, I suggest setting up rclone on your local machine.
This tutorial is for linux, which can be run on Windows and ChromeOs.

## Getting rclone
From the terminal, run
```bash
sudo apt-get update
sudo apt-get install rclone
```
This installs rclone.

## Configuring rclone
Now, you need to configure rclone to see your remote resources.
From the command line, run `rclone config`.
This begins the rclone setup.
You should setup Google Drive using the default settings and showing team directories.
You should setup the psana sftp server, psexport.slac.stanford.edu, using the default sftp setting.

## Mounting remote servers
Now, that the remote servers are configured, you can mount them to a local folder, via
```bash
mkdir LOCALDIR-SERVER
rclone mount SERVERNAME: LOCALDIR-SERVER
```
Now, you may access all of your remote resources from the LOCALDIR.

## Setting up a local workspaces
Once the remote resources are setup, I find it useful to generate a local workspace.
```bash
mkdir tmolw56
cd tmolw56
ln -s LOCALDIR-SERVER/<tmolw56 loc> tmolw56-SERVER
```
Now, all of the project content can be found in one location.
Remember, you need to remount the remote servers anytime you stop the `rclone mount` process.