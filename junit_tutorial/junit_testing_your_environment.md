# JUnit Testing in Your Environment

Running JUnit tests in your environment can be a bit tricky at first, but there are Java IDEs built to streamline this very task. Let’s learn how to  use one and get some JUnit tests running on your own system!

So far, you’ve learned the standard way to write JUnit testing and you’ve  dabbled with Codecademy’s implementation of it through something called  Hamcrest. Hamcrest is a framework meant for writing matcher objects,  allowing match rules to be defined declaratively. This gives Codecademy  the means to write custom ways to perform “match” based testing.

This article is going to refocus on the standard way  to write JUnit testing by building off what you’ve learned throughout  the JUnit Testing lesson.

------

#### To IDE or not to IDE

Terminal compilation of Java projects is fairly  straightforward but requires references to the JUnit directory and  careful directory management for where your files are stored. Working  entirely in this setting is preferable for some, especially due to the  control it provides over the compilation process, but as projects scale  larger it can start becoming a bit more tricky to upkeep.

This is where Java IDEs come in.

An **IDE** is an  integrated development environment software for building applications  that combine common developer tools into a single graphical user  interface (GUI).

IDEs typically consist of some combination of three necessary components:

- a source code editor
- local build automation
- a debugger

Eclipse and IntelliJ are two popular Java IDEs. We’ll  learn about Eclipse in this article and how to use it for your JUnit  testing and Java project development.

------

#### Eclipse

The **“Red — Green — Refactor”** mantra is a cemented practice in Test Driven Development, so much so  that certain IDEs visually color the outputs of their tests to match  this fashion.

Eclipse is one such IDE. It does this by tinting  failed tests red and tinting passed tests green. When a test is run, it  also graphically creates a “progress bar” that reflects the testing  being performed. To this effect, the bar will steadily fill with green  until it either hits a red test and turns red or completes and finishes  with a solid green bar, thus indicating all tests have passed.

The IDE also provides details on which tests ran and  whether or not they each individually passed, allowing you to track down which particular test was the one that failed. Details on the manner of the testing are also provided, for instance, what the “actual” value  was that came out of the calculation and what the test was “expecting”  it to be based on your assert statements.

To keep it simple, Eclipse will be the focus of this  article, as it’s free to find and install and has a user-friendly  layout. You can find and download the setup installer here at the [Eclipse home page](https://www.eclipse.org/).

Most Java IDEs look very similar as well, so  translating what you do in Eclipse into another Java IDE, like IntelliJ, should be easy.

##### Java Versions

Remember, JUnit 4 is specific to Java 5 and upward,  whereas JUnit 5 is Java 8 and up. Depending on which functionality you  want to use, you’ll need to make sure the proper Java is installed on  your system.

Eclipse should auto-detect your Java, but for those  who want a bit more control, you can also directly set which Java  version (that you have installed) a specific project will build and  compile with.

##### Workspaces and Building Projects

In an attempt to simplify the process of building  directories for your Java projects and compiling all your Java files  together via `javac` in your Terminal, Eclipse has a special way to build, compile, and organize your projects.

The first thing you’ll notice when running Eclipse is the creation or specification of a **workspace**.

![Workspace](https://static-assets.codecademy.com/Courses/intermediate-java/1-Workspace.png)

This workspace is a location on your machine where all the work you do through Eclipse is stored as files.

If you’re working on multiple related projects, they  can be organized in this fashion. There’s also nothing stopping you from putting all your unrelated projects in the same workspace, as they’re  all contained within their project folders and organized either way. It  often comes down to personal preference.

After establishing a workspace for Eclipse to use,  you’ll be able to open the IDE and create a new project (or open an  existing one) within the Package Explorer, or simply via the *File > New…* dropdown menu.

![Workspace](https://static-assets.codecademy.com/Courses/intermediate-java/2-File-New.png)

Within the Eclipse GUI, this Package Explorer will be where your projects can be opened, closed, modified, and compiled.

![Package Explorer](https://static-assets.codecademy.com/Courses/intermediate-java/3-Package-Explorer.png)

Now let’s talk about the process to create and run a Java project.

##### The Process

After creating a new Java project, either by  right-clicking in the Package Explorer or following the dropdown menu,  Eclipse will automatically generate a **src** directory. This directory will be where all your application classes get created, which can be further organized into **packages**. Packages help keep related Java classes contained together and help  with importing shared functionality across each package. This also helps organize test classes.

When JUnit testing, you’ll want to create a **test** directory in the same level as the **src** directory and put all test packages and classes there. It will usually be organized in the same exact fashion as the **src** directory, but with “Test” integrated into the naming conventions of  the classes and the package names being mirrored to the ones within **src**.

![Test Directory](https://static-assets.codecademy.com/Courses/intermediate-java/4-Test-Directory.png)

To run a project, Eclipse has a few variations of a  green arrow icon at the top of the window in the toolbar, which will be  referred to as the “run icon.” The two most important are the plain run  icon and the run icon with a half-green and half-red rectangle beneath  it. The former allows you to either run the project as normal or run the project as a test.

![Run Icons](https://static-assets.codecademy.com/Courses/intermediate-java/5-Run-Icons.png)

No tests will run in the first option, whereas the  second option is meant to run the tests. Eclipse supports several tools  to help with debugging as well, including breakpoint management and a  debug view, which we’ll get into later.

The second run icon option allows you to run a project “with coverage.” This will visualize how much of the code is touched by some sort of test via highlighting lines of code in green or red,  respective to whether a line was or wasn’t accessed by a test.

Each run option can also be accessed within the  Package Explorer by right-clicking on the project at the highest level.  Eclipse also allows you to run singular classes in this same way, as  well as singular methods if you right-click on a method name within a  Java class.

In other words, when it comes to Eclipse, when in doubt *try right-click*.

##### The Debug View

Double-clicking to the left of any line number will mark that line with a *breakpoint*.

![Breakpoint](https://static-assets.codecademy.com/Courses/intermediate-java/6-Breakpoint.png)

When the Java project, or any internal class or method, is run in *debug* mode, the running of the application will pause at these breakpoints  and allow you to view variables and step through your code line-by-line  within the debug view.

To access this view, you’ll have to run your  application with the little blue bug icon instead of the run icon (all  of which can be found in the same area within the toolbar and  right-click options). This will either automatically switch you into the debug view for the running of the code or require you to click the  little blue bug icon in the top right of the Eclipse GUI to manually  switch the view.

![Debug](https://static-assets.codecademy.com/Courses/intermediate-java/7-Debug.png)

Here, you can step-over or step-into each line of code manually using the buttons on the toolbar, or simply run until a  breakpoint is hit. Upon initial running, the code will always run up  until the first breakpoint.

Eclipse has much more functionality within this debug  window for you to play with, so an in-depth tutorial won’t be covered  here.

------

Eclipse has much, *much* more  to offer than the basics covered in this article, but endless resources  exist to help you figure this IDE out as well as any other IDE. Overall, this will help kick off your Java projects and get some proper testing  done in your own environment.

And remember, *“Red — Green — Refactor!”*