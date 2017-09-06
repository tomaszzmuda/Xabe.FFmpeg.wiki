Basic properties of video file can be read by **VideoInfo** class:
```
    string filePath = Path.Combine("C:\\", "samples", "SampleVideo.mp4");
    IVideoInfo videoInfo = new VideoInfo(filePath);
    Console.WriteLine(videoInfo.ToString());

```
Method **.ToString()** connects every possible property and format them. 

![](https://i.imgur.com/eGpYxdr.png)


VideoInfo also contains properties about media.
In **VideoProperties** property stores information about:
* Audio and video format
* Audio and video duration
* Size of full file and each stream
* Width and height of video
* Screen ratio
* Framerate

```
// Body of current **.ToString()** method
return $"Video fullName : {FileInfo.FullName}{Environment.NewLine}" +
        $"Video root : {Path.GetDirectoryName(FileInfo.FullName)}{Environment.NewLine}" +
        $"Video name: {FileInfo.Name}{Environment.NewLine}" +
        $"Video extension : {FileInfo.Extension}{Environment.NewLine}" +
        $"Video duration : {VideoProperties.VideoDuration}{Environment.NewLine}" +
        $"Video format : {VideoProperties.VideoFormat}{Environment.NewLine}" +
        $"Audio format : {VideoProperties.AudioFormat}{Environment.NewLine}" +
        $"Audio duration : {VideoProperties.AudioDuration}{Environment.NewLine}" +
        $"Aspect Ratio : {VideoProperties.Ratio}{Environment.NewLine}" +
        $"Framerate : {VideoProperties.Ratio} fps{Environment.NewLine}" +
        $"Resolution : {VideoProperties.Width} x {VideoProperties.Height}{Environment.NewLine}" +
        $"Size : {VideoProperties.Size} b";
```