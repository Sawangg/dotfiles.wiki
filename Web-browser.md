We're going to install our web browser with privacy in mind. We are going to setup 2 browsers depending on what we want to do.

# Tor

At this point Tor doesn't need any introduction and conveniently doesn't require any particular configuration to work out of the box. It should be your default web-browser for maximum privacy.
```sh
sudo pacman -S tor-browser
```

# Ungoogled Chromium

For web development, having a chromium based browser to test your website is necessary since it holds more that 60% of the web traffic.  
You can install it after you've followed [this](https://github.com/Sawangg/dotfiles/wiki/Manage-your-packages#aur) and enabled the AUR.
```sh
yay -S ungoogled-chromium
```

Start it using this command
```sh
chromium --ozone-platform=wayland
```

Don't forget to change the flag ozone platform to `wayland` once you have access to the browser.

## Enable extensions support

To enable the use of extensions you first need to start the browser and change the flag `chrome://flags/#extension-mime-request-handling` to `Always prompt for install`

Then install this package
```sh
yay -S chromium-extension-web-store 
```

You can now freely add extensions using the web store.

# Must have extensions

Here is a list of must have extensions on all the different browsers.
- uBlock ([Firefox/Tor](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/), [Chromium](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm))
   - Enable advanced user mode and paste those rules to enable a more advanced blocking
```sh
no-csp-reports: * true
no-large-media: behind-the-scene false
* * 3p-frame block
* * 3p-script block
* 4cdn.org * noop
* ajax.googleapis.com * noop
* amazon.fr * noop
* amazon.map.fastly.net * noop
* awswaf.com * noop
* b-cdn.net * noop
* bootstrapcdn.com * noop
* cdninstagram.com * noop
* cloudflare.com * noop
* cloudfront.net * noop
* criteo.com * noop
* discourse-cdn.com * noop
* edgecastcdn.net * noop
* epsiloncdn.net * noop
* githubassets.com * noop
* accounts.google.com * noop
* gstatic.com * noop
* hcaptcha.com * noop
* jsdelivr.net * noop
* licdn.com * noop
* linkedin.com * noop
* mapbox.com * noop
* media-amazon.com * noop
* recaptcha.net * noop
* reddit.com * noop
* reddit.map.fastly.net * noop
* redditmedia.com * noop
* redditstatic.com * noop
* ssl-images-amazon.com * noop
* traderepublic.com * noop
* twimg.com * noop
* twitter.map.fastly.net * noop
* viewscreen.githubusercontent.com * noop
behind-the-scene * * noop
behind-the-scene * 1p-script noop
behind-the-scene * 3p noop
behind-the-scene * 3p-frame noop
behind-the-scene * 3p-script noop
behind-the-scene * image noop
behind-the-scene * inline-script noop
www.reddit.com redditstatic.com * noop
```
- User Agent Manager ([Firefox/Tor](https://addons.mozilla.org/en-US/firefox/addon/user-agent-string-switcher/), [Chromium](https://chromewebstore.google.com/detail/user-agent-switcher-and-m/bhchdcejhohfmigjafbampogmaanbfkg))  
- ClearURLs ([Firefox/Tor](https://addons.mozilla.org/en-US/firefox/addon/clearurls/), [Chromium](https://chrome.google.com/webstore/detail/clearurls/lckanjgmijmafbedllaakclkaicjfmnk/))
- LocalCDN ([Firefox/Tor](https://addons.mozilla.org/en-US/firefox/addon/localcdn-fork-of-decentraleyes/), [Chromium](https://chrome.google.com/webstore/detail/localcdn/njdfdhgcmkocbgbhcioffdbicglldapd))
- SponsorBlock ([Firefox/Tor](https://addons.mozilla.org/en-US/firefox/addon/sponsorblock/), [Chromium](https://chrome.google.com/webstore/detail/sponsorblock-for-youtube/mnjggcdmjocbbbhaepdhchncahnbgone))

# Check your browser's privacy

You can use this website to check for your browser spoofing [https://www.deviceinfo.me/](https://www.deviceinfo.me/)