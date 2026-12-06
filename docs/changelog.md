[Home](https://peter88213.github.io/novelibre-en/) > [nv_zim plugin](../) > Changelog

------------------------------------------------------------------------

## Changelog

### Version 5.12.3

Improved handling of links when using multiple operating systems

- Storing abreviated links (using the "~" shortcut for the home directory).

API: 5.67
Based on novelibre 5.67.3


### Version 5.11.3

- The pop-up dialogs are now always-on-top and non-resizable.

API: 5.63
Based on novelibre 5.65.1


### Version 5.11.2

- Fixed a bug where a new project wiki cannot be written if the name contains a percent character.
- Displaying an error message if the project wiki is deleted from outsides during the current session.
- Using the novelibre 5.63+ help service.
- Refactored the code.

API: 5.63
Based on novelibre 5.63.2


### Version 5.10.0

- Changed keyboard settings to avoid `Alt`-mouseclick, which may be reserved by Linux desktops:
  - Deleting page links via `Shift`-mousecklick.

API: 5.44
Based on novelibre 5.60.0


### Version 5.9.5

- Fixed a bug where broken direct links aren't substituted with relative links.

API: 5.44
Based on novelibre 5.59.0


### Version 5.9.4

- Refactored, adding platform settings.

API: 5.44
Based on novelibre 5.53.4


### Version 5.9.3

- Using the toolbar and menu methods provided with novelibre 5.44.
- Refactored Plugin._add_buttons()

API: 5.44
Based on novelibre 5.44.3


### Version 5.8.0

- Under Linux, the *idle3* package is no longer needed for displaying tooltips.

API: 5.35
Based on novelibre 5.35.1


### Version 5.7.0

- No longer assigning wiki pages to the plot lines.

> [!NOTE]
> If you already have assigned wiki pages to plot lines, 
> you may want to add the corresponding *.txt* files to the regular links. 
> Then remove the plot line's wiki links via the 
> **Tools > Zim Desktop Wiki > Remove wiki links** command.


API: 5.34
Based on novelibre 5.34.1



### Version 5.6.1

- Linking matching wiki pages is optional.
- Clicking on the Wiki page button while holding down the `Alt` key
removes the link after confirmation.

API: 5.34
Based on novelibre 5.34.1


### Version 5.5.0

- When creating a character page, use the custom field names. Closes #7.

API: 5.34
Based on novelibre 5.34.1


### Version 5.4.1

- Re-enabling the creation of new wiki pages when the project is locked.

API: 5.17
Based on novelibre 5.29.8 (5.30.0)


### Version 5.4.0

- Assigning wiki pages to the plot lines.
- No longer creating new wiki page links when the project is locked.

API: 5.17
Based on novelibre 5.29.8


### Version 5.3.1

- Added icon to the menu entries.
- Assigned icon to the element buttons.
- Reformatted the code according to PEP-8.

API: 5.17
Based on novelibre 5.29.3


### Version 5.2.2

- Refactored the code for better maintainability.

API: 5.17
Based on novelibre 5.26.4


### Version 5.2.0

- Disabling the "Create project wiki" and "Remove wiki links" menu entries when the project
is locked.

API: 5.17
Based on novelibre 5.25.2


### Version 5.1.1

- "Open project wiki" now reopens the last active page.

API: 5.17
Based on novelibre 5.19.0


### Version 5.1.0

- Updated the messaging.

API: 5.17
Based on novelibre 5.17.0


### Version 5.0.2

- No longer asking for page creation if wiki creation is cancelled.

API: 5.0
Based on novelibre 5.16.0


### Version 5.0.1

- Fixed a bug where an exception is raised with Python versions prior to 3.10.
- Added a Linux Zim installation path to the list of default paths.

API: 5.0
Based on novelibre 5.12.3


### Version 5.0.0

- Adding a "Zim Desktop Wiki" submenu to the "Tools" menu. 
- Adding a "Wiki page" button to the book/character/location/item properties views' "Links" title bars.
- Adding a special opener for Zim pages to the novelibre link processor.

API: 5.0
Based on novelibre 5.0.28
