# Tracing Projects

In this section you'll find a description of how to trace a project and interact with Code Pulse during a trace.

> **Note:** This page assumes you know how to run your application in "tracing" mode. To learn how to do this, check out the [Agent Configuration](Agent-Configuration.md) section. It also mentions the treemap and application inventory, which are introduced on the [Exploring Projects](Exploring-Projects.md) section.

### Initializing a Trace
The first step in initializing a new trace is to configure Code Pulse to monitor your target application using the Code Pulse agent. Instructions on how to do so are provided in the [Agent Configuration](Agent-Configuration.md) section.

With both Code Pulse and the target application configured, you should be ready to startup the target application. If the agent connects successfully to your running Code Pulse instance, you'll see the following notification popup on your screen:

![trace connected](resources/trace-connected-status.png)

If the current project you're viewing isn't the one you want to associate the trace with, you have the option of selecting a different project, including creating a new one if needed. (click *another project* and then choose the *New Project* option).

Once the association has been made, the trace status indicator at the top right of the application will change to its running state indicating that the agent is active and sending data as expected to Code Pulse.

![trace-active-status.png](resources/trace-active-status.png)

To stop an active trace you can either stop it from Code Pulse or just stop the target application itself. To stop the trace from Code Pulse, click on the trace status button (the gear icon on the top right of the application) and select the *Stop Tracing* button. *Note that this button is only visible when a trace is active*.

![trace-stop-button.png](resources/trace-stop-button.png)

### During Tracing

While tracing your application, Code Pulse listens to find out which methods were called. Whenever a method is called, the parts of the screen corresponding to that method are highlighted. In the treemap, the corresponding node will flash orange and eventually fade back to its original color. The same orange flashing effect will happen with the method's associated parents in the application inventory.

Code Pulse is a code coverage tool, so of course it helps you see how many of the methods were called overall. The best way to see the total run-time code coverage of your program is to watch the application inventory's *Percent Coverage* column. Each item has a bar fill that indicates the percentage of methods belonging to that item that were called during tracing. Another way is to watch the treemap. Since it colors items based on whether they were encountered during tracing, you can get a rough idea of what proportion of the program was actually executed by seeing how much of the treemap is colored in.

Your selections in the trace controls affect what coverage information is shown in the application inventory and the treemap. With no selections in the trace controls, Code Pulse will show you the grand total of coverage. When you select a recording or the timing filter, it switches over to show you the coverage information specific to that particular control. Selecting multiple controls will show the union set of coverage between your selections.

![treemap-overlaps.png](resources/treemap-overlaps.png)

### The Trace Controls

The right side of the Project Details page is dedicated to the treemap and trace organization controls.

![trace-controls.png](resources/trace-controls.png)

At the top of the trace controls sidebar you will find the *Treemap Legend* area followed by the *Recordings* area. 

#### Treemap Legend
As methods are called or JSP files visited, the treemap will flash highlight the corresponding node to indicate the real-time activity. In addition, these methods and/or JSP files that have been visited are then flagged as covered and get the *All Activity* color from the *Treemap Legend*. This color can be changed by clicking on the color swatch to the left of the *All Activity* text (see the "Colors" subsection for details on how to do so).

By default all the activity from the start of the strace is highlighted in the treemap for the currently selected code groupings. However, as needed you can elect to highlight trace activity from a number of different timing options by clicking on the activity ticker icon to the right of the *All Activity* legend entry.

![treemap-legend-timed-activity.png](resources/treemap-legend-timed-activity.png)

When multiple recordings (described in the "Recordings" subsection a few paragraphs down) are selected, the overlapping coverage is highlighted using the *Overlaps* color from the legend. Similar to all colored options, you can set a different color for overlapping nodes.

#### Recordings
To enable trace activity organization, *Recordings* are made available to the user. Just like with an A/V recording, the trace recording will keep a record of coverage activity from the moment you create a recording to the moment you stop it.

To start a recording, simply click the *Start a Recording* button. *(Note: the Start a Recording button is only enabled while tracing.)* New recordings are initially untitled. You can change a recording's name at any time via the recording's drop-down menu.

![trace-controls-recording-options.pn](resources/trace-controls-recording-options.png)

You can stop or delete existing recordings at any time, from their drop-down menu. Once a recording is stopped, it does not start again. Any new activity in the traced application will be ignored by that recording. A stopped recording remembers all activity that it saw while it was running, so it can still be selected to view its information. Deleting a recording completely removes it, and cannot be undone. **However, note that deleting a recording does not delete the coverage information that was tracked for the overall trace. Recordings are merely time markers and do not "own" the trace data they group.**

By selecting a recording the rest of the screen reacts displaying information about the traced methods that were called during that recording. To select one, simply click on its name. The *Application Inventory* will update its *Percent Coverage* column to reflect the methods covered by the selected recording. When there is no selection, the coverage data is for the entire trace, regardless of recordings. The treemap will update its colors to indicate which of the displayed methods were traced during the selected recording. If multiple recordings are selected, and a method was traced by more than one of them, the treemap will use the *Overlaps* color, rather than randomly choosing a recording's color. The treemap's tool tips will also show information about which recordings observed their respective methods.

![treemap-recording-selected.png](resources/treemap-recording-selected.png)

#### Colors

To change a control's associated color, click on the color swatch (the colored square next to its name) to open a color chooser popup. Once you find a color that you like, click the *OK* button. Clicking the *Cancel* button, or anywhere outside the popup will close the popup and set the color back to whatever it was before you opened the color chooser.

If you ever want to go back to the default colors, you can use the *Reset colors* button at the bottom of the area.

*All Activity* and *Overlaps* are always implicitly selected. The *All Activity* color is used as the default color for any method that was traced. If other selections are made, the *All Activity* color gives way to those other selections, and fades away to become less prominent. The *Overlaps* color is used when a method was traced by multiple selected recordings.