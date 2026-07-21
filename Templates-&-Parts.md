_Work in progress_

- [ ] For each template, create a section for documentation on this page and link to it in the index below:

------

### Templates

This starter kit contains the following templates:

#### For Displaying Posts & Pages

- [Single Post](#single-post)
- [Single Post - No Sidebar](#single-post---no-sidebar)
- [Single Page](#single-page)
- [Single Page - No Sidebar](#single-page---no-sidebar)
- [Landing Page](#landing-page)
- [Landing Page - No Title](#landing-page---no-title)
- [Landing Page - Blank](#landing-page---blank)

#### Search & Wayfinding

- [Archive](#archive)
- [Category](#category)
- [Tag](#tag)

#### Utility

- [404](#404)

### Template Parts

The theme contains the following template parts. We use template parts for sidebars so they can be more easily overwritten by child themes. Using parts allows the child theme to override only the part, not the entire template.

- [Header](#header)
- [Footer](#footer)
- [Post Meta](#post-meta)
- [Sidebars](#sidebars)

# Templates

> [!NOTE]
> **Sidebar Rationale:** For most sites, the majority of content pages are tertiary pages with sidebar nav. As a result, the "default" `single.html` and `page.html` templates include sidebars. the `-no-sidebar.html` templates exist as alternatives. Should your site's navigation structure not depend on sidebar nav, delete the defaults and rename the `-no-sidebar`s to replace them.

## Single Post
## Single Post - No Sidebar
## Single Page
## Single Page - No Sidebar
## Landing Page
## Landing Page - No Title

The No Title variant for the landing page is identical to the standard landing page, but without the Page Header template part. It excludes the page's title and meta information. This is useful for homepages and other situations where the page's title should be hidden from view.

> [!CAUTION]
> Since the No Title page hides the page header, **there is no `<h1>` on the No Title template**. The editor must manually create an `<h1>` in their content. Ensure your site's manual documents this clearly, and that it's covered in any relevant training sessions.

## Landing Page - Blank

# Template Parts

## Header
## Footer
## Post Meta
## Sidebars

A sidebar template part exists for each template that contains a sidebar, currently: `page`, `single`, `category`, `tag`, and `archive`. These template parts can be easily overridden by child themes, or changed in the theme editor GUI.