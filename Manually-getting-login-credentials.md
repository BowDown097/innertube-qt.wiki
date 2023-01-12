This is a guide for getting login credentials manually, which is needed (for now, may change later) for distributions of this library which have Qt WebEngine disabled. This guide will be for Firefox, but there will likely be a lot of overlap with Chromium-based browsers (Chrome, Brave, blablabla) anyway.

**This process is complex. Good thing is after doing it once, you don't need to do it again unless you want to switch accounts.**

## Getting the Credentials
1. Go to the YouTube home page.
2. Open up Developer Tools (Pressing Ctrl+Shift+I or F12 works, or you can use the browser menu) and go to the Network tab.
3. In the "Filter URLs" bar, type "youtubei/v1" and select any result **except for ones which contain "log_event"**.
4. In the "Headers" section, in the "Filter Headers" bar, type "cookie" and look for the entry that's just called "Cookie". Right click the entry and click "Copy Value".
5. Inside of what you just copied, look for the values for "APISID", "HSID", "SAPISID", "SID", "SSID", and "VISITOR_INFO1_LIVE". For example, in VISITOR_INFO1_LIVE=xxxx, the value would be xxxx. Put them down somewhere.

### Putting It Into QtTube
1. Go to QtTube's data directory.
    - On Windows, this'll be in C:\Users\\{USER}\AppData\Local\QtTube.
    - On macOS, this'll be in ~/Library/Preferences/QtTube.
    - On Linux, this'll be in ~/.config/QtTube.
2. Create a file called settings.ini.
3. Inside of this file, put all the data you gathered in the last step in this format:
```ini
[General]
apisid=<YOUR APISID HERE>
hsid=<YOUR HSID HERE>
sapisid=<YOUR SAPISID HERE>
sid=<YOUR SID HERE>
ssid=<YOUR SSID HERE>
visitorInfo=<YOUR VISITOR_INFO1_LIVE HERE>
```
4. Save the file, and if you're in the popup telling you about manually doing this stuff, just click "OK". If not, restart QtTube.
5. You should be logged in!