# Editor-created Menus

Where possible, the theme utilizes editor-created menus. The intent is to preserve editors' ability to edit navigation within the site editor. Unfortunately, this relies on referencing specific pattern IDs within template code. You will need to update template parts such as the header and footer to point at your project's specific menus.

Navigation strategy should be discussed in editor training.

For most sites, navigation items like the site's main nav should be manually controlled and not auto-populated as new pages are added to the site. This allows site administrators to control the navigational flow for users. For tertiary or sidebar nav, an auto-populated menu is likely a better choice for easier maintainability (fewer barriers to publishing a new page).