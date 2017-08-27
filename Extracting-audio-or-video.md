The simplest way to extract audio or video from video file is by **IVideoInfo** interface:
```
try
{
    string rootPath = Path.Combine("C:\\", "samples");

    IVideoInfo videoInfo = new VideoInfo(Path.Combine(rootPath, "SampleVideo.mp4"));
    Console.WriteLine(videoInfo.ExtractVideo(Path.Combine(rootPath, "video.mp4"))
        ? "Video file created."
        : "Error. Video file does't created.");
    Console.WriteLine(videoInfo.ExtractAudio(Path.Combine(rootPath, "audio.mp4"))
        ? "Audio file created."
        : "Error. Audio file does't created.");
}
catch (IOException ioException)
{
    Console.WriteLine(ioException);
}
catch (ArgumentException argumentException)
{
     Console.WriteLine(argumentException);
}
```
Both effects are possible to create by [Conversions](https://github.com/tomaszzmuda/Xabe.FFMpeg/wiki/Conversions)