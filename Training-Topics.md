Training should focus on reviewing the [Website User Guide](https://devoted-wp-start.the-devoted.dev/website-user-guide/).

When cloning the project, update the User Guide to reflect values for your project. Add details to your projects user guide that describe:

- Design library elements (what gets set in `theme.json`)
- All available theme patterns
- All custom blocks created in the theme
  - Add readmes or usage guides where necessary.
- Any special cases or unusual changes made to meet the site's requirements.
- Links to the project's GitHub board and issue templates.

## Accessibility in Content

- Alt text for images
- Heading hierarchy + single H1s
- Writing descriptive link text
- Disabling autoplay for videos
- _more_to_come_

## Page List & Navigation

Since the secondary/sidebar navigation strategy relies on the Page List being populated with all site pages, it is important to **never edit the page list** within the navigation editor:

<img width="540" height="305" alt="Screenshot 2026-03-21 at 13 35 53" src="https://github.com/user-attachments/assets/502f695b-5398-4395-b506-47e5d6e07db8" />

Always cancel this edit when this dialog appears.

If your site needs a specific, non-autofilled menu, create a new navigation menu.

## Navigation Accessibility

Ensure navigation items have unique names. WordPress will use the menu's name as the ARIA label. If you duplicate a navigation item, ensure you rename it so it has a unique ARIA label.

<img width="718" height="366" alt="Screenshot 2026-03-18 at 8 58 02 PM" src="https://github.com/user-attachments/assets/337e1ef6-3fa0-44b7-891a-2c80d0758411" />

See [Accessibility in full site editing themes: ARIA Labels](https://fullsiteediting.com/lessons/accessibility-in-full-site-editing-themes/#h-aria-landmark-roles)

## Theme Special Cases

Also see [Changed WordPress Defaults](https://github.com/The-Devoted/devoted-wp-start/wiki/Changed-WordPress-Defaults).

- tkttkkt