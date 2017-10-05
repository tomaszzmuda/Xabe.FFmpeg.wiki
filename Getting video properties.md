# Getting an information about video #

Basic properties of video file can be read by **VideoInfo** class:

    string filePath = Path.Combine("C:\\", "samples", "SampleVideo.mp4");
    IVideoInfo videoInfo = new VideoInfo(filePath);
    Console.WriteLine(videoInfo.ToString());

Method **VideoInfo.ToString()** connects every possible property and format them. 

![](assets/videoInfoProperties.png)

VideoInfo also contains properties about media.
In **VideoProperties** property stores information about:

- Audio and video format
- Audio and video duration
- Size of full file and each stream
- Width and height of video
- Screen ratio
- Framerate

        string testVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
        var videoInfo = new VideoInfo(testVideoPath);
        Console.Out.Write($"Video fullName : {videoInfo.FileInfo.FullName}{Environment.NewLine}" +
                          $"Video root : {Path.GetDirectoryName(videoInfo.FileInfo.FullName)}{Environment.NewLine}" +
                          $"Video name: {videoInfo.FileInfo.Name}{Environment.NewLine}" +
                          $"Video extension : {videoInfo.FileInfo.Extension}{Environment.NewLine}" +
                          $"Video duration : {videoInfo.VideoProperties.VideoDuration}{Environment.NewLine}" +
                          $"Video format : {videoInfo.VideoProperties.VideoFormat}{Environment.NewLine}" +
                          $"Audio format : {videoInfo.VideoProperties.AudioFormat}{Environment.NewLine}" +
                          $"Audio duration : {videoInfo.VideoProperties.AudioDuration}{Environment.NewLine}" +
                          $"Aspect Ratio : {videoInfo.VideoProperties.Ratio}{Environment.NewLine}" +
                          $"Framerate : {videoInfo.VideoProperties.Ratio} fps{Environment.NewLine}" +
                          $"Resolution : {videoInfo.VideoProperties.Width} x {videoInfo.VideoProperties.Height}{Environment.NewLine}" +
                          $"Size : {videoInfo.VideoProperties.Size} b");