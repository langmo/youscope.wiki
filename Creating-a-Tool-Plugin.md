# General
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

## Creating a Tool Plugin in Eclipse
Each tool (or a several related tools) is represented in the YouScope sources as an independent project. The easiest way to create a new tool for YouScope is to start from an existing one. For this purpose, we created a special project named [_template-tool_](), which is part of the YouScope repository 