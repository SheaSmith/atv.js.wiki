A tumbler with a subtitle is a header that allows the switching between several navigation items in a [`listByNavigation`](listByNavigation). While not creating a parse error, the header does not render elsewhere. Therefore, all examples are done with the `listByNavigation` element.

The navigation items can be scrolled through with the left and right remote buttons. For this reason is is recommended that you do not use interactive previews (e.g. scroller preview), as the left/right navigation will interfere with the tumbler, with the tumbler taking priority.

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
## Title & Subtitle, with Navigation Items
In this situation, the subtitle takes the content of the [`navigationItem`](navigationItem) title.

![image](https://user-images.githubusercontent.com/51303984/169266530-b2c922b7-0561-4f43-94f4-c23ca90b7fdd.png)

## Subtitle, with Navigation Items
In this situation, the subtitle displays, but what is usually the title slot is occupied by the titles of the navigation items.

![image](https://user-images.githubusercontent.com/51303984/169270058-c784a4e5-11d1-4559-8c7b-439406e65f11.png)

## Title & Subtitle Only
Here, only the title is displayed.

![image](https://user-images.githubusercontent.com/51303984/169270336-ad575390-7308-402a-85ff-8055e2461b5c.png)

## Subtitle Only
![image](https://user-images.githubusercontent.com/51303984/169271074-479b31b7-2252-4b17-ac13-95f8938d387f.png)

## Empty Subtitle, with Navigation Items
In this scenario, only the title, displaying the navigation item titles, appears.

![image](https://user-images.githubusercontent.com/51303984/169271241-f6b9624e-66cc-44c4-8b27-bff3e5862971.png)

## Empty Title, with Navigation Items
In this scenario, only the subtitle, displaying the navigation item titles, appears.

![image](https://user-images.githubusercontent.com/51303984/169271348-3a709168-0bc7-4c0a-b9e7-0ea068ae77fc.png)
