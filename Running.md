# Requirements
Before we begin, there are a few things you'll need.
* NodeJS installed and working (`node -v`)
* A Node package manager (`npm` or `yarn`)
* An internet connections
* (Optional) A device with the `Neko Atsume` game to test.

# Initial steps
Clone the repository, and install the dependencies.

# Configuring
Using `config.example.json` as an example, fill in the various fields and save the file as `config.json`

For completions sake, here is a breif overview of what the fields do.
`port.web`: Port for express to listen on. `port.proxy`: Port for the proxy to listen on.
`host`: The server's IP and port. If you're hosting it on port `8080` on host `cool.domain`, you'd use `cool.domain:8080`.
 
`links` is an array of 3 icons to be displayed on the "News" screen. `name` is the name of the link (not shown in the app), `icon_name` is the name of the icon, without the `.png` extension. Place your images in `/static/app/appadv/icon/<icon name>.png`. `url` is the URL to go to when the image is clicked.

# Common errors
`EADDRINUSE` - Another program is listening on that port (or your user lacks permission to listen on said port). Try changing the port to something over `1024` and making sure no other program is using that port.