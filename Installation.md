## Installing

Installing Code Pulse is simple. Code Pulse is distributed as a `.zip` file for downloading. Once you get the `.zip`, extract it to a folder of your choosing.

- Windows
	- Just double-click `codepulse.exe`
- macOS
	- Optionally move the `Code Pulse` application from the extracted directory to your Applications folder
	- Double-click the `Code Pulse` app to start it
- Linux
	- Until such time that we have deb/rpm package of Code Pulse the easiest way to get all the dependencies installed is to install the **32-bit** version of Google's Chrome on your system
	- Run `codepulse` from the shell. You might need to add the executable flag first (`chmod +x codepulse`).

When you run Code Pulse, it'll take a couple of seconds to start up. Once it does, you're ready to [[create a project|Creating Projects]]!

## Troubleshooting

If a problem occurs during the application startup or runtime, the application log might provide additional insight into the problem. To see the application log, start Code Pulse from the command line with the `--log` flag. This should start up an extra window in addition to the standard Code Pulse one displaying the running application log.

To run the application from the command line on macOS you'll need to navigate into the application folder via the command line. So from Terminal do the following:

```bash
/Applications/Code\ Pulse.app/Contents/MacOS/nwjs --log
```
Substitute the `Applications` folder with the one hosting the Code Pulse app.

Additionally, on macOS, you may get an error indicating that "Code Pulse can’t be opened because it is from an unidentified developer." If this happens, right-click the `Code Pulse` app and hold the `control` key on your keyboard while clicking open to add an exception.