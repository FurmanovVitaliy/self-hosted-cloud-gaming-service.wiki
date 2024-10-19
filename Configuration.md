## Configurations
### Server side configuration
Find server configuration config in `config/exampla_config.yaml` and raname it to `local.yaml`

**These are some fields that you NEED to adapt to your environment:**
- cors config 
```yaml 
cors:
  allowed_origins:
    - "https://localhost:3000" # need to put your frontend url here
    - "https://192.168.1.13:3000" # need to put your frontend url 
```
- http server config
```yaml 
server:
  type: port 
  bind_ip: localhost # need to put your ip
  port: 8000  # need to put your port for http server
```
- db config
```yaml 
mongodb:
  host: localhost # need to put your mongodb i[p
  port: 27017 # need to put your mongodb port
  database: gameservice
  username:
  auth_db:
  password:
  collections: users 
```
- game search engine config 
```yaml
game_search:
  directories: # need to place your own catalogs that contain games
    - "/home/USER/Games/Win"
    - "/home/USER/Games/Nintendo"
```
- docker maager config
```yaml
docker: # need to put your docker images names here
  pulse_image: arch:pulseaudio 
  video_image: arch:ffmpeg-video
  audio_image: arch:ffmpeg-audio
  protone_image: arch:portprotone
  network_mode: host
  renderer_path: /dev/dri/renderD128
```
- users storage config | [notes](Notes.md#users-file-storage) for details 
```yaml
users_file_storage:

  path : /home/path # need to put path to directory where user directories are located.

  fs_init_files_dir: /home/init_fs/path #need to put path to general init files of eath user.
```
- virtual display enabling script | [notes](Notes.md#virtual-display-enabling-script) for details 
```yaml 
virtual_display_initializer:
  enable_virtual_displays_script_path: /script_path #need to put path to script
  display_info_json_path: /script_result_path #need to put path to result json
```
- igdb api config | [notes](Notes.md#igdb-api) for details
```yaml 
igbd: 
  id: some_id  #need to put your  IGDB id here
  token: secret #need to put your  IGDB acces token here
```
- sertifitcates config | [notes](Notes.md#sertifitcates) for details
```yaml 
certificates: 

  cert: /cert/cert.pem
  key: /cert/key.pem
```
**These are some fields that you COULD to adapt to your environment:**
- log lavel config
```yaml
log_level: debug # debug, info, warn, error, fatal, panic
```
- game search engine config
```yaml
game_search:
  names_to_compare: #dificult names to parse (if your game not appear in search, try to add correct game name here)
    - "Red Dead Redemption 2"
    - "Elden Ring"
    - "The Witcher 3: Wild Hunt"
    - "Project Zomboid"
```
- video stream config 
```yaml 
video_capture: #All variables for video capture can be changed but not deleted
  env:
    - "RESOLUTION=w=1920:h=1080"
    - "PIX_FORMAT=nv12"
    - "THREADS=2"
    - "FILTER_THREADS=1"
    - "THREAD_QUEUE_SIZE=128"
    - "FPS=60"
    - "GOP=20" 
    - "CODEC=h264_vaapi" #codec must be the same as in webrtc config
    - "TUNE=zerolatency"
    - "PRESET=ultrafast"
    - "PROFILE=high"
    - "BITRATE=5000"
    - "BUF_SIZE=10000"
    - "PKT_SIZE=1200" # max is 1400
```
- webrtc config
```yaml 
streamer:
  video_codec: h264 # must be the same as in docker
  audio_codec: opus
```
- range of port whitch will be ysed by server 
```yaml 
udp_reader: 
  min_port: 5000 #UDP reader config/ this rage of ports will be used for udp reader
  max_port: 6000 #UDP reader config/ this rage of ports will be used for udp reader
```
- jwt tocken secret config
```yaml 
jwt:
  secret_key: secret
  expire: 24
```

### Web interface configuration
Soon appear here