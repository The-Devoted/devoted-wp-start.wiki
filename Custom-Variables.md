The Devoted theme creates the following custom variables in `theme.json` using `settings.custom`:

| Section | Variable | Default Value | Notes |
| --- | --- | --- | --- |
| `border-width` | `thin` | 1px | Thin / hairline border |
| `border-width` | `medium` | 0.3rem | Medium /default border |
| `border-width` | `thick` | 0.7rem | Thick border |
| `layout ` | `sidebar-main-width` | 66% | Width of main column for templates using the main+sidebar layout |
| `layout ` | `sidebar-aside-width` | 34% | Width of sidebar column for templates using the main+sidebar layout |
| `line-height` | `body` | 1.6 | Line height for body text |
| `line-height` | `heading` | 1.2 | Line height for headings |
| `line-height` | `heading-large` | 1.3 | Line height for very large headings |
| `status-palette` | `error-light` | ![#EAA6A6](https://placehold.co/15x15/EAA6A6/EAA6A6.png) `#EAA6A6` | Color palette for UI feedback* |
| `status-palette` | `error-base` | ![#B30F0F](https://placehold.co/15x15/B30F0F/B30F0F.png) `#B30F0F` |  |
| `status-palette` | `error-dark` | ![#630202](https://placehold.co/15x15/630202/630202.png) `#630202` |  |
| `status-palette` | `warning-light` | ![#F1E1B4](https://placehold.co/15x15/F1E1B4/F1E1B4.png) `#F1E1B4` | |
| `status-palette` | `warning-base` | ![#DEAB14](https://placehold.co/15x15/DEAB14/DEAB14.png) `#DEAB14` |  |
| `status-palette` | `warning-dark` | ![#8A6904](https://placehold.co/15x15/8A6904/8A6904.png) `#8A6904` |  |
| `status-palette` | `success-light` | ![#A9D1A6](https://placehold.co/15x15/A9D1A6/A9D1A6.png) `#A9D1A6` | |
| `status-palette` | `success-base` | ![#379E2D](https://placehold.co/15x15/379E2D/379E2D.png) `#379E2D` |  |
| `status-palette` | `success-dark` | ![#095402](https://placehold.co/15x15/095402/095402.png) `#095402` |  |
| `transition` | `time` | 0.2s | Time for CSS animation transitions |
| `transition` | `easing` | ease-in-out | Easing to use for CSS animation transitions: [Options](https://developer.mozilla.org/en-US/play?uuid=3fdaab56cd86e7de9f555dd9ac8c8102ab3cbdc3&state=pVTRjps6EP2VkaWVEgkISZurliVR1ar36aov7SMvBgYyXWOn9pC7udX%2Be2VMyG7ubrZSH8Dgc86cYWbwT7HjTolM5DUdtoUGGB7yRXid1l4FUNGwAuRlz2w0VEo6tymE1NRJJqPjABRi%2B5WlZZiAfBGQEGgxRnoUUckSFTTGbgqB0pFuY4cKKy7E9tPOGIcgNQQEml5XPmqWLwbdKUhQANXPBAkUgNzsvRQCgPVWkUZp80XYv%2BSN8CyNIE3WsE5vIljOX2SjdHgVjEm%2Fhsem5%2Buca4SqL6mKS%2FyP0M7SZBlBnCZ%2F%2BexXEaQvZ%2F5UF8HSS9PkXQRvXxY5xr2brSNAXb%2FGehOB80PxGu9%2Fdvki9Orx7OSLYShFJCrnRCZKUx9hCzUd4Ken7Y2jYULAopJMB7z12zukdscZLNN0f39b6IdCF9qLnpXK0hnVc5D%2BSzXvMlgH4TnUtFHK6q61ptd1XBllbAal6vESok62mIGVNUkVt35FzbPwpRXZSiFIhmW6vx9uUUBsW85Wa1itw7WAd%2BnN%2FCXsbXoz99A8mBtbo429U%2B98vjfDNpt9Bqv1mPz0o2awTNYOSDekiRGkYrRaDkUYqvXhDo%2BNlR066MwBY%2BvLECrXWNOFJwCFzVDnYDYovedT%2BP0ZHhiKAl6T2yt5zKBROOanqNUxMXYugwo1ox32v%2FeOqTnGldGMmp9gnbQt6bg0zKbLYDW1XETiux%2BaymjH40HwWWEHG6hN1XeoOfnRoz1%2BHSBjZ4U4nSO%2BpqPOD%2FNH1tdUp%2BPwrKrp8JrVNI9BV%2BiTUyLr%2BvMBNf9DjlGjJ1eKqrtCRDCbw2YbykcNzCYN4z1%2FCtWBzWYDhbg4mgsxP3VlTC5xfFSYTIwvskPwynPDC3EbJM%2F7DC5m%2F9jk9qrFN%2BpIt3%2BP5zpsHnUlOcjTf%2FQAqBz%2Bbra9dvhbiV6UYxrJsfrnTJ6r%2F07qFi8a8AcfOZiKSPAOOxSZqKW9Ew%2B%2FAA%3D%3D&srcPrefix=%2Fen-US%2Fdocs%2FWeb%2FCSS%2FReference%2FValues%2Feasing-function%2F) |

> [!NOTE]
> Why not define the `status-palette` colors with the rest of the palette in `settings.color.palette`?

The Status Palette is used for UI feedback: communicating errors, warnings, or success to the user when they interact with form fields or other interactive elements. Typically we don't want editors to assign these colors to other patterns within the site, since they communicate specific meanings. Defining them as custom vars allows us to use them to style UI feedback, but keeps them out of the editor's palette.