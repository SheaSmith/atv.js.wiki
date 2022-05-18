The body tag is the main element that contains the actual contents of the page.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |

# Child Elements
Only one of the following is allowed and must be included.
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`scroller`](scroller) | A scrollable page that can be made of several different display components. | No | N/A | 1 |
| [`listWithPreview`](listWithPreview) | A split page that shows a menu on the right, with some sort of preview on the left | No | N/A | 1 |
| [`listByNavigation`](listByNavigation) | TODO | No | N/A | 1 |
| [`viewWithNavigationBar`](viewWithNavigationBar) | A page that contains a navigation bar at the top, with a subpage for the current navigation item in the main body of the page | No | N/A | 1 |
| [`itemCollectionWithImageHeader`](itemCollectionWithImageHeader) | TODO | No | N/A | 1 |
| [`itemDetail`](itemDetail) | A page that displays information about a particular media item | No | N/A | 1 |
| [`itemDetailWithImageHeader`](itemDetailWithImageHeader) | A page similar to `itemDetail`, but with the addition of an image in the header | No | N/A | 1 
| [`dialog`](dialog) | A page that simply shows a title and subtitle on the screen. Useful for displaying errors. | No | N/A | 1 |
| [`optionDialog`](optionDialog) | Similar to a `dialog`, but it also allows options to be displayed on the dialog. | No | N/A | 1 |
| [`preview`](preview) | An element used for storing external previews for pages that require them. | No | N/A | 1 |
| [`videoPlayer`](videoPlayer) | The element used for playing videos. | No | N/A | 1 |
| [`audioPlayer`](videoPlayer) | The element used for playing audio. | No | N/A | 1 |
| [`relatedPlayback`](relatedPlayback) | A page that displays at the end of a video, telling the user what is playing next and providing some options | No | N/A | 1 |
| [`interstitialGroup`](interstitialGroup) | Used for defining where interstitials are needed in the video player | No | N/A | 1 |
| [`eventGroup`](eventGroup) | Used for defining event groups in the video player | No | N/A | 1 |
| [`trickPlayConfig`](trickPlayConfig) | Used for defining trick play parameters for the video player | No | N/A | 1 |
| [`optionList`](optionList) | TODO | No | N/A | 1 |
| [`search`](search) | A search page which allows the user to specify a search term and the app to search for it | No | N/A | 1 |
| [`searchResults`](searchResults) | The results of the search. | No | N/A | 1 |
| [`authentication`](authentication) | A login page that allows the user to enter an email and password combo. | No | N/A | 1 |
| [`topShelf`](topShelf) | TODO | No | N/A | 1 |
| [`standings`](standings) | TODO | No | N/A | 1 |
| [`scrollingText`](scrollingText) | TODO | No | N/A | 1 |
| [`scriptRunner`](scriptRunner) | TODO | No | [`arrayOfScriptsType`](arrayOfScriptsType) | 1 |
| [`scriptView`](scriptView) | A page that can be defined entirely via JavaScript, allowing more flexibility over the interface, but less UI elements to choose from. | No | [`arrayOfScriptsType`](arrayOfScriptsType) | 1 |
| [`mediaBrowser`](mediaBrowser) | TODO | No | N/A | 1 |
| [`popUpMenu`](popUpMenu) | TODO | No | [`menuType`](menuType) | 1 |
| [`shelfList`](shelfList) | A page that allows a single shelf to be displayed with a menu. | No | N/A | 1 |