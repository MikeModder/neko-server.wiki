# How do I connect to the server?
**NOTE:** While the proxy is active, the device will _not_ be able to access any other `http` page. To resume normal browsing, simply disable/unset the proxy.
### Connecting to a public server:
If you want to connect to the public instance, you can! Set a proxy on your device with the host `henry2.ssmt.space` and the port `8092`. If you don't know how to set a proxy, Google `how to set a proxy on <device name/device os>`.

### Self host:
Set a proxy connection on your device witht the host as the host you used to configure `neko-server` and the port being `ports.proxy` which is set in the config (default `8092`).

# How do I use this?
Once you've set the proxy, open a browser on your device and navigate to `hpmobile.jp`. This will bring up a simple page with some fields for fish amount, date, and password. Fill in the amount of fish you want, the date sent by the server (usually setting it ahead one day works fine), and the password to use. When you've configured everything, click the submit button. If you get a success message, you can now open the game. Once in the game, enter the password like normal.

# Some important notes

**NOTE:** The settings you choose on the "control panel" _are_ saved on the server. However, they are automatically deleted after 5 minutes, or if the server restarts.

**NOTE:** Although I wrote this server, I am in no way responsible for anything that comes of your usage of it. Some examples: If your save gets corrupt, I am not responsible because _you_ made the choice to use this server.

**NOTE:** The server _can_ see what sites you attempt to connect to, however they **ARE NOT** logged. Your IP address is used to store configuration, but is automatically removed after 5 minutes.