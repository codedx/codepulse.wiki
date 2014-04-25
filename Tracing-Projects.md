This page describes the *trace controls* (found on the [[project details|Exploring Projects]] screen), as well as how the project details screen reacts to your program while it is being traced.

> **Note:** This page assumes you know how to run your Java application in "tracing" mode. To learn how to do this, check out the [[Agent Configuration]] page. It also mentions the treemap and application inventory, which are introduced on the [[Exploring Projects]] page.

### The Trace Controls

The trace controls are found on the right side of the project details page.

![Trace Controls](http://placehold.it/200x500&text=Placeholder)

When you visit the project details page, the most prominent section in the trace controls is the "Start Tracing" button. Clicking this tells Code Pulse to start listening for new tracing connections (see the Agent Configuration page). Once a tracing connection is established, Code Pulse can listen as new tracing information is sent through the connection. While tracing, the "Start Tracing" button is replaced with a "Stop Tracing" button. Clicking this will tell Code Pulse to close the tracing connection and stop listening for new data. Another way to stop tracing is to let the traced application close normally.

Below the "Start/Stop Tracing" button, you will find the *treemap legend*, *timing filter*, and *recordings*. Each of these controls have a similar purpose, though their interactions differ slightly from each other. They each remember which methods were traced during their respective lifespans. Each is associated with a color. When selected, methods that were traced during the selected control's lifespan become highlighted in the treemap with that color. 

To change a control's associated color, click on the color swatch (the square next to its name) to open a color chooser popup. Once you find a color that you like, click the "OK" button. Clicking the "Cancel" button, or anywhere outside the popup will close the popup and set the color back to whatever it was before you opened the color chooser.

"All Activity" and "Overlaps" are always implicitly selected. The "All Activity" color is used as the default color for any method that was traced *ever*. If other selections are made, the "All Activity" color gives way to those other selections, and fades away to become less prominent. The "Overlaps" color is used when a method was traced by multiple selected recordings.

The "Timing Filter" represents methods that were traced within a recent time window, for example, the "latest 10 seconds". It has a drop-down menu that allows you to select different time windows by clicking.

Recordings are controls that you add, which run until you stop them. To start a recording, simply click the "Start a Recording" button. *(Note: the "Start a Recording" button is only available while tracing.)* New recordings are initially untitled. You can change a recording's name at any time via the recording's drop-down menu.

![Recording Menu Open](http://placehold.it/200x200&text=(Placeholder))

You can stop or delete existing recordings at any time, from their drop-down menu. Once a recording is stopped, it does not start again. Any new activity in the traced application will be ignored by that recording. A stopped recording remembers all activity that it saw while it was running, so it can still be selected to view its information. Deleting a recording completely removes it, and cannot be undone.

By selecting a recording or the timing filter, the rest of the screen reacts, displaying information about the traced methods that were called during that recording. To select one, simply click on its name. The package list will update its "Percent Coverage" column to reflect the methods covered by the selected recording. (When there is no selection, the package list shows the percent coverage of the entire trace, regardless of recordings). The treemap will update its colors to indicate which of the displayed methods were traced during the selected recording. (If multiple recordings are selected, and a method was traced by more than one of them, the treemap will use the "Overlaps" color, rather than randomly choosing a recording's color). The treemap's tool tips will also show information about which recordings observed their respective methods.

![Treemap with recordings selected and tooltip](http://placehold.it/500x500&text=Placeholder)

### During Tracing

While tracing your Java application, Code Pulse listens to find out which methods were called. Whenever a method is called, the parts of the screen corresponding to that method are highlighted. In the treemap, the corresponding node will flash orange and eventually fade back to its original color. The same orange flashing effect will happen with the method's associated parents in the application inventory.

Code Pulse is a code coverage tool, so of course it helps you see how many of the methods were called overall. The best way to see the total run-time code coverage of your program is to watch the application inventory's "Percent Coverage" column. Each item has a bar fill that indicates the percentage of methods belonging to that item that were called during tracing. Another way is to watch the treemap. Since it colors items based on whether they were encountered during tracing, you can get a rough idea of what proportion of the program was actually executed by seeing how much of the treemap is colored in.

Your selections in the trace controls affect what coverage information is shown in the application inventory and the treemap. With no selections in the trace controls, Code Pulse will show you the grand total of coverage. When you select a recording or the timing filter, it switches over to show you the coverage information specific to that particular control. Selecting multiple controls will show the union set of coverage between your selections.

![Coverage](http://placehold.it/500x500&text=Placeholder)
