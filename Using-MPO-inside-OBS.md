It is possible to use MPO inside OBS, there are two options to do so, both have greenscreen:
- **Window Capture**: You're capturing the browser that runs MPO. With this method you can manually change everything without a problem but the greenscreen effect isn't as good as the browser source one.
- **Browser Source**: MPO is running inside OBS (no browser required). MPO can only be updated via Twitch chat but the greenscreen effect is better.  

## Window Capture
Run the website in any browser and enable greenscreen in the settings. Then add a window capture in OBS and select your browser that runs MPO (in some browsers incl. Chrome you need to disable hardware acceleration, else it gives a blackscreen).  
Note that there's a "Greenscreen Test" button in the settings, use that if you want to change the filter inside OBS as all images + text is in one place there.  

To use the twitch commands with this method you need to login in the settings found at the top.

## Browser Source
Add a Browser Source to OBS (in newer versions it's just "Browser") and enter the MPO website.  
At the end of the URl add "?botName=*bot name*&botPass=*bot oauth token*&channel=*channel*", the bots oauth token can be found here: [https://twitchapps.com/tmi/](https://twitchapps.com/tmi/).  
The bot should be connected to Twitch now (if it is theres a message in the twitch channel its connected to).

MPO automatically uses cookies to save the information in the URL so you only need to use that URL once, if you don't want to use cookies add "&noCookies=true" to the end. 

## Greenscreen (for both methods)
Rightclick on the window capture/browser source and select filters, then add "Color Key" (NOT "Chroma Key"!). You can try out your own settings or use these which should work:  
- Key Color Type: "Blue"
- Similarity on 226
- Smoothness on 575
You can change the background color either in the MPO settings (only avaible for window capture) or with a twitch command: "!mpoa bgcolor *color*" (color needs to be in the HTML format, #FFFFFF would be white).