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
* It is a app based on arduino. So we need to programme on arduino. and [arduino source code](https://github.com/immoshi/GSOP/tree/master/arduino)
### Challenge 2:Design challenge  Enhancing the Camera operation 

The first challenge asked you to fork and clone the App Inventor sources from github and run your own local server; now it’s time to dive into the sources. You should consult our documentation, especially the developer overview to get started. Other documents about Component development will also be very helpful for this challenge. 
Consider the following problem:
App Inventor has a Camera component to take pictures with your device’s camera. The Paint Pot Extended with Camera tutorial is a good example of that. There used to be a property called ‘useFront’ that unfortunately had stopped working with newer releases of the Android OS. As explained in the reference doc, the property would allow an App Inventor developer to use the front camera as a default when opening up the Camera (note that the user would still be able to switch back to the back camera manually if wanted).
To get started with this challenge, you should do some research on why the property is not working anymore. Once you have an idea of what is going on, please document it.
To continue with the challenge, consider letting App Inventor to let the camera take pictures automatically, without requiring user manual intervention for each shot.  (Currently, the only way to take a picture is through user intervention; if this doesn’t seem obvious, play with the component for a bit and it should become clear.)
Describe your design for how this would appear to App Inventor users. What new components or properties or methods would you add?
Explain how you would implement change. Would you extend the existing Camera component, or would you create a separate component? You should say which files in the source tree would need to be added and modified, and indicate how they would need to be modified, and how the modifications would take advantage of features in the Android SDK.   You don’t have to provide running code, but you might want in include a couple of short code snippets at key points.  Your explanation should be clear enough that another developer could do the implementation.
There is a field in the Form to provide a URL to your report, which should cover the  the two parts of the challenge (front camera property issues, and your design to extend the component).