This is the callback called whenever a periodic refresh of the page contents is requested, when a [`refreshInterval`](refreshInterval) is specified. Much like similar callbacks, it will execute whatever JavaScript it is contained (including accessing variables and functions) in the current page context (generally scripts included in the script tags in the head). This callback is required when a refresh interval is set.

There is no event associated with this callback. Doing nothing will not adversely affect the page. If you choose to replace the page entirely, then it is recommended to swap the page (e.g. through `atv.loadAndSwapXML`), or else the previous version of the page will remain in the backstack.

| Type | Default Value |
| --- | --- |
| JavaScript | `null` |