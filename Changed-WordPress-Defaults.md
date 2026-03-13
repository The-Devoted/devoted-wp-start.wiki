The Devoted theme makes the following changes to `theme.json`'s and/or WordPress's default configuration:

### Block Editor Settings

- [Enable Appearance Tools](#enable-appearance-tools)
- [Limit Available Units in Spacing Tools](#limit-available-units-in-spacing-tools)
- [Disable Custom Spacing Values in Dimensions](#disable-custom-spacing-values-in-dimensions)
- [Disable Custom Content Widths in Layout Controls](#disable-custom-content-widths-in-layout-controls)
- [Disable Custom Gradients and Duotones](#disable-custom-gradients-and-duotones)

### Blocks & Patterns

- [Remove WordPress Core Patterns](#remove-wordpress-core-patterns)
- [Remove the Spacer Block](#remove-the-spacer-block)

## Block Editor Settings

### Enable Appearance Tools

| File | Value | Reference |
|---|---|---|
| `theme.json` | `settings.appearanceTools: true` | [theme.json Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#appearancetools) |

#### Why Enable Appearance Tools?

For sites in development, we reason that it is better to expose all the settings by default. Should they not be needed by the site utilizing the starter kit, they can be disabled entirely or turned off on a case-by-case basis to best fit the sites's editor's needs. Especially since Appearance Tools enables so many tools that editors may expect to see in the block editor. If your site doesn't need these tools, or if these tools would provide editors too much design control, turn them off. You can also turn off each individual tool. For example, enable Appearance Tools, but disable the ability to set sticky position on elements.

#### Screenshots

| Default | Devoted Theme |
|---|---|
| <img width="274" height="557" alt="Screenshot 2026-01-29 at 2 26 56 PM" src="https://github.com/user-attachments/assets/6d2142ee-ad40-4a51-b62f-23745aef3828" /> | <img width="305" height="776" alt="Screenshot 2026-01-29 at 2 39 26 PM" src="https://github.com/user-attachments/assets/77e2775c-9bb1-4a74-8d8d-3f4ced5666f5" /> |

### Limit Available Units in Spacing Tools

| File | Value | Reference |
|---|---|---|
| `theme.json` | `settings.spacing.units: [ "rem","vw","vh"]` | [theme.json Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#spacing) |

#### Why Limit Units? 

We've removed absolute units from the spacing tools for two reasons. First, to help editors more easily stay within design guidelines. Second, to ensure responsive behavior is preserved. In most cases, editors should not need to edit units at all: most controls should have preset steps (small, medium, large, etc). For cases where editors do need to enter an exact spacing value, we remove their ability to enter absolute units and break responsive layouts.

#### Screenshots

| Default | Devoted Theme |
|---|---|
| <img width="282" height="322" alt="Screenshot 2026-01-29 at 2 30 28 PM" src="https://github.com/user-attachments/assets/a03f1443-df5e-4b19-9832-dc61ad3023f6" /> | <img width="289" height="194" alt="Screenshot 2026-01-29 at 2 31 03 PM" src="https://github.com/user-attachments/assets/87fd7b1f-d19f-4a5e-a428-03b289953dd4" /> |

### Disable Custom Spacing Values in Dimensions

`settings.spacing. customSpacingSize: false` | [Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#spacing)

#### Why Disable Custom Spacing Values?

Each site's design system will define a spacing scale. Those values should be defined in `theme.json` for editors to use in spacing tools. Typically we use "tee shirt sizing" naming conventions for values (small, medium, large, extra large, etc). This helps editors stay within the predefined design guidelines.

Should this be re-enabled, [Limit Available Units in Spacing Tools](#limit-available-units-in-spacing-tools) provides additional guardrails.

| Default | Devoted Theme |
|---|---|
| <img width="263" height="161" alt="Screenshot 2026-01-31 at 10 10 32 PM" src="https://github.com/user-attachments/assets/a55b11f9-7e71-4523-a00c-880535329bcd" /> | <img width="262" height="156" alt="Screenshot 2026-01-31 at 10 11 23 PM" src="https://github.com/user-attachments/assets/70df82b0-4a61-47d3-8e05-242d25305ba9" /> |

---

### Disable Custom Content Widths in Layout Controls

`settings.layout.allowCustomContentAndWideSize: false` | [Reference](https://developer.wordpress.org/block-editor/reference-guides/theme-json-reference/theme-json-living/#spacing)

#### Why Disable Custom Content Widths?

Overall page width layout sizes should be defined by the design and enforced by the theme. Where possible, we want to remove opportunities for editors to break design patterns.

| Default | Devoted Theme |
|---|---|
| <img width="274" height="411" alt="Screenshot 2026-01-29 at 2 34 08 PM" src="https://github.com/user-attachments/assets/075e7983-3b17-4543-94f1-81837438f701" /> | <img width="379" height="281" alt="Screenshot 2026-01-29 at 2 37 10 PM" src="https://github.com/user-attachments/assets/d3947921-1dc6-4435-b072-0480e6a52cbe" /> |

---

### Disable Custom Gradients and Duotones

`settings.whatever: false` | [Reference]()

`settings.whatever: false` | [Reference]()

**Reasoning**: Help editors stay within predefined design guidelines.

| Default Gradient | Devoted Theme Gradient | Default Duotones | Devoted Theme Duotones
|---|---|---|---|
| TK | <img width="256" height="138" alt="Screenshot 2026-02-01 at 6 24 14 PM" src="https://github.com/user-attachments/assets/e913f0ff-7f6a-4879-83fb-c2d4db901bda" /> | <img width="410" height="575" alt="Screenshot 2026-02-01 at 7 02 22 PM" src="https://github.com/user-attachments/assets/7fe3afc9-4feb-47a9-8e10-1061e3a5e63c" /> | <img width="254" height="211" alt="Screenshot 2026-02-01 at 6 33 39 PM copy" src="https://github.com/user-attachments/assets/fe2b445f-961c-4a27-8dec-82fc331d71cc" /> |

---

### Remove WordPress Core Patterns

In `functions.php devoted_setup()` add `remove_theme_support( 'core-block-patterns' );` | [Reference](https://developer.wordpress.org/reference/functions/remove_theme_support/) | [Features that can be removed](https://developer.wordpress.org/reference/functions/add_theme_support/)

**Reasoning**: Prevent editors from departing from design.

| Default | Devoted Theme |
|---|---|
| <img width="644" height="711" alt="Screenshot 2026-01-29 at 2 35 24 PM" src="https://github.com/user-attachments/assets/db4625ad-f442-43e3-b7dd-500e2d25c95c" /> | <img width="379" height="281" alt="Screenshot 2026-01-29 at 2 37 10 PM" src="https://github.com/user-attachments/assets/36f7dd67-3c15-4284-bb2f-5c0a56087faf" /> |

---

### Remove the Spacer Block

Via `devoted_disallow_blocks` in `functions.php`

**Reasoning**: Prevent non-semantic html, encourage editors to use appropriate spacing tools (margin/padding) that respect the defined design settings. Less likely for users to break design across viewports.

| Default | Devoted Theme |
|---|---|
| <img width="724" height="862" alt="Screenshot 2026-01-31 at 9 37 51 PM" src="https://github.com/user-attachments/assets/b5cc7683-6f41-49c4-8120-639d02702368" /> | <img width="327" height="510" alt="Screenshot 2026-01-31 at 9 57 16 PM" src="https://github.com/user-attachments/assets/c49425f3-9434-4b5a-837c-e8703d87a00a" /> |