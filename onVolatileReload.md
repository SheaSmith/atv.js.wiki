This is the callback called whenever a volatile refresh is required on a page when [`volatile`](volatile) is set to `true`. This will call a JavaScript function the current context, which will be whatever JavaScript files are requested in the script tags of the document. This callback is required when `volatile` is `true`.

There is an event parameter that allows the callback to cancel the volatile reload. See `ATVVolatileReloadEvent` in the types for more information.

Additionally, it is recommended that your callback swaps the current page (e.g. through `atv.loadAndSwapXML`), otherwise the previous version of the page will remain in the backstack.

| Type | Default Value |
| --- | --- |
| JavaScript | `null` |

# Examples

```xml
<example volatile="true" onVolatileReload="atv.loadAndSwapXML(document)">
...
</example>
```
In this example, the current page is reloaded, likely with no changes (unless there is DOM manipulation on first load that updates the page).

```xml
<example volatile="true" onVolatileReload="event.cancel()">
...
</example>
```
In this example, the volatile reload is cancelled.