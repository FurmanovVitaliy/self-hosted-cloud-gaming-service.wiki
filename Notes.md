## Users file storage
**It is necessary to select the directory in which the user's folders with the name user-home will be automatically created. These directories will contain logs of Docker containers, as well as game and application saves.**

**You also need to create a folder where the infrastructure will be shared by all users. This infrastructure will be copied and added to all user folders. This folder will contain various binary files that run GUI applications, such as Steam.
If you plan to add your own applications, then you need to create a Docker container that will be responsible for running this application. You also need to add the name of this Docker container to the configuration.**

*I already have a container that uses [PortProtone](https://linux-gaming.ru/t/ustanovka-portproton-ispolzovanie-wine-proton-bez-steam/24). Many thanks to [Mikhail](https://github.com/Castro-Fidel) and the team for the development.*

Images of Docker containers can be found at the [link](https://github.com/FurmanovVitaliy/gaming-vm-in-dockers)

*The portprotone container allows you to run applications with a graphical interface not only using the application of the same name, but also using a binary obtained from the fruit of a citrus tree known as yuzu. This binary was placed in a folder with shared files.*

## Virtual display enabling script
I have created a small script that you can find at the [link](https://github.com/FurmanovVitaliy/virtual-monotors-script). This script allows you to determine the number of virtual screens depending on the number of available HDMI and DisplayPort ports on your device and run them.

Next dependencies needed: `xorg-xrandr jq drm_info`

**Read the script repository**

See also [troubleshooting note](Troubleshooting.md#virtual-displays-for-gameplay )
## IGDB Api
To find additional information about the game that is displayed in the user interface (UI), I use the IGDB API.

*If you do not want to display this information, you can skip this step. However, this will require changes to the codebase, because if the identifier or token from the service is not found, the program will give an error `panic()`
at startup.
I tried to arrange the code base as carefully as possible.
Here are the places that will require editing:`internal/adatpers/igdb` and `internal/usecase/scanner`*

If you, like me, want to keep this decorative feature, here is a [link to the IGDB API](https://api-docs.igdb.com/#getting-started) and you will also need a [Twitch](https://www.twitch.tv/) account.

#### Example request to refrash IGDB token:
```
https://id.twitch.tv/oauth2/token?
client_id=YOUR_ID&
client_secret=YOUR_SECRET&
grant_type=client_credentials
```
## Sertifitcates
Already at the development stage, the service required the use of the HTTPS protocol. This was necessary because some APIs built into browsers, such as the Gamepad API, work only through this protocol by default.

The `mkcert` utility makes it easy to create and install SSL certificates in your browsers. As a result, you will receive two files — a public and a private key.

In addition, you can create certificates for iOS devices and transfer them to devices in any convenient way, for example, via messenger. Then, in the device settings, the certificates will be set as trusted, which will allow your iOS device to support the HTTPS protocol with your server on the local network and conduct testing. It is very convenient and practical.