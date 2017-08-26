Basic properties of video file can be read by **VideoInfo** class:
```
try
{
    string filePath = Path.Combine("C:\\", "samples", "SampleVideo.mp4");
    IVideoInfo videoInfo = new VideoInfo(filePath);
    Console.WriteLine(videoInfo.ToString());
}
catch (ArgumentException e)
{
    Console.WriteLine(e);
}
```
Method **.ToString()** connects every possible property and format them. 

![](https://image.ibb.co/kc9omk/fileinfo.png)

