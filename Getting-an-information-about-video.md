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
return $"Video fullName : {FileInfo.FullName}{Environment.NewLine}" +
        $"Video root : {Path.GetDirectoryName(FileInfo.FullName)}{Environment.NewLine}" +
        $"Video name: {FileInfo.Name}{Environment.NewLine}" +
        $"Video extension : {FileInfo.Extension}{Environment.NewLine}" +
        $"Video duration : {videoInfo.VideoProperties.VideoDuration}{Environment.NewLine}" +
        $"Video format : {videoInfo.VideoProperties.VideoFormat}{Environment.NewLine}" +
        $"Audio format : {videoInfo.VideoProperties.AudioFormat}{Environment.NewLine}" +
        $"Audio duration : {videoInfo.VideoProperties.AudioDuration}{Environment.NewLine}" +
        $"Aspect Ratio : {videoInfo.VideoProperties.Ratio}{Environment.NewLine}" +
        $"Framerate : {videoInfo.VideoProperties.Ratio} fps{Environment.NewLine}" +
        $"Resolution : {videoInfo.VideoProperties.Width} x {videoInfo.VideoProperties.Height}{Environment.NewLine}" +
        $"Size : {videoInfo.VideoProperties.Size} b";
```