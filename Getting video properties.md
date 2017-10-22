# Getting an information about video #

Basic properties of video file can be read by **VideoInfo** class:

    string filePath = Path.Combine("C:\\", "samples", "SampleVideo.mp4");
    IMediaInfo videoInfo = new MediaInfo(filePath);
    Console.WriteLine(videoInfo.ToString());

Method **MediaInfo.ToString()** connects every possible property and format them. 

![](assets/videoInfoProperties.png)

MediaInfo also contains properties about media.
Property **Properties** stores information about:

- Audio and video format
- Audio and video duration
- Size of full file and each stream
- Width and height of video
- Screen ratio
- Framerate

        string testVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
        IMediaInfo mediaInfo = new MediaInfo(testVideoPath);
        Console.Out.Write($"Video fullName : {mediaInfo.FileInfo.FullName}{Environment.NewLine}" +
                          $"Video root : {Path.GetDirectoryName(mediaInfo.FileInfo.FullName)}{Environment.NewLine}" +
                          $"Video name: {mediaInfo.FileInfo.Name}{Environment.NewLine}" +
                          $"Video extension : {mediaInfo.FileInfo.Extension}{Environment.NewLine}" +
                          $"Video duration : {mediaInfo.Properties.VideoDuration}{Environment.NewLine}" +
                          $"Video format : {mediaInfo.Properties.VideoFormat}{Environment.NewLine}" +
                          $"Audio format : {mediaInfo.Properties.AudioFormat}{Environment.NewLine}" +
                          $"Audio duration : {mediaInfo.Properties.AudioDuration}{Environment.NewLine}" +
                          $"Aspect Ratio : {mediaInfo.Properties.Ratio}{Environment.NewLine}" +
                          $"Framerate : {mediaInfo.Properties.Ratio} fps{Environment.NewLine}" +
                          $"Resolution : {mediaInfo.Properties.Width} x {mediaInfo.Properties.Height}{Environment.NewLine}" +
                          $"Size : {mediaInfo.Properties.Size} b");