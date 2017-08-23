The simplest way to extract audio or video from video file is by **IVideoInfo** interface:
```
try
{
    IVideoInfo videoInfo = new VideoInfo("C:\\samples\\SampleVideo_1280x720_1mb.mp4");
    Console.WriteLine(videoInfo.ExtractVideo("C:\\samples\\SampleVideo_1280x720_1mb_Video.mp4")
	? "Video file created."
	: "Error. Video file does't created.");	
    Console.WriteLine(videoInfo.ExtractAudio("C:\\samples\\SampleVideo_1280x720_1mb_Audio.mp4")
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