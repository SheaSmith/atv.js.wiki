The top row is generally off limits for non-Apple made apps, however we can change some parameters in the bag.plist in order to show our apps in the top row.

Add the following to your bag.plist to do this:
```xml
<key>itunes-client-enabled</key>
<string>YES</string>
<key>FRPrimaryAppliance</key>
<true/>
```

This will display the app after settings, and with no top shelf. To make it first, add the following:
```xml
<key>preferred-order</key>
<integer>1</integer>
```

If you want to show a top shelf, you need to supply a top shelf classname. However, this is set to built-in ones only (e.g. those for the TV+ app, TV app, Movies app, Computers app, Settings app and the Radio app). It may be possible to add custom ones, but that remains to be seen.

```xml
<key>FRTopShelfControllerClassName</key>
<string>KodiTopShelfController</string>
```