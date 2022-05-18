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

# Headers
Headers tend to be one of the more dynamic shared elements, in that they seem to have different quirks and layouts depending on the display environment. For reference, here is the layout of the different possible headers. Where possible, each header has all content enabled.

## Simple Header
![simple-header-scroller](https://user-images.githubusercontent.com/51303984/169170004-26cce65e-51eb-44fb-b6bc-89945e37246e.png)
```xml
<simpleHeader horizontalAlignment="left">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</simpleHeader>
```

## Tumbler With Subtitle
_Does not render when used in a scroller._
```xml
<tumblerWithSubtitle>
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
</tumblerWithSubtitle>
```

## Tab With Title
_Does not render when used in a scroller._
```xml
<tabWithTitle>
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
</tabWithTitle>
```

## Metadata Header
![metadata-header-scroller](https://user-images.githubusercontent.com/51303984/169170309-af559bea-3e6e-46e1-81a3-a4e5e984dbd6.png)
```xml
<metadataHeader>
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/red.png" />
    <rating>G</rating>
</metadataHeader>
```

## Banner Header
![banner-header-scroller](https://user-images.githubusercontent.com/51303984/169171856-7c656b36-b024-42e8-aae7-33001cc24342.jpg)
```xml
<bannerHeader horizontalAlignment="left">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <rating>G</rating>
    <mediaBadges>
        <closedCaption/>
        <audioFormat>dolbyDigital</audioFormat>
        <videoFormat>HD</videoFormat>
        <additionalMediaBadges>
            <urlBadge insertIndex="0" src="https://samples-appletv.shea.nz/img/purple.png" required="true" />
        </additionalMediaBadges>
        <image src="https://samples-appletv.shea.nz/img/green.png" required="true" />
    </mediaBadges>
    <summary>Summary</summary>
    <backgroundImage src="https://samples-appletv.shea.nz/img/superShowcase.png" required="true" />
    <buttons>
        <actionButton id="one">
            <title>One</title>
        </actionButton>
        <actionButton id="two">
            <title>Two</title>
        </actionButton>
        <actionButton id="three">
            <title>Three</title>
        </actionButton>
    </buttons>
    <footer>Footer</footer>
    <decoratorImage src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</bannerHeader>
```

## Image Header
![image-header-scroller](https://user-images.githubusercontent.com/51303984/169171959-bfda9217-b585-43a5-811a-4a00e03f7fee.jpg)
```xml
<imageHeader titleAlignment="left">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/superShowcase.png" required="true" />
</imageHeader>
```

## Image Header With Buttons
![image-button-header-scroller](https://user-images.githubusercontent.com/51303984/169172011-85727d2b-1234-4969-bd12-7c19d9bef226.jpg)
```xml
<imageHeaderWithButtons titleAlignment="left">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/superShowcase.png" required="true" />
    <buttons>
        <actionButton id="one">
            <title>One</title>
        </actionButton>
        <actionButton id="two">
            <title>Two</title>
        </actionButton>
        <actionButton id="three">
            <title>Three</title>
        </actionButton>
    </buttons>
</imageHeaderWithButtons>
```

## Dynamic Image Header
_Please note, the image only extending part way across the screen is due to the image used, and not because of any particular quirks of the dynamic image header when used in a scroller._
![dynamic-image-header-scroller](https://user-images.githubusercontent.com/51303984/169172219-72877697-2688-43a4-abe9-be408979e24c.jpg)
```xml
<dynamicImageHeader titleAlignment="left" uberImageSourceId="shelf" uberImageCrossfadeDuration="10">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/superShowcase.png" required="true" />
</dynamicImageHeader>
```

# Spacers
The spacers are a unique property for the scroller. Essentially, they define the amount of padding (in pixels) that there should be at the top and bottom of the page.

By default these are 44px for each of them. Please note that the pixel values on 1080p screens will be 50% larger (so 100px becomes 150px).

Additionally, the spacing at the bottom of the page shows after all of the elements, and does not seem to cut the elements off. These attributes are also ignored if an image header is used, or if a fixed header has been enabled.

For reference, here is positioning of the spacers, with both of them set to a height of 100px (which is 150px in this image due to it being a 1080p screen):

![The scroller page, with the top spacer highlighted in red at the top, and the bottom spacer highlighted in blue at the bottom](https://user-images.githubusercontent.com/51303984/169020664-de319d9b-9d9b-47d1-a94f-207ac4edeefb.png)

And with more elements, and scrolled down to the bottom of the page, here is a clearer illustration of the bottom spacing:

![The scroller page, with several elements, scrolled to the bottom, with the bottom spacer highlighted in blue at the bottom of the page](https://user-images.githubusercontent.com/51303984/169021126-d829af0a-06d2-4e5d-9d35-e522aa7711e8.png)
