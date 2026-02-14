## Navigation Strategy

Navigation strategy should be discussed in editor training.

For most sites, navigation items like the site's main nav should be manually controlled and not auto-populated as new pages are added to the site. This allows site administrators to control the navigational flow for users. For tertiary or sidebar nav, an auto-populated menu is likely a better choice for easier maintainability (fewer barriers to publishing a new page).

## Editor-created Menus

The theme utilizes editor-created menus for areas like header & footer. The intent is to preserve editors' ability to edit navigation within the site editor. Unfortunately, this relies on referencing specific pattern IDs within template code. You will need to update template parts such as the header and footer to point at your project's specific menus.

```html
<!-- template-parts/header.html -->
<!-- wp:navigation {"ref":62} /-->
```

_Change "62" as needed to point at your site's menus created within the Site Editor._