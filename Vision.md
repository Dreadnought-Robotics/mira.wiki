## Camera Subsystem

To launch use
```
# ros2 launch mira2_perception camera_front.launch # Bottom Camera
make camera_1
# ros2 launch mira2_perception camera_bottom.launch # Front Camera
make camera_2

# Any connected camera
make camera_auto

```

> [!WARNING]
> The IMX335 cameras all report the same vendor ID, product ID & serial no so the software can't differentiate between them besides them being on different USB ports -> This may result in them being swapped.

To connect to the camera stream, use the ROS2 topic `/camera_{name}/image_raw` or preferably use [image_transport](https://wiki.ros.org/image_transport) ([tutorial](https://github.com/ros-perception/image_transport_tutorials#cpp_simple_image_sub)) since it can automatically select the most optimal image transport for efficient transfer

If not using ROS2 then you can use OpenCV's VideoCapture with the rtsp stream URL which will look something like `rtsp://<MACHINE_IP>:2001/image_rtsp` and should be printed when the node is launched.

This is also the preferable way to view the camera stream externally, You can use `ffplay <RTSP_URL>` to view it from any connected device
