## Camera Subsystem

To launch use
```
# ros2 launch mira2_perception camera_1.launch # Bottom Camera
make camera_1
# ros2 launch mira2_perception camera_2.launch # Front Camera
make camera_2
```

To view use
```
uv run ./src/dependencies/camera_driver/teststream.py
```
**If on laptop (GCS)**: Do the following `ip addr add ${GIVEN_UDP_IPV4_ADDRESS} dev ${ETHERNET_DEVICE} autojoin`
Where GIVEN_UDP_IPV4_ADDRESS is the address printed out by the script and ETHERNET_DEVICE can be found by using `ip link` and searching for the one starting with `e`

Also see [this article on troubleshooting it](https://fojta.wordpress.com/2014/09/24/troubleshooting-multicast-with-linux/)
And be sure to run this `sysctl net.ipv4.icmp_echo_ignore_broadcasts=0`

Be patient it takes time to work, to quickly see the video feed do `ffplay -f mjpeg <given udp address>

To record use
```
uv run ./src/dependencies/camera_driver/recordstream.py
```

To subscribe to the camera feed, use the following snippet (OpenCV)
```python3
os.environ["OPENCV_FFMPEG_CAPTURE_OPTIONS"] = (
    "fifo_size;500000|overrun_nonfatal;1|fflags;nobuffer|flags;low_delay|framedrop;1"
)


# UDP MJPEG stream URL with FFmpeg low-latency options
url = input("Enter the UDP MJPEG stream URL (e.g., udp://127.0.0.1:8554): ")

cap = cv2.VideoCapture(url, cv2.CAP_FFMPEG)
```