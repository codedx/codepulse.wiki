#Overview

Code Pulse is a code coverage tool that works on Java programs in real time, showing you what code was called, when it was called. 

**TODO**

#The Home Screen

When you open Code Pulse, it displays a loading indicator while the underlying components are initialized. Once it is ready, you will see the main screen.

![The main screen](http://placehold.it/900x600&text=Main+Screen+(Placeholder))

There are three main components on the main screen; the [new trace form](#creating-traces), the [import trace form](#importing-traces), and the [trace list](#the-trace-list). The two forms are accessible via their respective tabs, and the trace list is on the side of the page. Each section is described in more detail below.

##Creating Traces

To create a trace, Code Pulse needs two things; a name, and an input file.

![New Trace Form](http://placehold.it/500x400&text=New+Trace+Form+(Placeholder))

The name can be whatever you want it to be. It is simply used to help distinguish one trace from another. You should try to pick different names for each trace that you make. If you name everything the same thing, Code Pulse won't be confused, but you might. Don't worry about picking the perfect name up front, you can always change it later.

The input file must be compressed folder containing `.class` files. Generally this will be a `.jar`, `.war`, or `.zip` file. 

> **Note:** most Java-based web apps are distributed as `.war` files. Often times, a `.war` file will contain `.jar` files in a special "lib" folder within itself. Code Pulse will dig into these "nested" jars during its search for `.class` files. As long as it finds at least one somewhere in the file you pick, it can use that file.

To pick a file, you can use the "Browse" button to open up a file picker dialog, or you can simply drag a file straight from your file system to the "Drag a file here" area.

Once you have filled in the form, click the "OK" button to submit it (or the "Cancel" button to clear the form). Code Pulse will start crunching the data, showing you the [trace details](#trace-details) screen when it has finished.

##Importing Traces

Traces can be shared. You can export traces by clicking the "export" links in either the [trace-list](#the-trace-list) or [trace deatils](#trace-details) screen. Exported traces have a `.pulse` file extension. Once exported, you can import it back into Code Pulse via the "Import Trace" form on the [home screen](#the-home-screen). You could even send the file to someone else and they could import it with their own Code Pulse.

![Import Trace Form](http://placehold.it/500x400&text=Import+Trace+Form+(Placeholder))

The import trace form and its controls are almost exactly like the [new trace form](#creating-traces), except that you don't need to pick a name; the name is included in the exported trace file. Simply pick the trace file (`.pulse` file) that you want to import, then click OK.

##The Trace List

As you create and import traces, they will be added into the trace list. This list serves as navigation between different traces, as well as some high-level controls for individual traces. The trace list is accessible from anywhere in Code Pulse; on the [home screen](#the home screen), it is visible by default; on the [trace details](#trace-details) screen, clicking the "Traces" button will cause it to slide into view.

![Trace List](http://placehold.it/300x600&text=Trace+List+(Placeholder))

Each entry in the trace list is a trace that you created or imported. The trace's name serves as a link to the [details](#trace-details) for that trace. Each entry shows the time when the trace was originally created. If it was imported, it also shows the time when it was imported to your Code Pulse. Each item also provides an export and delete link.

While on any [trace details](#trace-details) page, the trace list also includes links at the bottom for [creating new traces](#creating-traces) and [importing traces](#importing-traces). The [home screen](#the-home-screen) version doesn't have these links because they would be redundant.

#Trace Details

**TODO**