## Fresh system instalation problems and short overview
- ### Virtual Displays for Gameplay 
There may be a way to inject a DLL hook directly into the game to avoid directing output to the screen and instead send frames directly to the stream. Alternatively, this could be done at the rendering stage (I'm not an expert in these matters). However, such an approach would require deep knowledge of low-level development or, in the case of DLLs, direct permission from companies to make changes to their code. Therefore, the approach of rendering and capturing images from virtual screens was chosen.

   Among the available solutions are Xvfb, xhyperyl, and possibly some solutions based on Wayland, although they may be rough. The first two do not support DRI3 (or I couldn't get them to work), which is required for modern technologies like Vulkan and DirectX. However, they can still be used for OpenGL-based games or older versions of DirectX.

   For modern games, a native X11 server is necessary. The best solution I found online is purchasing HDMI dummy plugs that emulate a connected display through the EDID file embedded in them. But I found another solution—using Zaphor Head Configuration for Xorg. This method was popular during the era of multi-seat systems. With this config and the xrandr utility, I was able to enable all available screens (within the number of video outputs on the graphics card). 

   In this setup, each screen receives a unique `crtcID` and `planeID`, which can be conveniently used to capture an area of the virtual screen using ffmpeg and the `kms` option.

   Problems that arose: the graphics card was identified in the system as `/dev/dri/card1` instead of `/dev/dri/card0`, which hindered the screen startup. None of the driver versions could resolve this issue, including specifying the amdgpu and radeon modules. Here’s a ticket and solution I managed to find: [Arch Linux Ticket](https://bbs.archlinux.org/viewtopic.php?id=288578)

**Solution: add kernel parameter** 
```bash
initcall_blacklist=simpledrm_platform_driver_init 
```
**The problem pertains to new AMD devices and their recent drivers**

- ### ffmpeg and Screen Recording
 As mentioned earlier, capturing from virtual screens is done using `kms`, which is enabled by default and does not cause issues. However, on the fresh OS, I encountered the error "can not allocate memory." I'm not exactly sure what caused it—whether it was due to the absence of a swap file or something else. The problem was resolved by installing a more recent Git version of ffmpeg. Here’s an example of the flags used for video capture

*However, there remains one warning that I couldn’t get rid of: ffmpeg constantly complains about: `[h264_vaapi @ 0x55ae9c852580] Driver does not support some wanted packed headers (wanted 0xd, found 0x1)`. I found a similar ticket: [Gitlab Mesa Errors](https://gitlab.freedesktop.org/mesa/mesa/-/issues/3524) , but I couldn’t resolve the issue, although it doesn't have visible consequences. Since media transmission is done using WebRTC, the H264 codec is not the best solution; VP8 is much better. During testing with VP8, there was significantly less packet loss compared to H264. Why this occurs remains a mystery to me. I couldn't enable VAAPI acceleration for VP8, so the tests were conducted by transcoding to VP8 from H264 on the CPU*

   **Important Note: WebRTC reads the RTP stream transmitted to the loopback (127.0.0.1). According to the documentation, the packet size should not exceed 1200 bytes, but I ran it with 1400 bytes per packet, which leads to a reduction in the total number of packets.**

- ### Containerization of Processes
After much deliberation, I chose Docker, but I recommend looking into Conty from *. Docker was chosen for its convenient API; with the *() library, containers can be created and run at runtime. Each process had its own container: **ffmpeg for video capture, ffmpeg for audio capture, a container for running the game, and a container running the audio server for sound processing. These containers should be started as a group.

   For simplicity, everything could have been run in one container, but this is considered bad practice, complicates testing, and leads to one problem: when streaming the captured stream after delivery to the client, the stream may freeze for an indefinite time, even though packets continue to be sent, and the WebRTC log does not signal any errors. I resolved this issue by separating processes into different containers.

   There was an attempt to run Docker Compose via a script, simply passing a file with variables (Docker API does not support **Docker Compose**), but this led to other errors related to access to shared directories and files used by the containers. ~~Therefore, synchronous startup is managed by a server program, although it currently does not have a concise way to terminate the group of containers in case of an error~~

**Update: The logic for managing docker containers was implemented in the `infrastructure/docker` package. and now a group of containers can terminate in case of an error in one of them, as in docker compose**
