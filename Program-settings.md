The program settings form is used to configure how the software works.  It consists of several tab pages that configure a particular aspect of the software.  The pages are:

## General
![Setting tab1](https://user-images.githubusercontent.com/34550407/215275956-2b811c8c-6c39-4556-b2d5-c1033031a7d6.PNG)

On this page, you can set a backup schedule for your feed file, and enable some warnings and notifications.

## Ad breaks
![Setting tab2](https://user-images.githubusercontent.com/34550407/215276277-76bc9d14-96b7-4fc1-939b-21c3d355fa0d.PNG)

Enable the `Use predefined ad breaks` switch to automatically insert ad breaks at the specified interval in your video content.

## Urls
![Setting tab3](https://user-images.githubusercontent.com/34550407/215278317-841ae288-04dc-42f6-801b-bcf74e317e06.PNG)

This page is used to define default URL prefixes for your content.  Once defined, these prefixes will prefill the attribute fields where they are required.

## Importers
![Setting tab4](https://user-images.githubusercontent.com/34550407/215567712-03119616-ebb8-492e-b90a-6d9f4443c0e3.PNG)

The importer's tab is used to define custom code that will utilize the Channel Feed Manager [API](https://github.com/rrirower/Channel-Feed-Manager/wiki/API-(Application-Programming-Interface)) to import and convert external files into the Roku feed file format.  Two custom importers are preinstalled for you: 

* CSV to MRSS - Imports a Comma Separated Value file and converts it to a Roku MRSS feed file.
* MRSS to JSON - Imports a Roku MRSS feed file and converts it to a Roku JSON feed file.

Before using a custom importer you've written, it must be registered with the Channel Feed Manager.  You'll need to provide a description and the path to the importer dll file.  Then, click the `Register this importer` button.  To remove an importer, right-click the mouse on the Importer in the list and select an option from the menu that displays.

## Exporters
![Setting tab5](https://user-images.githubusercontent.com/34550407/215569325-6f92ed0f-c716-4cc6-a457-d2cc1968113d.PNG)

The exporter's tab is used to define custom code that will utilize the Channel Feed Manager API to export the currently loaded feed file into a custom format.  One custom exporter is preinstalled for you:

* Roku JSON to Amazon MRSS (FireTV) - Exports the current JSON feed and creates an Amazon FireTV MRSS feed file.

Before using a custom exporter you've written, it must be registered with the Channel Feed Manager.  You'll need to provide a description and the path to the exporter dll file.  Then, click the `Register this exporter` button.  To remove an exporter, right-click the mouse on the Exporter in the list and select an option from the menu that displays.

## Credits database
![searchtab](https://user-images.githubusercontent.com/34550407/229902819-94007d8a-a794-41ca-af0d-1cc27c654ff1.PNG)

The Credits tab is used to maintain a database of content Credits.  Right-click the mouse on the list and select the appropriate menu option to add, or, delete a Credit.

## Search feed
![Searchtab](https://user-images.githubusercontent.com/34550407/230477179-30ae16b6-1e98-4401-9902-4e8530a24291.PNG)

The search feed tab provides a way to specify values that are required in a search feed, but, may not be available in your channel feed.  Right-click the mouse on the list and select the appropriate menu option to add, or, delete a value.  Please refer to the Roku [Search feed spec](https://developer.roku.com/docs/specs/search/search-feed.md) for more information.