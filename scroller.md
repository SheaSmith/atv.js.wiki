A scroller is a page that allows significant flexibility by being able to have several different elements within a scrollable layout. This is the most common type of page in more "modern" apps (e.g. TV+ and Amazon Prime Video), whereas older apps (e.g. Netflix) tended to use the list based views more.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | **Yes** | `null` | N/A |
| `fixedHeader` | Whether the header stays fixed when scrolling. This pins the header to the top of the screen when scrolling. | No | `false` | Boolean |
| [`volatile`](volatile) | Whether the page will try to reload when it is exhumed (e.g. when it is reopened) | No | `false` | N/A |
| [`onVolatileReload`](onVolatileReload) | The JavaScript callback used when `volatile` is set to true. | Yes, when `volatile` is `true` | N/A | N/A |
| [`refreshInterval`](refreshInterval) | How often the page should refresh | No | `null` | N/A |
| [`onRefresh`](onRefresh) | The JavaScript callback used when a refresh interval is specified. | Yes, when a refresh interval is specified | N/A | N/A |
| [`topSpacerHeight`](#Spacers) | The amount of padding to have at the top of the page | No | 44 | Non-Negative Integer |
| [`bottomSpacerHeight`](#Spacers) | The amount of padding to have at the bottom of the page | No | 44 | Non-Negative Integer |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`header`](header) | The header for this page. | No | N/A | 1 |
| `items` | The items to display in this scroller. | **Yes** | [`scrollerItemsType`](scrollerItemsType) | 1 |

# Spacers
The spacers are a unique property for the scroller. Essentially, they define the amount of padding (in pixels) that there should be at the top and bottom of the page.

By default these are 44px for each of them. Please note that the pixel values on 1080p screens will be 50% larger (so 100px becomes 150px).

Additionally, the spacing at the bottom of the page shows after all of the elements, and does not seem to cut the elements off. These attributes are also ignored if an image header is used, or if a fixed header has been enabled.

For reference, here is positioning of the spacers, with both of them set to a height of 100px (which is 150px in this image due to it being a 1080p screen):

![The scroller page, with the top spacer highlighted in red at the top, and the bottom spacer highlighted in blue at the bottom](https://user-images.githubusercontent.com/51303984/169020664-de319d9b-9d9b-47d1-a94f-207ac4edeefb.png)

And with more elements, and scrolled down to the bottom of the page, here is a clearer illustration of the bottom spacing:

![The scroller page, with several elements, scrolled to the bottom, with the bottom spacer highlighted in blue at the bottom of the page](https://user-images.githubusercontent.com/51303984/169021126-d829af0a-06d2-4e5d-9d35-e522aa7711e8.png)
