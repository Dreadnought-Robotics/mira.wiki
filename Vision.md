## Camera Subsystem

To launch use
```
make camera_bottomcam
make camera_frontcam

# Any connected camera
make camera_auto

```

> [!WARNING]
> The IMX335 cameras all report the same vendor ID, product ID & serial no so the software can't differentiate between them besides them being on different USB ports -> This may result in them being swapped.

To connect to the camera stream, use the ROS2 topic `/camera_{name}/image_raw` or preferably use [image_transport](https://wiki.ros.org/image_transport) ([tutorial](https://github.com/ros-perception/image_transport_tutorials#cpp_simple_image_sub)) since it can automatically select the most optimal image transport for efficient transfer

Example subscriber / publisher with image_transport:
```python3
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np

class ImagePubSubNode(Node):
    def __init__(self):
        super().__init__('image_pubsub')
        self.bridge = CvBridge()
        self.pub = self.create_publisher(Image, 'camera/image', 10)
        self.sub = self.create_subscription(
            Image, 'camera/image', self.callback, 10)
        self.timer = self.create_timer(0.1, self.publish_image)  # ~10 FPS

    def publish_image(self):
        # Create test cv2 Mat (480x640 BGR)
        mat = np.zeros((480, 640, 3), dtype=np.uint8)
        cv2.circle(mat, (320, 240), 100, (0, 255, 0), -1)
        
        # Convert cv2 Mat to ROS Image msg
        msg = self.bridge.cv2_to_imgmsg(mat, encoding='bgr8')
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'camera'
        self.pub.publish(msg)
        self.get_logger().info('Published cv Mat as Image')

    def callback(self, msg):
        # Get ROS Image as cv2 Mat
        mat = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        
        # Process Mat (e.g., add red circle)
        cv2.circle(mat, (100, 100), 50, (0, 0, 255), -1)
        cv2.imshow('Processed Image', mat)
        cv2.waitKey(1)
        
        # Optional: Publish processed Mat back
        proc_msg = self.bridge.cv2_to_imgmsg(mat, encoding='bgr8')
        proc_msg.header.stamp = self.get_clock().now().to_msg()
        proc_msg.header.frame_id = 'camera_processed'
        self.pub.publish(proc_msg)  # Reuse pub or create separate
        self.get_logger().info('Received/processed cv Mat')

def main(args=None):
    rclpy.init(args=args)
    node = ImagePubSubNode()
    rclpy.spin(node)
    cv2.destroyAllWindows()
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()

```


If not using ROS2 then you can use OpenCV's VideoCapture with the rtsp stream URL which will look something like `rtsp://<MACHINE_IP>:2001/image_rtsp` and should be printed when the node is launched.
If running with OpenCV, you can export the following env var for better performance with the RTSP stream, 
```
export OPENCV_FFMPEG_CAPTURE_OPTIONS="fifo_size;500000|overrun_nonfatal;1|fflags;nobuffer|flags;low_delay|framedrop;1|vf;setpts=0"
```
Alternativley, this python snippet can be embedded:
```python3
import os
os.environ["OPENCV_FFMPEG_CAPTURE_OPTIONS"] = "fifo_size;500000|overrun_nonfatal;1|fflags;nobuffer|flags;low_delay|framedrop;1|vf;setpts=0"
```

> [!NOTE]
> If you are using the camera image to generate a pose / transform, Please be careful to use the appropriate frame id for each source camera > and also use the calibration provided by /camera_{name}/camera_info

Alternativley, take the calibration info from [here](https://docs.google.com/spreadsheets/d/1e0XSJkmfluJ2176J2wu4kyMkYDVgI-w4tvqM8HKR2c4)

This is also the preferable way to view the camera stream externally, For minimal latency when viewing the RTSP stream externally, use:
```bash
ffplay -fflags nobuffer -flags low_delay -framedrop -vf "setpts=0" rtsp://192.168.2.6:8554/image_rtsp
```

### Calibration
```
ros2 run camera_calibration cameracalibrator --size 8x6 --square 0.108 image:=/camera/image_raw --no-service-check
```

Where 8x6 is the number of inner vertices, square is the side length of any square in cm (usually 0.025) and image are the topics from where to take the images

## New Camera
To configure a new camera, You only need to find its usb device path, which can be obtained from `gst-device-monitor-1.0 Video/Source`, Which gives output like this
```
...
device.usb_path = "usb-3610000.usb-2.4" <-- A String like this
...
```
Put this into the launch file, [example](https://github.com/Dreadnought-Robotics/mira/blob/master/src/mira2_perception/launch/camera_front.launch.py)
