We're going to install our web browser with privacy in mind. We are going to setup 3 browsers depending on what we want to do.

# Firefox

Firefox is going to be our default browser. We're going to use a custom user.js to have better privacy.
First install it
```sh
sudo pacman -S firefox
```

# Ungoogled Chromium

For web development, having a chromium based browser to test your website is necessary since it holds more that 60% of the web trafic.

# Tor

At this point Tor doesn't need any introduction and conveniently doesn't require any particular configuration to work out of the box. 
```sh
sudo pacman -S tor-browser
```

# Extensions

Here is a list of must have extensions
- uBlock ([Firefox](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/), [Chromium](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm))
- User Agent Manager ([Firefox](https://addons.mozilla.org/en-US/firefox/addon/user-agent-string-switcher/), [Chromium](https://chromewebstore.google.com/detail/user-agent-switcher-and-m/bhchdcejhohfmigjafbampogmaanbfkg))  
    _Needs to be disabled to install extensions_
- ClearURLs ([Firefox](https://addons.mozilla.org/en-US/firefox/addon/clearurls/), [Chromium](https://chrome.google.com/webstore/detail/clearurls/lckanjgmijmafbedllaakclkaicjfmnk/))



# Check your browser privacy

You can use this website to check for your browser spoofing [https://www.deviceinfo.me/](https://www.deviceinfo.me/)