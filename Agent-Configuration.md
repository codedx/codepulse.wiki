"Tracing" (in Code Pulse's case) is the process of observing which methods are called in a Java application while that application is running. Starting the tracing process requires two primary steps:

 1. *Create a project in Code Pulse* - this lets Code Pulse figure out what it needs to know about the program it's about to observe, as well as how to represent it to you. See [[Creating Projects]].
 2. *Connect the application to Code Pulse* - the application you want to observe needs to know how to tell Code Pulse about what it's doing. This page explains how to set that up.

Once you decide you want to trace a Java application, navigate to the project you created in Code Pulse, then find the "Start Tracing" button in the trace controls, and click it. The button will give way to a message saying that it is "waiting for a trace connection". This means that Code Pulse is ready to listen. The next step is to get your application to talk to it.
Your Code Pulse installation should have come with an `agent.jar` file. You typically will not need to worry about this file, but if you need it you'll find a listing of its [[locations by platform here|Agent-Configuration#agent.jar-locations]]. The `agent.jar` is a special file that connects to your Java application, allowing it to monitor the execution of the target program and communicate with Code Pulse. Connecting it to your program is done on the command line. Locate `agent.jar`, then create the following string:

    "-javaagent:</path/to/agent.jar>=localhost:<port>"

Replace the `</path/to/agent.jar>` with the actual path in your file system to where you found `agent.jar`. Replace `<port>` with a port number. The port that Code Pulse is expecting can be found and changed via the "Options" menu at the top of the trace details screen. When you first install Code Pulse, it will probably be 8765. The port number choice is mostly arbitrary; as long as the `<port>` you use in the "javaagent" string is the same as the one Code Pulse expects, it should work.

> **Note:** on some operating systems, port numbers below 1024 require higher permissions to use. Also, try to avoid ports that are already in use. For example, a web server might be using port 8080, so you wouldn't want to use port 8080 as the `<port>`.

> **Advanced Users:** You could also change `localhost` to be an IP address. You could use this to run the traced application on one machine, and Code Pulse on another. For example, if Code Pulse is running on a machine accessible through the network at address `192.168.55.55` and listening on port `8765`, you could replace `localhost:<port>` with `192.168.55.55:8765`.

Code Pulse offers some help with the "javaagent" string if you click the gear button while Code Pulse is waiting for a trace connection. It makes an educated guess at the path to `agent.jar`, incorporating the current `<port>` setting. You can even change the `<port>` setting using the textbox labeled "Agent Port Number".

![Connection Settings Popup](resources/connection-settings-popup.png)

Once you have determined your "javaagent" string, add it to the command that is used to run your Java application.

For the purposes of this example, the "javaagent" string will be 
`"-javaagent:C:/CodePulse/agent.jar=localhost:8765"` and the command that you would enter to run your Java application *without* tracing is `java -jar myapp.jar`. All you need to do to run the application *with* tracing is add the "javaagent" string as an extra argument in the command line:

    java "-javaagent:C:/CodePulse/agent.jar=localhost:8765" -jar myapp.jar

If everything goes well, your application should start up and initiate a connection to Code Pulse. If the connection information was correct, Code Pulse will acknowledge the connection, and the "waiting for a trace connection" should be replaced with an "End Trace" button. Congratulations, you have successfully started a trace! As your application starts up, Code Pulse will start updating numbers and colors in the [[project details|Exploring Projects]] screen, and will continue to do so as the application continues to run.

If something went wrong, you'll likely see an error message in the console when you try to run your app. Most frequently, this happens because the connection information was wrong, or Code Pulse wasn't listening for any incoming connections at that time.

![Connection error in console](resources/connection-error.png)

Your application should appear to run exactly as it normally does. Communicating with Code Pulse does add some overhead, so expect some slow-down, especially when the application is CPU-intensive.

Closing the application will cause the trace to end. Alternatively, you can click the "End Trace" button to tell your application to disconnect from Code Pulse but continue to run normally.

### agent.jar Locations
You'll find the `agent.jar` file that came with your copy of Code Pulse in the following location:

- **Windows & Linux**: `agent.jar` is in the same root folder as `codepulse.exe`
- **Mac**: `agent.jar` is packaged within the application bundle. To find it:
 1. From the Finder right click on the `Code Pulse` application entry and select "Show Package Contents"
 2. A new Finder window should popup listing the Code Pulse files
 3. Navigate to `Contents/Resources/app.nw` where you'll find the `agent.jar` file