# Creating Projects

To create a project, Code Pulse needs two things; a name, and an input file.

![New Project form, blank](resources/create-project-form-blank.png)

The name can be whatever you want it to be. It is simply used to help distinguish one project from another. You should try to pick different names for each project that you make. If you name everything the same thing, Code Pulse won't be confused, but you might. Don't worry about picking the perfect name up front, you can always change it later.

The input file must contain `.class` files (`.jar`, `.war`, `.ear`, or `.zip` file) for Java applications or .NET assembly files (`.dll`/`.exe`) and related symbol files (`.pdb`) for .NET Framework applications. 

> **Note:** most Java-based web apps are distributed as `.war` files. Often times, a `.war` file will contain `.jar` files in a special "lib" folder within itself. Code Pulse will dig into these "nested" jars during its search for `.class` files. As long as it finds at least one somewhere in the file you pick, it can use that file.

To pick a file, you can use the "Browse" button to open up a file picker dialog, or you can simply drag a file straight from your file system to the "Drag a file here" area.

![New Project form, filled](resources/create-project-form-filled.png)

Once you have filled in the form, click the "OK" button to submit it (or the "Cancel" button to clear the form). Code Pulse will start crunching the data, and send you to the [Project Details Page](Exploring-Projects.md) while it works.

Once the data is ready, the page will update to display it to you. At this point, you could choose to [share your new project](Sharing-Projects.md).