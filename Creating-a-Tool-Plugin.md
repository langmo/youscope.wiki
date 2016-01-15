# General
In this tutorial, we assume you have already downloaded the [YouScope sources](https://github.com/langmo/youscope/wiki/Downloading-YouScope-Sources) and [set-up Eclipse](https://github.com/langmo/youscope/wiki/Setting-up-Eclipse) successfully. All specific descriptions are given with respect to the English version of Eclipse Release 4.5.0 ("Mars"). We expect future releases of Eclipse to not differ significantly.

YouScope can be extended nearly everywhere, allowing to seamlessly incorporate new functionality which can even interact with parts of YouScope already existing, without the need to modify these parts.

A tool represents a special type of plugin, intended to provide small functionality typically used before starting a measurement. Different to measurements, tools are not intended for actual data collection. A tool might e.g. implement functionality to set directly the flow rate of a microfluidic pump, take an image and display it (i.e. similar to the LiveStream), or manipulate the state of some devices directly (similar to the Device Manager). Therefore, a tool provides a user interface.

# Layout of a tool plugin
As all plugins for YouScope, a "finished" tool is a Java .jar file located in the plugins directory of Java. A .jar file is very similar to a .zip archieve, and contains the .class files (the "binaries") as well as meta information about the tool telling YouScope how to integrate it. Similar to .zip files, a .jar file can be opened e.g. with [7-zip](http://www.7-zip.org/) to display its content.

The tool's jar file has the following minimal layout:

    tool.jar  
     |- META-INF  
     |   |- MANIFEST.MF  
     |   |- services  
     |       |- org.youscope.addon.tool.ToolAddonFactory  
     |- org
         |- youscope
             |- plugins
                 |- ...
                     |- MyToolFactory.class
                     |- MyTool.class

Thus, a tool plugin consists of at least the following four files explained in more detail below: 

1. MANIFEST.MF
1. org.youscope.addon.tool.ToolAddonFactory
1. _MyToolFactory_.class
1. _MyTool_.class

Note, that the names of the files, as well as the folders they are in, are fixed for 1. and 2.; in contrary, the names of 3. and 4. are typically different for each tool, as well as the path they are in.

**MANIFEST.MF**  
This file is typically created by Eclipse automatically. It contains information on the identity and location of other .jar files this .jar file depends on.

**org.youscope.addon.tool.ToolAddonFactory**  
This file contains information on which tool plugins can be found by YouScope where in the JAR file. It is a text file containing one line per plugin available in the .jar file. This line corresponds to the full path of the factory class, relative to .jar main direction, with the ending .class skipped, e.g.

    org.youscope.plugins.[...].MyToolFactory

for the example above, with [...] representing the subfolders the tool factory is located in. For more information, we refer to a documentation about the service provider mechanism in Java, e.g. https://docs.oracle.com/javase/tutorial/sound/SPI-intro.html.

**MyToolFactory.class**  
This class contains the class ("binaries") of the tool factory. A tool factory is a small class providing meta-information about the tool, like its name, and which can create the actual tool object (which is of class _MyTool_).

**MyTool.class**  
Finally, this is the Java class containing the tool itself, i.e. the user interface of the tool as well as its functionality. There might (and typically are) more class files next to MyTool.class, which typically implement "helper functionality", e.g. a sub-frame in which specific properties of the tool can be set, or similar.

# Creating a Tool Plugin in Eclipse
Each tool (or a several related tools) is represented in the YouScope sources as an independent project. The easiest way to create a new tool for YouScope is to start from an existing one. For this purpose, we created a special project named [_template-tool_](https://github.com/langmo/youscope/tree/master/template-tool), which is part of the YouScope repository. In the following, we will explain how to create and configure in Eclipse a project for a new tool, how to copy the files of the template tool, how to edit these files, and finally, how to compile the new tool.

## Creating a new project for the tool
In Eclipse, press _File_->_New_->_Java Project_. Select a name for the tool as the project name, e.g. my-first-tool. The name should not contain any white spaces or special characters. Deselect _Use default location_ and enter as the location a subfolder with the name of your project under the main folder of the YouScope sources, e.g. _C:\YouScope\sources\my-first-tool_. Press _Next_. Under the tab _Projects_, press _Add.._. Select _youscope-addon_ and _youscope-common_ and press _OK_. Press _Finish_. Note: _youscope-addon_ and _youscope-common_ are two central projects providing the basic functionality needed for your new tool.

In the _Package Explorer_ of Eclipse, the new project _my-first-tool_ should appear. If the package explorer is not visible, click _Window_->_Show View_->_Package Explorer_. Open the project and right click on _src_. Press _New_->_Package_ and enter _org.youscope.plugin.myfirsttool_. The name of the package corresponds to the folder structure in the .jar file in which your .class files will be saved, with a dot instead of a slash as a path separator. By convention, all package names of YouScope plugins start with _org.youscope.plugin_, followed by a dot and the tools names (without capitalization, dashes or similar).

## Copying and editing the template tool source files
In the _Project Explorer_, open the project _template-tool_. Mark the files _TemplateTool.java_ and _TemplateToolFactory.java_ and press Ctrl-C (respectively right-click -> copy). Mark the the newly created package of your new tool and press Ctrl-V (respectively right-click -> paste). Rename _TemplateTool.java_ to _MyFirstTool.java_ by selecting  _TemplateTool.java_ and pressing F2. Similarly, rename _TemplateToolFactory.java_ to _MyFirstToolFactory.java_.

Now, copy the whole folder _META-INF_ from the _template-tool_ project to your project. Open the file _META-INF/services/org.youscope.addon.tool.ToolAddonFactory_ by double clicking on it. A text editor should open. Change the content from _org.youscope.template.tool.TemplateToolFactory_ to _org.youscope.plugin.myfirsttool.MyFirstToolFactory_. This allows YouScope, after you compiled the tool into a .jar file, to find your tool in the .jar file.

You do not have to change anything in _MyFirstToolFactory.java_, but a few small changes are necessary for _MyFirstTool.java_: Double click on _MyFirstTool.java_. In the code editor, the source code of the tool should open. This source code is extensively commented to help you develop your first tool. Here, we only provide you with information on what you **have to** edit. First, change the value of the variable `TYPE_IDENTIFIER` as explained in the comment above. Then, change the name to be displayed in YouScope for your tool, by replacing `"Template Tool"` by "My First Tool" in the function of `getMetadata()`. Finally, change the folder under which you want to display the tool in the tool menu of YouScope. This folder corresponds to the String array currently set to contain `"Templates"` as the only elements. Every sub-folder is an own string in this array. The array might also be empty.

You can now start to edit the user interface of the tool, by changing the content of the function `createUI()`.

## Compiling the tool and creating the .jar file.
After you have finished modifying the source code of your tool, press _File_->_Export_. Select _Java_->_JAR file_ and press _Next_. Select the project containing your tool. The whole project! Select as the path in the export destination a file named `my-first-tool.jar` in the YouScope plugins directory, e.g. `C:\Program Files\YouScope\plugins\my-first-tool.jar`. Press two times _Next_. Select _Use existing manifest from workspace_ and press _Browse_. Select the manifest file of your project, e.g. _my-first-project_->_META-INF_->_MANIFEST.MF_. Press _Finish_.

You successfully compiled your tool. Note: For the tool to show up in YouScope, you have to restart YouScope. Besides the information provided in the template project, we recommend taking a look at the sources of already existing plugins, ideally at plugins implementing a similar functionality as you are planning to implement.

## Share your plugin!
Without question, you are becoming the "owner" of your new YouScope plugin. Nevertheless, if your plugin implements some functionality of general interest (i.e. something somebody else might also want to use), you might consider providing us with the source code of the plugin such that we can integrate it into the official YouScope releases. Either send us a pull request via git, or just write us a mail: [info@youscope.org](mailto:info@youscope.org). Due to legal reasons, you also have to provide us with sufficient rights to use your tool, which typically requires that you put your project under the GNU general public license, or a license compatible therewith. This, of course, also requires that you have the corresponding rights yourself. If you are unsure, contact us.

## Editing existing tools and other parts of YouScope
While you are clearly allowed to simply edit existing tools which already "nearly" do what you need, we discourage this. The reason therefore is that you likely want to keep these changes even when switching to a newer version of YouScope. Except when you are proficient enough in Java and have time enough to write clean code, it is not unlikely that we cannot integrate your code changes into the official YouScope repository due to quality reasons. If you are, however, proficient enough and want to contribute to the official branch of YouScope, contact us by mail before starting to code: [info@youscope.org](mailto:info@youscope.org). Thus, we can make sure nobody else is editing the code changes at the same time (and avoid merging), and that your intended changes might not break use-cases you might not be aware of. This should not mean that we wouldn't be happy to have you in the team, but rather, that a certain amount of coordination seems necessary.

In all other cases we, thus, recommend to simply copy the code of an existing plugin into a new project and make your changes there. In this way, your plugin becomes independent, and could also become easier a part of YouScope lateron, living side-by-side or eventually replacing the original plugin. When doing so, make sure that you change the package name, all type identifiers and similar identifiers which have to be unique.

We even more want to discourage you to make changes in the core code of YouScope. This core consists of the the projects youscope-addon, youscope-client, youscope-client-uielements, youscope-common, youscope-server, and youscope-starter. These projects are very sensitive to errors which could propagate through large parts of YouScope and render YouScope practically unusable. As a rule of thumb: when you are creating a plugin, you should only edit the source of this plugin. An exception are small code fixes of errors, which you should however submit quickly to us (e.g. by a git pull request). Another exception is if you want to become part of the YouScope development team. In all other cases, it might be more appropriate to write us a mail stating which feature you are missing instead of just changing eventually large parts of the core code of YouScope without notice, and expecting us to take over these codes afterwards.