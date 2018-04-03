# Exploring Projects

When you create or import a project, Code Pulse will send you to a screen where it can show you its initial findings. You can also navigate to any project using the project list.

You haven't done any tracing on the project when it is first created, so at that point all it can show you is information about the code that was analyzed. There is a lot on the project details screen, and once you start tracing, a lot happens. This section describes what you'll find on the screen *before* doing any tracing.

> **Note:** "code" as mentioned above refers to either Java byte code, which comes from `.class` files, and is created when Java source code is compiled, or .NET Framework IL code, which comes from compiling .NET Framework source code.

### The Header

At the top of the screen, the header contains a bunch of info.

![project-header](resources/project-header.png)

The "Projects" button slides the project list into view. You can use it to [manage projects](Managing-Projects.md).

To the right of the "Projects" button, the current project's name is displayed. If the project happens to have the same name as another project, you'll see a warning suggesting that you change the name. You can change a project's name by clicking on its name display in this header area, type a new name in the text field that appears, then press Enter.

The "Export" link can be used to export a copy of your project for sharing, just like the export links in the [project list](Managing-Projects.md).

### The Application Inventory

The application inventory shows a high level view of the components that Code Pulse analyzed in your project. The inventory is represented as a tree list; each component is represented as an item in the list, and each component's children are represented as sub-items of its respective item.

> When creating a Java project, Code Pulse searches for `.class` files within the chosen input file (which is some sort of compressed archive). When it finds `.class` files, the corresponding classes are assigned to the "Classes" group. When it finds `.jar` or other compressed archives within the main file, it assigns any `.class` files within that sub-archive to the "Jars" group. When it finds a `.jsp` file, it creates a corresponding entry under the "JSPs" group.
> When creating a .NET Framework project, Code Pulse searches `.dll`/`.exe` files and uses related `.pdb` files to find classes assigned to namespace groups.

Each item in the application inventory has the following sections, listed from left to right:

 - **expand/collapse button** If the item has children in the package/group hierarchy, there will be a "+" button at the far left. Clicking the button expands the item's children. Clicking it again collapses the children.
 - **selection check box** Clicking this box selects the corresponding item and all of its children. Selected items are then displayed in the [treemap](#the-treemap).
 - **name** Displays the name of the package or group. Clicking the name also counts as clicking on the selection check box.

   > **Note:** In some cases, Code Pulse needs to make the distinction between "classes in package 'com.foo.bar'" and "classes in package 'com.foo.bar' and any of its sub-packages". If there is the need to express the former ("classes in package 'com.foo.bar' but *not* its sub-packages), Code Pulse will generate a "\<self\>" node to represent it, as a child of the package it represents.
 
 - **trace selection check box** This check box is used to determine which classes will be instrumented when tracing is in progress. Anything not checked here will not be considered for tracing. This is useful in case you picked a large `.war` file to create your project, but it includes a lot of third-party dependencies that you don't actually want to trace. By default, Code Pulse will pick classes from the "Classes" and "JSPs" groups to be instrumented, ignoring classes from the "Jars" group.

	> **Note:** The trace selection check box applies only to Java projects. For .NET projects, use the filter feature of the Code Pulse .NET Tracer. For more details, refer to [Agent Configuration](Agent-Configuration.md).
	
 - **method count** Shows the total number of methods found within the package/group and any of its children.
 - **percent coverage** A bar chart that shows the percentage of methods that have been encountered by the trace (affected by selections in the [trace controls](#the-trace-controls)) While the trace is running, these bars will generally grow, as methods in the program are encountered.

 > **Note:** When the [treemap](#the-treemap) is in view, the percent coverage bars are collapsed; only the percent label is visible instead of the bar.

### The Treemap

A [treemap](http://en.wikipedia.org/wiki/Treemapping) is a visualization that displays hierarchical data by using nested rectangles. In Code Pulse's case, we display selected content from the [application inventory](#the-application-inventory). 

When you open the project details screen, the treemap is hidden in a "drawer", behind the [trace controls](#the-trace-controls). To "open" the drawer, click on the button with the triangle icon in the [application inventory](#the-application-inventory)'s header. Initially, the treemap will only show a prompt asking you to select items from the application inventory:

![empty treemap](resources/treemap-empty.png)

The selection of items in the application inventory controls the contents of the treemap. No selection means no content. By selecting an item like `com.foo.bar` from the "Classes" group, the treemap will change to display a visualization of the packages, classes, and methods within `com.foo.bar`.

![populated treemap](resources/treemap-populated.png)

Once you've selected something for the treemap to display, hovering the mouse over the treemap will display a tool tip with more info about the particular "node" you are pointing to. In all cases, it will display some contextual information about where the node exists; for example, if you point to a method, the tool tip will show you what package and class that method belongs to. Also for methods, the tool tip's title shows the method's "signature" (i.e. `public void foo(Object, String)`) If a node has not been selected for tracing (by the "trace selection check box" in the application inventory), it is indicated in the tool tip.

![treemap tooltip](resources/treemap-tooltip-not-traced.png)

The area of each method displayed in the treemap is proportional to the number of instructions ([Java instructions](http://en.wikipedia.org/wiki/Java_bytecode_instruction_listings) or [.NET Framework instructions](https://en.wikipedia.org/wiki/List_of_CIL_instructions)) in the method. Classes are sized to fit their children, and packages (and groups) are sized to fit their own children plus a small area to show their name.
The name area is not always wide enough to fit the entire name. For example, a package named `com.example.foo.bar.example` may be displayed as "example" because the area wasn't wide enough to fit the entire text. You can always see the full text in the tool tip by mousing over the package's title area.

Once you've started tracing, the treemap will start reacting to the new information that Code Pulse finds. To learn more about what happens, check out the [Tracing Projects](Tracing-Projects.md) page.

### The Trace Controls

The trace controls are found on the right-hand side of the project details screen. They provide a means of controlling what is highlighted on the treemap during a trace as well organizing trace activity into *Recordings*. To learn how to use the trace controls, read up on [Tracing Projects](Tracing-Projects.md).

![trace controls](resources/trace-controls.png)

