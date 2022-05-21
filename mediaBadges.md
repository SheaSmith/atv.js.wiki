Media badges are a way to display data about specific media attributes, usually related to the type of video content that is supported. For example, you might want to demonstrate that you support closed captions, or HD video.

The order of badges is usually consistent, with the following ordering:

1. Video format
2. Closed captions
3. Audio format

You can insert custom media badges at any point, including `0` to display in front of the video format. However, `widescreen` and `SD` video formats will always display before any custom media badges.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `audioFormat` | The audio format of this content | No | [`audioFormatType`](#audioFormatType) | 1 |
| `videoFormat` | The video format of this content | No | [`videoFormatType`](#videoFormatType) | 1 |
| [`closedCaption`](#closedCaption) | Whether this content has closed captions. | No | Empty element | 1 |
| `image` | An image. It is unclear what this is used for. | No | [`imageType`](imageType) | 1 |
| `additionalMediaBadges` | Custom media badges. | No | [`additionalMediaBadges`](#additionalMediaBadges) | 1 |

# `audioFormatType`
The audio format type can have the following values:

| Value | Image |
| --- | --- |
| `dolbyDigital` | ![DDBadge@1080](https://user-images.githubusercontent.com/51303984/169635419-3319f7ae-5241-4f27-96c5-7230b3890351.png) |

# `videoFormatType`
The video format type can have the following values:

| Value | Image | Notes |
| --- | --- | --- |
| `HD` | ![HDBadge@1080](https://user-images.githubusercontent.com/51303984/169635463-ffeae687-7353-4244-846b-0a291ceb8afc.png) | |
| `widescreen` | ![image](https://user-images.githubusercontent.com/51303984/169635497-14a127c9-b511-458c-b338-75126587fece.png) | Displays first regardless of index. Seems to be text, rather than image based. |
| `SD` | ![image](https://user-images.githubusercontent.com/51303984/169635514-4942a752-93d0-48ef-9b6f-fea851ec3647.png) | Displays first regardless of index. Seems to be text, rather than image based. The text is an orange colour, so may not work on all backgrounds |
| `SuperHD`| ![SHD_Scale@1080](https://user-images.githubusercontent.com/51303984/169635468-39f13095-9f73-4dba-b974-3dfb20c36994.png) | |

# `closedCaption`
The closed caption tag indicates whether a media item has closed captions or not. It uses the following icon:

![CCBadge@1080](https://user-images.githubusercontent.com/51303984/169635587-22ad8375-965d-4474-9353-b9b21e001d7a.png)

# `additionalMediaBadges`
Additional media badges can be supplied with an image of the badge.

## Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `urlBadge` | A custom badge loaded from a URL. | No | [`urlBadgeType`](#urlBadgeType) | 1 |

## `urlBadgeType`
A badge loaded from an image.

**Base Type:** [`imageType`](imageType)

### Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| `insertIndex` | The index which the badge should be inserted at. Use 0 to insert first. | **Yes** | N/A | Non-negative integer |