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

## Navigation Accessibility

Ensure navigation items have unique names. WordPress will use the menu's name as the ARIA label. If you duplicate a navigation item, ensure you rename it so it has a unique ARIA label.

<img width="718" height="366" alt="Screenshot 2026-03-18 at 8 58 02 PM" src="https://github.com/user-attachments/assets/337e1ef6-3fa0-44b7-891a-2c80d0758411" />

See [Accessibility in full site editing themes: ARIA Labels](https://fullsiteediting.com/lessons/accessibility-in-full-site-editing-themes/#h-aria-landmark-roles)

## Secondary Navigation

The custom pattern `Secondary Nav` can be used for typical secondary (sidebar) navigation. This pattern utilizes the [Page List block](https://wordpress.org/documentation/article/page-list-block/) in order to generate secondary navigation without the need for manual addition of pages (unlike the main navigation or other menus using the Navigation block). The pattern will print a contextual menu for the page. This contextual menu will include a link to the top level page of that section, and the nav tree for the rest of the section.

Since this navigation strategy relies on the Page List being populated with all site pages, it is important to **never edit the page list** within the navigation editor:

<img width="540" height="305" alt="Screenshot 2026-03-21 at 13 35 53" src="https://github.com/user-attachments/assets/502f695b-5398-4395-b506-47e5d6e07db8" />

Always cancel this edit when this dialog appears.

If your site needs a specific, non-autofilled menu, create a new navigation menu.

