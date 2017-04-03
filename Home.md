# My Application of GSoC 17 with MIT App Inventor
### 1,Interest in App Inventor 

I think App Inventor stands for easier programming. It help people develop app more efficient.I am amazed with the novelty of App Inventor. I think develop a IDE based on App Inventor to programme for UAV (Unmanned Aerial Vehicle) is meaningful.

### 2,Proposed summer project 
Extensions.
I would to make some extensions for UAV.
### 3,Interest in introductory programming
In March，I started to know about App Inventor. Since I have a project about UAV and I want to develop a tool to programme on UAV. I need to learn App Inventor source code and introduce it to my tutor. My tutor also think it is a good idea.

### 4,Experience with development tools
In my school scientific research “Design and Implementation of Time XML Information Search Application System", I used JAVA to implement my algorithm. And my final year project is also develop with JAVA. I am familiar with java language. I also use other language like JavaScript and C++,python. 

### 5,Experience with teams, online developer communities, and large code bases
### Challenge 2:Creating a non-trivial app
This is some explanation for my app programmed by App Inventor.
* It is a app based on arduino. So we need to programme on arduino. and this is [arduino source code](https://github.com/immoshi/GSOP/tree/master/arduino).
* The app needs you to input the answer of your formula，it also can be used as a caculator.By click the compare button, the arduino panel will show your answer is right (the "**✓**"） on an 8x8 LED Matrix or wrong (the "**X**").
* The presentation of my application.
![the arduino shows the result-w100](https://github.com/immoshi/GSOP/blob/master/pictureofmyapp/IMG_20170403_193809.jpg)
![the arduino shows the result-w100](https://github.com/immoshi/GSOP/blob/master/pictureofmyapp/IMG_20170403_193832.jpg)
![the arduino shows the result-w100](https://github.com/immoshi/GSOP/blob/master/pictureofmyapp/IMG_20170403_193959.jpg)
![the layout of my application-w100](https://github.com/immoshi/GSOP/blob/master/pictureofmyapp/Screenshot_2017-04-03-19-41-58-877_appinventor.ai_test.CheckCalculate2.png)
![the layout of my application-w100](https://github.com/immoshi/GSOP/blob/master/pictureofmyapp/Screenshot_2017-04-03-19-42-02-898_appinventor.ai_test.CheckCalculate2.png)
### Challenge 2:Design challenge  Enhancing the Camera operation 
* The reason why useFront property is deprecated.

Because android api has been updated. The camera api was updated to camera2 api. And the code "android.intent.extras.CAMERA_FACING" is deprecated. 
* My solution

First, we need to know, there is two ways to use camera.The Android framework supports capturing images and video through the android.hardware.camera2 API or camera Intent. 
So if we used camera2 we to used those classes:

[android.hardware.camera2](https://developer.android.com/reference/android/hardware/camera2/package-summary.html)

This package is the primary API for controlling device cameras. It can be used to take pictures or videos when you are building a camera application.

Camera

This class is the older deprecated API for controlling device cameras.

SurfaceView

This class is used to present a live camera preview to the user.

MediaRecorder

This class is used to record video from the camera.

[My implement of camera2](https://github.com/immoshi/GSOP/blob/master/MyCamera2.java). The code shows my idea.but it cannot work.(I still not figure out the reason.I only have two days to accept this chanllenge since i am too late to know about GSoC, sooorry T_T). As the camera component is a no visable component, we can not used surfaceview to show, so i use SurfaceTexture instead.
Camera2 works in the following way:-

1,CameraManager-We uses it to get all camera’s available in the device each having cameraId like front camera and back camera and its properties can be obtained from CameraCharacterstics class.

2,CameraDevice- We can get camera device from cameraManager class by its id and perform related operations.

3,CaptureRequest- Create a CaptureRequest from cameradevice to capture images.

4,CameraCaptureSession- Create a CameraCaptureSession to get CaptureRequest’s from CameraDevice.

5,CameraCaptureSession.CaptureCallback- It will provide all the capture session results.

what is more:99% the frontal camera has id = "1", and the back camera id = "0" 
