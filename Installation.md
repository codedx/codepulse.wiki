# Code Pulse Application Installation

Code Pulse is distributed as either a Windows Installer file or a `.zip` file for downloading.

## Windows Installation
On Windows, Code Pulse is distributed as a Windows Installer file. Download and run `CodePulse.Windows.exe` to start the installation.

![code-pulse-windows-installer.png](resources/code-pulse-windows-installer.png)

Agree to the license terms and conditions by checking the box, and then click Install. The installer may prompt to run with elevated permissions. If you are running a 64-bit version of Windows, the installation program will copy the 64-bit version of Code Pulse to your Program Files folder. Otherwise, the installer will copy the 32-bit version of Code Pulse to your Program Files folder. When the installation completes, you will see the "Installation Successfully Completed" message shown below. 

![code-pulse-windows-installer-complete.png](resources/code-pulse-windows-installer-complete.png)

Run `C:\Program Files\Code Pulse\codepulse.exe` to start Code Pulse. It will take a couple of seconds to start up. Once it does, you're ready to [create a project](Creating-Projects.md). 

Code Pulse runs an embedded .NET Symbol Service that it uses when you upload a .NET Framework application archive. The service uses port 49582 by default, but you can change the port by setting the SYMBOL\_SERVICE\_PORT environment variable before running Code Pulse.

If a problem occurs during startup, the application log might provide additional insight into the problem. To see the application log, run Code Pulse with the `--log` flag (`C:\Program Files\Code Pulse\codepulse.exe --log`). This should start up an extra window in addition to the standard Code Pulse one displaying the running application log.

To uninstall Code Pulse, locate the "Code Pulse" entry in the list of installed Windows programs (`Apps & Features` or `Programs and Features`), select the entry and click Uninstall.

![code-pulse-windows-uninstall.png](resources/code-pulse-windows-uninstall.png)

## macOS Installation
On macOS, Code Pulse is distributed as a `.zip` file. Download the `.zip`, extract it to a folder of your choosing, and run the `Code Pulse` application. You can optionally move the application from the extracted directory to your Applications folder.

When your run Code Pulse, you may get an error indicating that "Code Pulse can’t be opened because it is from an unidentified developer." If this happens, right-click the `Code Pulse` app and hold the `control` key on your keyboard while clicking open to add an exception. 

Code Pulse runs an embedded .NET Symbol Service that it uses when you upload a .NET Framework application archive.  The service depends on a version of .NET Core 2 that is bundled with the Code Pulse application, so you do not have to install .NET Core separately. You only have to make sure that your Mac is running a supported macOS version (refer to [Prerequisites for .NET Core on macOS](https://docs.microsoft.com/en-us/dotnet/core/macos-prerequisites?tabs=netcore2x) for details).

> **Note:** The .NET Symbol Service uses port 49582 by default, but you can change the port by setting the SYMBOL\_SERVICE\_PORT environment variable before running Code Pulse.

If a problem occurs during startup, the application log might provide additional insight into the problem. To run the application from the command line, you'll need to navigate to the application folder via the command line. So, if you copied Code Pulse to the `Applications` folder, from Terminal do the following:

`/Applications/Code\ Pulse.app/Contents/MacOS/nwjs --log`

Once Code Pulse is running, you're ready to [create a project](Creating-Projects.md).

## Linux Installation
On Linux, Code Pulse is distributed as a `.zip` file. Download the `.zip` and extract it to a folder of your choosing. You'll need to make sure that you can run NW.js applications before running codepulse.

Run `codepulse` from the shell - you might need to add the executable flag first (`chmod +x codepulse`). Additionally, `jre/bin/java` and `dotnet-symbol-service/SymbolService` must have the executable flag. Code Pulse will make an attempt to add missing executable flags for `java` and `SymbolService`. If Code Pulse does not have write access to the files, you must add the executable flag with the `chmod` command (`chmod +x jre/bin/java` and `chmod +x dotnet-symbol-service/SymbolService`).

Code Pulse runs an embedded .NET Symbol Service that it uses when you upload a .NET Framework application archive. The service depends on a version of .NET Core 2 that is bundled with the Code Pulse application, so you do not have to install .NET Core separately. You only have to make sure that you are running a supported Linux version (refer to [Prerequisites for .NET Core on Linux](https://docs.microsoft.com/en-us/dotnet/core/linux-prerequisites?tabs=netcore2x) for details).

> **Note:** The .NET Symbol Service uses port 49582 by default, but you can change the port by setting the SYMBOL\_SERVICE\_PORT environment variable before running Code Pulse.

Once Code Pulse is running, you're ready to [create a project](Creating-Projects.md). 

# Code Pulse Tracer Installation

Refer to the [Agent Configuration](Agent-Configuration.md) page for details on how to setup the tracer for your application.