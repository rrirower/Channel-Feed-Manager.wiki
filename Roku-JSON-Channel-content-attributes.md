
![Json content attributes](https://github.com/rrirower/Channel-Feed-Manager/assets/34550407/dacc5468-ab9d-4441-960f-f640b141752f)


The channel contents attribute form is used to define the various attributes of your video content.  Each content type requires the use of certain attributes.  Therefore, not all of the above attributes may be required depending on the type of video content you are defining.  Refer to the [Roku Direct Publisher Feed](https://developer.roku.com/docs/specs/direct-publisher-feed-specs/json-dp-spec.md#content-types) specification for more info on required content attributes.

## Predefined ad breaks
If you've enabled the `Use predefined ad breaks` switch in the [Program settings](https://github.com/rrirower/Channel-Feed-Manager/wiki/Program-settings), clicking the `Calculate adbreaks` button, will insert an ad break in your content at the requested interval.

## Attribute context menu
Click the context menu button next to each list title, or, click the right mouse button on the various attribute lists above for more options.  A context menu with the following options will appear:

* `Add a new item` - This option is used to add a new item to the specified list.  Default values are provided.  Double-click on a field of the new item to update its contents.
* `Delete this item` - Remove the selected item from the list.
* `View the media at this URL` - If this list contains video items, you can play the selected video.
* `Delete ALL items` - Removes all items from the list.

***
Click the `Add this content to my feed` (or, `Update this content`) button after making changes to the content attributes.  The content type will be added or updated in your feed file.