A tab with title view, allows titles to be combined with tabs in a [`listByNavigation`](listByNavigation). While not creating a parse error, the header does not render elsewhere. Therefore, all examples are done with the `listByNavigation` element.

The navigation items can be scrolled through with the left and right remote buttons. For this reason is is recommended that you do not use interactive previews (e.g. scroller preview), as the left/right navigation will interfere with the tabs, with the tabs taking priority.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`title`](title) | The title for this header. | No | N/A | 1|
| [`subtitle`](subtitle) | The subtitle for this header. | **Yes** | N/A | 1|

# Permutations
## Title & Subtitle with Navigation Items
![image](https://user-images.githubusercontent.com/51303984/169502696-8f56bd1b-407d-4750-b01b-8ec29bb04311.png)

## Title with Navigation Items
![image](https://user-images.githubusercontent.com/51303984/169502777-02e8c0b9-a2bd-4299-838e-b64d1c877581.png)

## Subtitle with Navigation Items
![image](https://user-images.githubusercontent.com/51303984/169503064-3cc6f253-acc2-41ce-95cb-a5e73602a7a1.png)

## Title & Subtitle Only
![image](https://user-images.githubusercontent.com/51303984/169503316-1e9d0c2a-ef6f-428b-b814-457a9c983ead.png)

## Title Only
![image](https://user-images.githubusercontent.com/51303984/169503350-fb5d5cee-bfae-4948-ab16-130d12fe3491.png)

## Subtitle Only
![image](https://user-images.githubusercontent.com/51303984/169503390-f0ce574f-5364-4eed-bb9f-2f307d97ee05.png)

## Empty Title with Navigation Items
![image](https://user-images.githubusercontent.com/51303984/169503423-8e0c3d5d-8292-47bc-b663-357013c5889c.png)