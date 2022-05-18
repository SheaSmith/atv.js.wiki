The Apple TV uses an XML based format for describing pages. This is defined via an XSD, which specifies what parameters can be used in particular situations. However, many attributes and tags are not described in the XSD, or are not technically compatible with particular pages, so this documentation serves to bridge that gap. The documentation tries to faithfully follow the XSD where appropriate.

Elements and attributes that are defined as subelements of another element will be documented on the page for the parent element. Otherwise they will be documented on separate pages.

In some situations an element will not be documented, rather it's type will be. This is based on the structure in the XSD.

# The `atv` element
The root tag for any page is the `atv` tag.

## Attributes
_None_

## Child Elements
| Element | Description | Required | Default Value | Type | Max Occurrences |
| --- | --- | --- | --- | --- | --- |
| [`head`](wiki/head) | An element that is not rendered. This typically contains references to the JavaScript for the page. | No | N/A | N/A | 1 |
| [`body`](wiki/body) | The element containing the actual page information. | Yes | N/A | N/A | 1 |