# Agent Configuration

"Tracing" (in Code Pulse's case) is the process of observing which methods are called in a Java or .NET Framework application while that application is running. Starting the tracing process requires two primary steps:

 1. *Create a project in Code Pulse* - this lets Code Pulse figure out what it needs to know about the program it's about to observe, as well as how to represent it to you. See [Creating Projects](Creating-Projects).
 2. *Connect the application to Code Pulse* - the application you want to observe needs to know how to tell Code Pulse about what it's doing. This page explains how to set that up.

Once you decide you want to trace an application, navigate to the project you created in Code Pulse. The next step is to get your application to talk to it using the Code Pulse port that's displayed in the Settings window that opens when you click the gear button in the upper right corner.  

![Connection Settings Popup](resources/connection-settings-popup.png)

You can specify a different port number using the "Agent Port Number" textbox. The port number choice is mostly arbitrary; as long as you specify the same port when you start tracing your application.

> **Note:** on some operating systems, port numbers below 1024 require higher permissions to use. Also, try to avoid ports that are already in use. For example, a web server might be using port 8080, so you wouldn't want to use port 8080 as the Code Pulse port.

## Java Agent Configuration

Your Code Pulse installation comes with an `agent.jar` file, which is a special file that connects to your Java application, allowing it to monitor the execution of the target program and communicate with Code Pulse. Connecting it to your program is done on the command line. 

First, locate `agent.jar`. On Windows, `agent.jar` is under the "C:\Program Files\Code Pulse\tracers\java" folder. On macOS and Linux, `agent.jar` is in the tracers/java folder of the Code Pulse package you downloaded.

Create the following string, replacing the `</path/to/agent.jar>` with the actual path in your file system to where you found `agent.jar` and replacing the `<port>` with the port number Code Pulse expects to use.
 
    "-javaagent:</path/to/agent.jar>=localhost:<port>"

The Settings window shows an example javaagent string in the Settings for Java section. 

> **Advanced Users:** You could also change `localhost` to be an IP address. You could use this to run the traced application on one machine, and Code Pulse on another. For example, if Code Pulse is running on a machine accessible through the network at address `192.168.55.55` and listening on port `8765`, you could replace `localhost:<port>` with `192.168.55.55:8765`.

Once you have determined your "javaagent" string, add it as the first argument to the command that is used to run your Java application.

For this example, the "javaagent" string will be
`"-javaagent:C:/CodePulse/agent.jar=localhost:8765"` and the command that you would enter to run your Java application *without* tracing is `java -jar myapp.jar`. All you need to do to run the application *with* tracing is add the "javaagent" string as an extra argument in the command line:

    java "-javaagent:C:/CodePulse/agent.jar=localhost:8765" -jar myapp.jar

If everything goes well, your application should start up and initiate a connection to Code Pulse. You can start the trace by clicking the "this project" link in the following notification popup on your screen:

![trace connected](resources/trace-connected-status.png)

If something went wrong, you might see an error message in the console when you try to run your app. You may also find additional details in the error log, which you can enable by adding “;log=<log file>” at the end of the java agent argument to java, specifying a location to store the log file. 

    java "-javaagent:C:/CodePulse/agent.jar=localhost:8765;log=error.log" -jar myapp.jar

Your application should appear to run exactly as it normally does. Communicating with Code Pulse does add some overhead, so expect some slow-down, especially when the application is CPU-intensive.

Closing the application will cause the trace to end. Alternatively, you can click the "Stop Tracing" button to tell your application to disconnect from Code Pulse but continue to run normally.

![trace stop](resources/trace-stop-button.png)

See [tracing projects](Tracing-Projects) for how to trace a project and interact with Code Pulse during a trace.

## .NET Framework Agent Configuration

Code Pulse supports .NET Framework tracing on Windows. Code Pulse includes a Windows Installer package to install and configure the Code Pulse .NET Tracer application, which is a special program that connects to your .NET Framework application, allowing it to monitor program execution and communicate with Code Pulse. 

First, locate the `CodePulse.DotNet.Tracer.Installer.html` file. After running the Code Pulse installer on Windows, you will find the `CodePulse.DotNet.Tracer.Installer.html` file in the "C:\Program Files\Code Pulse\tracers\dotnet" folder. If you downloaded the macOS or Linux version of Code Pulse, `CodePulse.DotNet.Tracer.Installer.html` is in the "tracers\dotnet" folder of the Code Pulse package you downloaded.

Open `CodePulse.DotNet.Tracer.Install.html` and click the Download button to download the installation program.

![code pulse .net tracer download](resources/code-pulse-dotnet-tracer-download.png)

Unzip the file you downloaded and run `CodePulse.DotNet.Tracer.Installer.exe` to start the installation of the 32-bit and 64-bit components of the Code Pulse .NET Tracer application. The Code Pulse .NET Tracer depends on version 4.5.2 of the .NET Framework. If your system does not support that .NET Framework version, the installer will run a .NET Framework setup program.

![code pulse .net tracer setup](resources/code-pulse-dotnet-tracer-installer.png) 

Agree to the license terms and conditions by checking the box, and then click Install. The installer may prompt to run with elevated permissions. On a 32-bit version of Windows, the installation program installs `CodePulse.DotNet.Tracer.exe` to the "C:\Program Files\Code Pulse .NET Tracer" folder. On a 64-bit version of Windows, the installation program installs `CodePulse.DotNet.Tracer.exe` to the "C:\Program Files (x86)\Code Pulse .NET Tracer" folder.

To uninstall Code Pulse, locate the "Code Pulse .NET Tracer" entry in the list of installed Windows programs (`Apps & Features` or `Programs and Features`), select the entry and click Uninstall.

![code-pulse-dotnet-tracer-uninstall.png](resources/code-pulse-dotnet-tracer-uninstall.png)

The Code Pulse .NET Tracer supports two modes: App Profiling and IIS Web App Profiling. The Code Pulse Settings window contains example usages of each mode. 

> **Note:** For a detailed usage statement, run `CodePulse.DotNet.Tracer.exe` with the `-?` command line argument.

The .NET Framework agent's communication with Code Pulse adds some overhead, so expect some slow down, especially when parts of the application run for the first time. You can use [filters](#filtering) to reduce the amount of overhead by limiting the scope of the tracing to a specific portion of your application.

### IIS Web App Profiling

The `-IIS` switch enables the IIS Web App Profiling mode, which requires values for the `-TargetDir` and `-IISAppPoolIdentity` command line arguments. Specify a `-CodePulsePort` value if you changed the default Code Pulse port of 8765.

To make a new trace connection for an IIS-based .NET Framework program, run an elevated Command Prompt and enter the following command by replacing `<port>` with the port number Code Pulse expects to use (e.g., 8765), `<targetdir>` with the path to the web application binaries (e.g., C:\inetpub\wwwroot\mywebapp\bin), and `<domain\username>` with the application pool identity of the web application (e.g., IIS AppPool\DefaultAppPool):  

	"C:\Program Files (x86)\Code Pulse .NET Tracer\CodePulse.DotNet.Tracer.exe" -IIS "-TargetDir:<targetdir>" "-IISAppPoolIdentity:<domain\username>" -CodePulsePort:<port>

> **Advanced Users:** You could also specify the `-CodePulseHost:<host>` command line argument, replacing `<host>` with the IP address of a machine running Code Pulse on the port specified by the `-CodePulsePort` parameter. For example, if Code Pulse is running on a machine accessible through the network at address `192.168.55.55` and listening on port `8765`, you would specify the `-CodePulseHost:192.168.55.55` and `-CodePulsePort:8765` command line arguments.

Assuming an IIS .NET Framework web application named ContosoU located at C:\inetput\wwwroot\contosou using the DefaultAppPool identity, the following Code Pulse .NET Tracer command will connect the application to Code Pulse:

	"C:\Program Files (x86)\Code Pulse .NET Tracer\CodePulse.DotNet.Tracer.exe" -IIS -TargetDir:C:\inetpub\wwwroot\contosou\bin "-IISAppPoolIdentity:IIS AppPool\DefaultAppPool"

The Code Pulse .NET tracer will pause after it prints the "Open Code Pulse, select a project, wait for the connection, and start a trace" message. Return to Code Pulse and accept the connection to start the trace. The World Wide Web Publishing Service will then restart to bring the trace online.

![code-pulse-iis-trace.png](resources/code-pulse-iis-trace.PNG) 

The Code Pulse .NET Tracer will send code coverage data related to a web request after each completed response. If something goes wrong, you may see an error message in the console when you try to run the Code Pulse .NET Tracer. You may also find messages in the log file stored in your AppData folder under `Code Dx\Code Pulse\log-files`. The Code Pulse logging shows informational, warning, and error messages by default. For additional details, include debug messages by specifying the `-Log:Debug` command line argument.

See [tracing projects](Tracing-Projects) for how to trace a project and interact with Code Pulse during a trace.

Press Enter to end the web application and the trace session. This is the recommended approach for ending a trace because it will also cause Code Pulse to send any code coverage data it recorded separate from a web request, such as calls to ASP.NET startup methods (e.g., Application_Start).

If the World Wide Web Publishing Service stops, the trace will also end. Alternatively, you can click the "Stop Tracing" button to tell your application to disconnect from Code Pulse but continue to run.

![trace stop](resources/trace-stop-button.png)

### App Profiling

When the `-IIS` switch is not specified, the Code Pulse .NET Tracer application runs in App Profiling mode. This requires values for the `-Target` and `-SendVisitPointsTimerInterval` command line arguments. Specify a `-CodePulsePort` value if you changed the default Code Pulse port of 8765.

To make a new trace connection for an executable .NET Framework program, enter the following command by replacing `<port>` with the port number Code Pulse expects to use (e.g., 8765), `<targetpath>` with the path to the .NET Framework executable (e.g., c:\apps\myapp.exe), and `<milliseconds>` with a value greater than 0 (e.g., 1000).

	"C:\Program Files (x86)\Code Pulse .NET Tracer\CodePulse.DotNet.Tracer.exe" "-Target:<targetpath>" -SendVisitPointsTimerInterval:<milliseconds> -CodePulsePort:<port>

> **Advanced Users:** You could also specify the `-CodePulseHost:<host>` command line argument, replacing `<host>` with the IP address of a machine running Code Pulse on the port specified by the `-CodePulsePort` parameter. For example, if Code Pulse is running on a machine accessible through the network at address `192.168.55.55` and listening on port `8765`, you would specify the `-CodePulseHost:192.168.55.55` and `-CodePulsePort:8765` command line arguments.

The value of `-SendVisitPointsTimerInterval` determines the number of milliseconds the Code Pulse .NET Tracer must wait before sending code coverage data to Code Pulse. 

See [tracing projects](Tracing-Projects) for how to trace a project and interact with Code Pulse during a trace.

If something goes wrong, you may see an error message in the console when you try to run the Code Pulse .NET Tracer. You may also find messages in the log file stored in your AppData folder under `Code Dx\Code Pulse\log-files`. The Code Pulse logging shows informational, warning, and error messages by default. For additional details, include debug messages by specifying the `-Log:Debug` command line argument.

#### IIS Express App Profiling

Use App Profiling mode to use Code Pulse with an application hosted by IIS Express. Specify the path to iisexpress.exe for the `-Target` parameter and use the `-TargetArgs` parameter to specify the iisexpress.exe command line arguments. The `-TargetDir` parameter must point to the folder containing the web application binary and pdb files.

Below is an example of using the `CodePulse.DotNet.Tracer.exe` with a web application in the C:\users\user\code\apps\webapp folder.

	"C:\Program Files (x86)\Code Pulse .NET Tracer\CodePulse.DotNet.Tracer.exe" "-Target:C:\Program Files\IIS Express\iisexpress.exe" "-TargetArgs:/path:C:\users\user\code\apps\webapp /port:6789" -TargetDir:C:\users\user\code\apps\webapp\bin -SendVisitPointsTimerInterval:500

### Filtering

Filters control the scope of the Code Pulse .NET Tracer. A filter string can either include or exclude parts of a .NET Framework application. 

Inclusion filters begin with + and exclusion filters start with -. The assembly portion follows and consists of an assembly name in brackets. The type filter comes last. Both the assembly name and type filter can include an asterisk as a wildcard character. Wrap two or more filter strings with double quotes and separate them with spaces. 

As an example, here's the filter parameter value to include types in the ContosoUniversity.Controllers and ContosoUniversity.DAL namespaces of an assembly named ContosoUniversity: -Filter:"+[ContosoUniversity]ContosoUniversity.Controllers* +[ContosoUniversity]ContosoUniversity.DAL*"