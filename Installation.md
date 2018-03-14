# Code Pulse Application Installation

Code Pulse supports 64-bit versions of Windows, Linux, and macOS. The Code Pulse software is distributed as a `.zip` file. The Windows `.zip` file contains a Windows Installer component that installs Code Pulse for you.

## Windows Installation
On Windows, Code Pulse is distributed as a `.zip` file. Download the `.zip`, extract it to a folder of your choosing, and run the `CodePulse.Win64.msi` Windows Installer program to start the installation.

![code-pulse-windows-installer.png](resources/code-pulse-windows-installer.png)

Click `Next` and check the box to agree to the license terms and conditions. 

![code-pulse-windows-installer-license.png](resources/code-pulse-windows-installer-license.png)

Click `Next` to open the Destination Folder window. By default, Code Pulse will install to the `C:\Program Files\Code Pulse` folder. Click `Change...` to select an alternate folder.

![code-pulse-windows-installer-destination.png](resources/code-pulse-windows-installer-destination.png)

> Note: The installation will abort if a previous version of Code Pulse is found in the destination folder you specify. Installing Code Pulse over a prior version may cause run-time errors, so the installer aborts if it detects an `app`, `backend`, `jre`, or `locales` folder in the destination folder.

> ![code-pulse-windows-installer-destination.png](resources/code-pulse-windows-installer-oldversion.png)

After specifying the destination folder, click `Next` and `Install` to start the installation. 

![code-pulse-windows-installer-install.png](resources/code-pulse-windows-installer-install.png) 

The installer may prompt to run with elevated permissions. When the installation completes, you will see the "Thank you for installing Code Pulse" message shown below.

![code-pulse-windows-installer-complete.png](resources/code-pulse-windows-installer-complete.png)

You can launch Code Pulse by finding the Code Pulse icon in the Windows Start menu. Code Pulse may take a couple of seconds to start up. Once it does, you're ready to [create a project](Creating-Projects.md). 

Code Pulse runs an embedded .NET Symbol Service that it uses when you upload a .NET Framework application archive. The service depends on a version of .NET Core 2 that is bundled with the Code Pulse application, so you do not have to install .NET Core separately.

> **Note:** The .NET Symbol Service uses port 49582 by default, but you can change the port by setting the SYMBOL\_SERVICE\_PORT environment variable before running Code Pulse.

If a problem occurs during startup, the application log might provide additional insight into the problem. To see the application log, run Code Pulse with the `--log` flag (e.g., `C:\Program Files\Code Pulse\codepulse.exe --log`). This should start up an extra window in addition to the standard Code Pulse one displaying the running application log.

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

If a problem occurs during startup, the application log might provide additional insight into the problem. To see the application log, run Code Pulse with the `--log` flag (e.g., `./codepulse.exe --log`). This should start up an extra window in addition to the standard Code Pulse one displaying the running application log.

Once Code Pulse is running, you're ready to [create a project](Creating-Projects.md). 

# Code Pulse Tracer Installation

Refer to the [Agent Configuration](Agent-Configuration.md) page for details on how to setup the tracer for your application.