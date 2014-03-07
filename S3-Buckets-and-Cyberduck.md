## S3 Cyberduck Config
* Install Cyberduck OSX FTP client
* Create a cyberduck profile file entitled, S3 (HTTPS).cyberduckprofile and save it anywhere you like with these contents:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Protocol</key>
        <string>s3</string>
        <key>Vendor</key>
        <string>Custom S3</string>
        <key>Scheme</key>
        <string>https</string>
        <key>Description</key>
        <string>S3 (HTTPS)</string>
        <key>Default Port</key>
        <string>443</string>
        <key>Hostname Configurable</key>
        <true/>
        <key>Port Configurable</key>
        <true/>
    </dict>
</plist>
```
* Open the file with cyberduck, and then click on the bookmark created and log in with your AWS AccessID and AccessKey