The Apple TV uses an XML based format for describing pages. This is defined via an XSD, which specifies what parameters can be used in particular situations. However, many attributes and tags are not described in the XSD, or are not technically compatible with particular pages, so this documentation serves to bridge that gap.

# The `atv` element
The root tag for any page is the `atv` tag.

## Attributes
_None_

## Child Elements
* `head`: An element that is not rendered. This typically contains references to the JavaScript for the page.
* `body`: The element containing the actual page information.