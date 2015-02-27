##Installation

Installing Code Pulse is simple. Code Pulse is distributed as a `.zip` file for downloading. Once you get the `.zip`, extract it to a folder of your choosing.

- Windows
 - Just double-click `codepulse.exe`
- Mac
 - Optionally move the `Code Pulse` application from the extracted directory to your Applications folder
 - Double-click the `Code Pulse` app to start it.
- Linux
 - If you're running a 64-bit system, make sure you install the 32-bit lib. On Ubuntu you do it by running `sudo apt-get install ia32-libs` from the command line.
 - Run `codepulse` from the shell. You might need to add the executable flag first (`chmod +x codepulse`).
 - If you run into dependency related issues, the easiest way to address this for now is to install Chrome on your system which will bring with it all the dependencies that Code Pulse needs on your system.

When you run Code Pulse, it'll take a couple of seconds to start up. Once it does, you're ready to [[create a project|Creating Projects]]!

##Troubleshooting

If a problem occurs during the application startup or runtime, the application log might provide additional insight into the problem. To see the application log, start Code Pulse from the command line with the `--log` flag. This should start up an extra window in addition to the standard Code Pulse one displaying the running application log.

To run the application from the command line on Mac OS X you'll need to navigate into the application folder via the command line. So from Terminal do the following:

```bash
./Applications/Code\ Pulse.app/Contents/MacOS/node-webkit --log
```
Substitute the `Applications` folder with the one hosting the Code Pulse app.