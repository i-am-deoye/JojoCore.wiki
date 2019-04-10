```xml


<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Headers</key>
	<dict>
		<key>.....HeaderName.....</key>
		<dict/>
	</dict>
	<key>Modules</key>
	<dict>
		<key>.....Module Name.....</key>
		<dict>
			<key>environmentServer</key>
			<string>....Reference Server Name here.....</string>
			<key>endpoints</key>
			<dict>
				<key>...Endpoint Name Here....</key>
				<dict>
					<key>mock</key>
					<string>...mocker endpoint URI...</string>
					<key>http</key>
					<string>....HTTP METHOD Here.....</string>
					<key>live</key>
					<string>.....live endpoint URI.....</string>
				</dict>
			</dict>
		</dict>
	</dict>
	<key>Servers</key>
	<dict>
		<key>.....Server Name here.....</key>
		<dict>
			<key>header</key>
			<string>....Reference Header Name here....</string>
			<key>environment</key>
			<string>...Reference Environment name here...</string>
		</dict>
	</dict>
	<key>Environments</key>
	<dict>
		<key>....Environment Name here...</key>
		<string>......Base URL For this environment........</string>
	</dict>
</dict>
</plist>


```