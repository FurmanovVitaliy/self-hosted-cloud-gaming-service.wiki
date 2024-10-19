### How the platform works

Frontend: Presents a list of games installed on a remote server. After selecting a game, the connected gamepad is captured and its status is sent to the server. The stream of the running game is displayed on the screen.

Backend: Runs the game in a container, creates a virtual input device and a virtual display, which are transferred to the container as resources. Video and audio are captured in the container, after which the data is transmitted to the client.