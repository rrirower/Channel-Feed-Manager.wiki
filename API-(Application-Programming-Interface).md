Channel Feed Manager exposes an API that you can leverage to write your own code to interface with the Channel Feed Manager.  Your code must support .NET 7.0 (ie. C#) and follow these guidelines.  Please refer to the installed Class documentation for the sample files and the API usage. Please address all API questions/discussions in the [API discussion forum.](https://github.com/rrirower/Channel-Feed-Manager/discussions/categories/api-application-programing-interface)

### General

You must create your code as a Class Library so that it can be called by the Channel Feed Manager.
You must provide class method implementations for the following methods that are called at various times by the Channel Feed Manager.
You must call the base class of the method before executing your code.

### Importers

Methods that must be implemented:

_protected override bool Init(string importpath)_  
* This method is used to initialize the Import process.  You should perform any extra initialization after calling the base class method.

_protected override bool Import()_  
* This method is used to handle the import process.  You add code that processes an import source and calls methods to convert it to JSON or MRSS.

_protected override bool Cleanup()_  
* This method is used to 'clean up' any resources that you may have allocated once the import process is complete.

### Exporters

Methods that must be implemented:

_protected override bool Init()_  
* This method is used to initialize the Export process.  You should perform any extra initialization after calling the base class method.

_protected override bool Export()_  
* This method is used to handle the export process.  You add code that reads the currently loaded feed file and exports it to another file format.

_protected override bool Cleanup()_  
* This method is used to 'clean up' any resources that you may have allocated once the export process is complete.

### Updaters

A sample project (RokuJsonFeedUpdater) demonstrates how to perform block updates on your feed files.  The sample shows that you can write code to update multiple objects within your feed file.