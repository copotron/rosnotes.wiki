## Point grey cameras
```
roslaunch pointgrey_camera_driver camera.launch camera_serial:=xxxxxxx1
roslaunch pointgrey_camera_driver camera.launch camera_serial:=xxxxxxx2

rosrun image_view image_view image:=/camera/image_color
```
