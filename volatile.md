Volatile is an option on several views that allows the view to be refreshed when it is exhumed (re-opened after navigating to another page). This is useful for refreshing content that is likely to change as a result of another action.

For example, a pre-play screen might suggest what episode to watch next. Therefore, making the page volatile could be useful to refresh this suggestion after the user has watched an episode.

This must be combined with [`onVolatileReload`](onVolatileReload), or else the page will appear blank.

| Type | Default Value |
| --- | --- |
| Boolean | `false` |