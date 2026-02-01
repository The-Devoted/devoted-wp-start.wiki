The Devoted theme makes the following changes to `theme.json`'s and/or WordPress's default configuration:

- [Enable Appearance Tools](#enable-appearance-tools)
- [Limit Available Units in Spacing Tools](#limit-available-units-in-spacing-tools)
- [Disable Custom Content Widths in Layout Controls](#disable-custom-content-widths-in-layout-controls)
- [Remove WordPress Core Patterns](#remove-wordpress-core-patterns)

### Enable Appearance Tools

`settings.appearanceTools: true` | [Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#appearancetools)

**Reasoning**: Provide these edit controls for all themes by default, and disable them on a case-by-case basis. 

| Default | Devoted Theme |
|---|---|
| <img width="274" height="557" alt="Screenshot 2026-01-29 at 2 26 56 PM" src="https://github.com/user-attachments/assets/6d2142ee-ad40-4a51-b62f-23745aef3828" /> | <img width="305" height="776" alt="Screenshot 2026-01-29 at 2 39 26 PM" src="https://github.com/user-attachments/assets/77e2775c-9bb1-4a74-8d8d-3f4ced5666f5" /> |

### Limit Available Units in Spacing Tools

`settings.spacing.units: [ "rem","vw","vh"]` | [Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#spacing)

**Reasoning**: Remove absolute units to help editors stay within design guidelines.

| Default | Devoted Theme |
|---|---|
| <img width="282" height="322" alt="Screenshot 2026-01-29 at 2 30 28 PM" src="https://github.com/user-attachments/assets/a03f1443-df5e-4b19-9832-dc61ad3023f6" /> | <img width="289" height="194" alt="Screenshot 2026-01-29 at 2 31 03 PM" src="https://github.com/user-attachments/assets/87fd7b1f-d19f-4a5e-a428-03b289953dd4" /> |


### Disable Custom Content Widths in Layout Controls

`settings.layout.allowCustomContentAndWideSize: false` | [Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#spacing)

**Reasoning**: Layout sizes should be enforced by the design. Remove opportunities for editors to break design patterns.

| Default | Devoted Theme |
|---|---|
| <img width="274" height="411" alt="Screenshot 2026-01-29 at 2 34 08 PM" src="https://github.com/user-attachments/assets/075e7983-3b17-4543-94f1-81837438f701" /> | <img width="379" height="281" alt="Screenshot 2026-01-29 at 2 37 10 PM" src="https://github.com/user-attachments/assets/d3947921-1dc6-4435-b072-0480e6a52cbe" /> |

### Remove WordPress Core Patterns

In `functions.php devoted_setup()` add `remove_theme_support( 'core-block-patterns' );` | [Reference](https://developer.wordpress.org/reference/functions/remove_theme_support/) | [Features that can be removed](https://developer.wordpress.org/reference/functions/add_theme_support/)

**Reasoning**: Prevent editors from departing from design.

| Default | Devoted Theme |
|---|---|
| <img width="644" height="711" alt="Screenshot 2026-01-29 at 2 35 24 PM" src="https://github.com/user-attachments/assets/db4625ad-f442-43e3-b7dd-500e2d25c95c" /> | <img width="379" height="281" alt="Screenshot 2026-01-29 at 2 37 10 PM" src="https://github.com/user-attachments/assets/36f7dd67-3c15-4284-bb2f-5c0a56087faf" /> |
