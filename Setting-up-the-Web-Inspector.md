The Apple TV has the ability to log to a web inspector, if enabled. This can greatly simplify debugging atv.js apps, as it allows you to use normal console.logs, rather than resorting to more exotic solutions (such as logging to web servers, or using Exceptions to log to the syslog).

Enabling the web inspector requires a jailbroken Apple TV device.

# Enabling 'internal build' mode
This mode enables you to use several ATV features that are usually only enabled for internal development devices. This includes features like Add Site, and the web inspector.
1. SSH into your Apple TV.
2. Run `mkdir -p "/AppleInternal/Library/PreferenceBundles/Carrier Settings.bundle"`. This creates a folder which if present makes the Apple TV think it is running an internal build.

# Enabling the inspector
This allows the Apple TV to actually accept connections from remote inspectors.
1. Create two files in `/private/var/mobile/Library/Preferences` called `com.apple.webInspector.plist` and `com.apple.webinspectord.plist`.
2. Insert the following contents into each of these files:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>RemoteInspectorEnabled</key>
    <true/>
  </dict>
</plist>
```

# Connecting an inspector
I haven't been able to connect the inspector in macOS Monterey, running stock Safari. My suspicion is that the inspector protocol has changed, so macOS removed support for the Apple TV 3 at some stage. Luckily, Google makes a tool to use iOS remote inspection as a standalone web app, which supports the Apple TV 3.

Follow the instructions at https://github.com/google/ios-webkit-debug-proxy/ to install it, connect your Apple TV to your computer with a micro USB cable, and then run the proxy. If you go to http://localhost:9222, you should see a list of inspectable pages for your Apple TV, like the following:

![image](https://user-images.githubusercontent.com/51303984/155899835-9e5a58ba-2a38-4b05-8869-3761774399c0.png)


If you hover over these, it will give you the name of the JavaScript context (usually either the root JS for the app, or for a specific page). Either you can click on one to use the built-in devtools (this only allows read-only console access), or you can pair it with something like [artygus/webkit-webinspector](https://github.com/artygus/webkit-webinspector) to allow the ability to run JavaScript in the console as well.

# General Limitations
As far as I can tell, the web inspector on the ATV only allows you to read and write to the console, with other areas (e.g. network traffic, inspect element) not being supported.

This could be some general flakiness with my particular setup, but when restarting AppleTV.app (e.g. by using the Add Sites function), sometimes ios_webkit_debug_proxy needs restarted, along with disconnecting and reconnecting the Apple TV.