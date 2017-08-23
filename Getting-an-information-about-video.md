Basic properties of video file can be read by **VideoInfo** class:
```
try
{
    IVideoInfo videoInfo = new VideoInfo("C:\\samples\\SampleVideo_1280x720_1mb.mp4");
    Console.WriteLine(videoInfo.ToString());
}
catch (ArgumentException e)
{
    Console.WriteLine(e);
}
```
Method **.ToString()** connects every possible property and format them. 

![](https://image.ibb.co/kc9omk/fileinfo.png)

