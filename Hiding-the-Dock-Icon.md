To hide the dock icon of an app, we need to edit the app's Info.plist file and set "Application is agent" to "YES":
![](https://github.com/knowlonix/swift-tidbits/blob/master/hide_dock_icon.png?raw=true)


The generated Info.plist should have the following added line:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>LSUIElement</key>
	<true/>
</dict>
</plist>
```
