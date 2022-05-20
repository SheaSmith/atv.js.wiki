A header is a commonly used element across many different page types. As the look and functionality of headers can differ based on their location, pages with headers will often have examples of what different header types look like. Where possible, all elements and attributes are included in those previews. 

The documentation for each header will use examples from a specific type of page, so it may look visually different when applied elsewhere.

The header element is a wrapper element that contains the actual header of the page.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |

# Child Elements
Only one of the following is allowed and must be included.
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`simpleHeader`](simpleHeader) | A simple header, consisting of a title, subtitle and an image | No | N/A | 1 |
| [`tumblerWithSubtitle`](tumblerWithSubtitle) | A title and tumbler combo for use in list by navigation. | No | N/A | 1 |
| [`tabWithTitle`](tumblerWithSubtitle) | TODO | No | N/A | 1 |
| [`metadataHeader`](metadataHeader) | A header which displays some basic information about a particular media item. | No | N/A | 1 |
| [`bannerHeader`](bannerHeader) | A header, also for a media item, that has a background, selectable buttons and options for metadata display. | No | N/A | 1 |
| [`imageHeader`](imageHeader) | A header consisting of a background image and titles. | No | N/A | 1 |
| [`imageHeaderWithButtons`](imageHeaderWithButtons) | A header consisting of a background image and titles, with the addition of some buttons. | No | N/A | 1 |
| [`dynamicImageHeader`](dynamicImageHeader) | Similar to an image header, but the background and text are dynamically set by other elements in the page. | No | N/A | 1 |
