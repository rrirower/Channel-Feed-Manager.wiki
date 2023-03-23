# Introduction

The Channel Feed Manager provides a set of software tools to create and manage Roku and Amazon feed files for their associated streaming services.  The feed files are managed within a _channel library_.

The tools consist of:

* Channel Feed Manager - this is the main software tool that assists in creating and managing your Roku and Amazon feed files.
* FeedMerge - located in the _Utilities_ folder of the install, this tool is used to merge one or more JSON feed files into one.
* TrickPlayMaker - also located in the _Utilities_ folder, this tool is used to create BIF Trick Play files (.BIF).

As an added bonus, API sample code has been provided that demonstrates how to import/export external files into/from the Channel Feed Manager.  The _\Documents\Channel Feed Manager\Importers_ folder contains two "importers":

* CsvToMrssImporter - Imports CSV external files into the Channel Feed Manager.
* MrssToJsonImporter - Imports Roku MRSS files into the Channel Feed Manager.

The _\Documents\Channel Feed Manager\Exporters_ folder contains one "exporter":

* RokuJsonToAmazonFireTv - Exports the currently loaded JSON feed file as an Amazon Creator feed file for FireTv.

Please refer to the class documentation files contained in the API Code Samples zip file and the sample code for more information on the API. 