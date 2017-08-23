Basic properties of video file can be read by **VideoInfo** class:
```
    IVideoInfo videoInfo = new VideoInfo("C:\\samples\\SampleVideo_1280x720_1mb.mp4");
    Console.WriteLine(videoInfo.ToString());
```
Method **.ToString()** connects every possible property and format them. 

![](https://image.ibb.co/kc9omk/fileinfo.png)

Creating **VideoInfo** with file that doesn't exist will throw **ArgumentException**.