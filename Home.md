# Xabe.FFmpeg #

- [Getting media properties](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#getting-media-properties) 
- [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) 
- [Stop conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#stop-conversion) 
- [Conversion helper ](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion-helper) 
- [Extracting audio](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#extracting-audio) 
- [Extracting video](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#extracting-video) 
- [Reversing media](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#reversing-media) 
- [Adding audio](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#adding-audio) 
- [Adding subtitles](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#adding-subtitles) 
- [Change speed](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#change-speed) 
- [Changing size](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#changing-size) 
- [Changing video format](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#changing-video-format) 
- [Concatenate videos](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#concatenate-videos) 
- [Split](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#split) 
- [Watermarks](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#watermarks)
- [Snapshot](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#snapshot)
- [Gifs](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#gifs)
- [Own arguments](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#own-arguments)
- [Conversions queue](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversions-queue)
- [Converting subtitles](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#converting-subtitles)

## Getting media properties ##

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


## Conversion ##

**Xabe.FFmpeg.Conversion** is the main class to handle FFmpeg conversions.
User can manipulate audio and video through this class.

Sample below shows basic conversion video file from mkv to mp4 format:

    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
	IConversion conversion = new Conversion();
    bool conversionResult = await conversion
        .SetInput(Resources.MkvWithAudio)
        .SetOutput(outputPath)
        .Start();

Almost all methods in **Xabe.FFmpeg.Conversion** returns **IConversion**. It's allow to create chain of methods.
Conversion object could be use more than once:

	string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
	IConversion conversion = new Conversion()
		.SetInput(Resources.MkvWithAudio)
        .SetOutput(outputPath);
	await conversion.Start();
	
	outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
	conversion.SetOutput(outputPath);
	await conversion.Start();

Method **Xabe.FFmpeg.Conversion.Clear()** it used to set IConversion to untouched state. All parameters passed to it are overrided by default values.

**IConversion** provide events to handle FFmpeg output. **OnDataReceived** and **OnProgress** events allow redirect FFmpeg output to user and inform him about progress.

	IConversion conversion = new Conversion();
    conversion.OnProgress += (duration, totalLength) =>
    {
		var percent = (int) (Math.Round(Duration.TotalSeconds / TotalLength.TotalSeconds, 2) * 100);
		_logger.LogInformation($"[{e.Duration} / {e.TotalLength}] {percent}%");
    };

**OnDataReceived:**

	IConversion conversion = new Conversion();
    conversion.OnDataReceived += (sender, args) => { ffmpegOuput += $"{args.Data}{Environment.NewLine}"; };


## Stop conversion ##

Started conversion could be stopped. This requires passing **CancellationToken** to **Start** method.

	var cancellationTokenSource = new CancellationTokenSource();
    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
	IConversion conversion = new Conversion();
    bool conversionResult = await conversion
        .SetInput(Resources.MkvWithAudio)
        .SetOutput(outputPath)
        .Start(cancellationTokenSource.Token);

**CancellationTokenSource** can be cancelled manually...

    cancellationTokenSource.Cancel();

or automatically after period of time:
	
	cancellationTokenSource.CancelAfter(500);

## Conversion Helper ##

**ConversionHelper** is static class with conversion snippets. Most simple conversions will be done with helpers or little modification. That was designed to simplify typical conversions and teach how to create own solutions. 

**ConversionHelper** is good point to start using **Xabe.FFmpeg** library. Every method may be used as templete for a more complicated conversions or just to getting things done (probably most that you need). If you think that your new conversion method is really useful do not worry about include them to **ConversionHelper** by pull request. 

## Extracting audio ##

The simplest way to extract audio video file is by **ConversionHelper**:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "audio.mp3");
    var conversionResult = await ConversionHelper.ExtractAudio(inputVideoPath, outputAudioPath)
	     .Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "audio.mp3");
    var conversionResult = await new Conversion().SetInput(inputVideoPath)
		 .DisableChannel(Channel.Video)
		 .SetOutput(outputAudioPath)
		 .Start();

## Extracting video ##

The simplest way to extract video file is by **ConversionHelper**:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mkv");
    string outputVideoPath = Path.Combine("D:\\", "Temp", "video.mp4");
    var conversionResult = await ConversionHelper.ExtractVideo(inputVideoPath, outputAudioPath)
	     .Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "video.mp4");
    var conversionResult = await new Conversion().SetInput(inputVideoPath)
	     .DisableChannel(Channel.Audio)
	     .SetOutput(outputVideoPath)
	     .Start();

## Reversing media ##

Reversing is easy by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) method:

	var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
	var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
	var conversionResult = await new Conversion()
	    .SetInput(inputPath)
	    .Reverse(Channel.Both)
	    .SetOutput(outputPath)
	    .Start();
It is possible to reverse audio, video or both by channel parameter. 

## Adding audio ##

The simplest way to add audio to video file is by **ConversionHelper**:

    string inputVideoPath = Path.Combine("C:\\", "Temp", "video.mp4");
    string inputAudioPath = Path.Combine("C:\\", "Temp", "audio.mp3");
    string outputAudioPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await ConversionHelper.AddAudio(inputVideoPath, inputAudioPath, outputAudioPath)
	     .Start();

It is possible by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:

    string inputVideoPath = Path.Combine("C:\\", "Temp", "video.mp4");
    string inputAudioPath = Path.Combine("C:\\", "Temp", "audio.mp3");
    string outputAudioPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await new Conversion()
                .SetInput(inputVideoPath, inputAudioPath)
                .StreamCopy(Channel.Video)
                .SetAudio(AudioCodec.Aac, AudioQuality.Hd)
                .SetOutput(outputAudioPath)
                .Start();

## Adding subtitles ##

There is two way to add subtitles into video.
First of it is to burn it into video. Next one is to add new stream with subtitles, like in .mkv format.

### Burning subtitles ###

**IConversion.SetSubtitle** method allows to burn subtitle into video. Encoding arameter has to be added only if subtitle encoding is other than UTF-8. Styles and size of subtitles can be changed too.

	//IConversion SetSubtitle(string subtitlePath, string encode, string style, Size originalSize);

    bool conversionResult = await new Conversion()
        .SetInput(Resources.MkvWithAudio)
        .SetSubtitle(Resources.SubtitleSrt, "UTF-8", "Fontsize=20,PrimaryColour=&H00ffff&,MarginV=30", new Size(1024, 768))
        .SetOutput(outputPath)
        .Start();

Or

    bool result = await ConversionHelper.BurnSubtitle(input, output, Resources.Subtitle)
                                                .Start();


### Add subtitle ###

    bool conversionResult = await new Conversion()
        .SetInput(Resources.MkvWithAudio)
        .AddSubtitle(Resources.Subtitle, "ger")
        .AddSubtitle(Resources.Subtitle, "eng")
        .StreamCopy(Channel.Both)
        .SetOutput(outputPath)
        .Start();

Or

	bool result = await ConversionHelper.AddSubtitle(input, output, Resources.Subtitle, "pol")
                                                .Start();


## Change speed ##

This method will double te speed of audio and video streams:

    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
    bool conversionResult = await new Conversion()
        .SetInput(Resources.MkvWithAudio)
        .SetSpeed(Speed.UltraFast)
        .UseMultiThread(true)
        .SetOutput(outputPath)
        .SetVideo(VideoCodec.LibX264, 2400)
        .SetAudio(AudioCodec.Aac, AudioQuality.Ultra)
        .ChangeSpeed(Channel.Both, 2.0)
        .Start();



**IConversion.ChangeSpeed** method accepting 2 arguments: channel which should be speed up/down and multiplayer.
Multiplayer have to be between **0.5** and **2.0**. If you want to speed up streams use values greater than 1, else less than 1.

## Changing size ##

The simplest way to change video size is by **ConversionHelper**:

    var inputPath = Path.Combine("C:\\", "samples", "video1280x720.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "video640x360.mp4");
    var size = new VideoSize(640, 360);
    var conversionResult = await ConversionHelper.ChangeSize(inputPath, outputPath, size).Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:

    var inputPath = Path.Combine("C:\\", "samples", "video1280x720.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "video640x360.mp4");
    var size = new VideoSize(640, 360);
    var conversionResult = await new Conversion()
                .SetInput(inputPath)
                .SetScale(size)
                .SetOutput(output);

## Changing video format ##

**ConversionHelper** contains few predefinied methods to change video format e.g.:

      string inputVideoPath = Path.Combine("C:\\", "Temp", "input.mp4");
      string outputPathOgv = Path.Combine("C:\\", "Temp", "result.ogv");
      string outputPathTs = Path.Combine("C:\\", "Temp", "result.ts");
      string outputPathWebm = Path.Combine("C:\\", "Temp", "result.webm");

      await ConversionHelper.ToOgv(inputVideoPath, outputPathOgv).Start();
      await ConversionHelper.ToTs(inputVideoPath, outputPathTs).Start();
      await ConversionHelper.ToWebM(inputVideoPath, outputPathWebm).Start();

More conversion types is possible by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion):

      string inputVideoPath = Path.Combine("C:\\", "Temp", "input.mp4");
      string outputPathTs = Path.Combine("C:\\", "Temp", "result.ts");

      await new Conversion()
                .SetInput(inputVideoPath)
                .StreamCopy(Channel.Both)
                .SetBitstreamFilter(Channel.Video, Filter.H264_Mp4ToAnnexB)
                .SetCodec(VideoCodec.MpegTs)
                .SetOutput(outputPathTs).Start();


## Concatenate videos ##

The simplest way to concatenate video files is by **ConversionHelper**:

    string inputVideoPath0 = Path.Combine("C:\\", "Temp", "video0.mp4");
    string inputVideoPath1 = Path.Combine("C:\\", "Temp", "video1.mp4");
    string inputVideoPath2 = Path.Combine("C:\\", "Temp", "video2.mp4");
    string outputPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await ConversionHelper.Concatenate(outputPath, inputVideoPath0, inputVideoPath1, inputVideoPath2);

It is possible with [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too but input should be in *.ts format (conversion is just included in ConversionHelper method. To convert look at [Changing video format](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#changing-video-format)):

    string inputVideoPath0 = Path.Combine("C:\\", "Temp", "video0.ts");
    string inputVideoPath1 = Path.Combine("C:\\", "Temp", "video1.ts");
    string outputPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var tsPathList = new[] { inputVideoPath0, inputVideoPath1 };
    var conversionResult = await new Conversion()
                .Concat(tsPathList)
                .StreamCopy(Channel.Both)
                .SetBitstreamFilter(Channel.Audio, Filter.Aac_AdtstoAsc)
                .SetOutput(outputPath)
                .Start()

## Split ##

The simplest way to split video file is by **ConversionHelper**:

    var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
    TimeSpan start = TimeSpan.FromSeconds(1);
    TimeSpan duration = TimeSpan.FromSeconds(3);
    var conversionResult = await ConversionHelper.Split(inputPath, start, duration, outputPath).Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:
            
    var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
    TimeSpan start = TimeSpan.FromSeconds(1);
    TimeSpan duration = TimeSpan.FromSeconds(3);
    var conversionResult = await new Conversion()
        .SetInput(inputPath)
        .Split(start, duration)
        .SetOutput(outputPath)
		.Start();


## Watermarks ##


Example of use watermarks:

    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
    bool conversionResult = await new Conversion()
        .SetInput(Resources.MkvWithAudio)
        .SetWatermark(Resources.PngSample, Position.BottomRight)
        .SetOutput(outputPath)
        .Start();

![](assets/watermark.png)

This effect could be possible using **ConversionHelper.SetWatermark** too:

    string output = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp3);
    bool result = await ConversionHelper.SetWatermark(Resources.Mp4WithAudio, Resources.PngSample, Position.Center, output).Start();

Watermark can be set in different position on image.

- Position.UpperRight
- Position.BottomRight
- Position.Right
- Position.BottomLeft
- Position.UpperLeft
- Position.Left
- Position.Center
- Position.Bottom
- Position.Up


## Snapshot ##

The simplest way to get snapshot is by **ConversionHelper**:

    var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "result.png");
    var size = new Size(source.VideoProperties.Width, source.VideoProperties.Height);
    var captureTime = TimeSpan.FromSeconds(2);
    var conversionResult = await ConversionHelper.Snapshot(inputPath, outputPath, size, captureTime).Start();

Parameter **size** can be null then (or when some value is zero) size is getting from video file properties. If **captureTime** is null then snapshot will be taken from 1/3 duration of movie. 

Conversion always returns snapshot in **png** file format so **outputPath** should be with correct extension. 

The same result can be created by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki#conversion) too:

    var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "result.png");
    var size = new Size(source.VideoProperties.Width, source.VideoProperties.Height);
    var captureTime = TimeSpan.FromSeconds(2);
    var conversionResult = await new Conversion()
        .SetInput(inputPath)
        .SetVideo(VideoCodec.Png)
        .SetOutputFramesCount(1)
        .SetSeek(captureTime)
        .SetSize(size)
        .SetOutput(outputPath)
		.Start();

## Gifs ##

FFmpeg allows to create gif file from video. 
Number of loops (one to unfinity) and delay between repeats can be specified in parameters.
Easiest way to get gif from video is to use **ConversionHelper.ToGif** method:

    public static IConversion ToGif(string inputPath, string output, int loop, int delay = 0)
    {
        return new Conversion()
            .SetInput(inputPath)
            .SetLoop(1, delay)
            .SetOutput(output);
    }

OR

    /// <summary>
    ///     Loop over the input stream. Currently it works only for image streams. (-loop)
    /// </summary>
    /// <param name="count">Number of repeats</param>
    /// <param name="delay">Delay between repeats (in seconds)</param>
    /// <returns>IConversion object</returns>
    IConversion SetLoop(int count, int delay = 0);


Example of use:

	string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Gif);
	bool conversionResult = await new Conversion()
	    .SetInput(Resources.Mp4)
	    .SetLoop(1)
	    .SetOutput(outputPath)
	    .Start();

## Own arguments ##

It is impossible to wrap all funcionality of FFmpeg in C#. To perform more complex tasks it will be necessary to pass your own arugments directly to FFmpeg.

If you want to add additional parameter to IConversion use **AddParameter** method. All parameters added in this way will go near the end of ffmpeg arguments, just before output parameter. This code add 3 parameters to conversion: **-ss** (start position), **-t** (duration) and **-s** (size).

	bool conversionResult = await new Conversion().SetInput(Resources.MkvWithAudio)
	  .AddParameter($"-ss {TimeSpan.FromSeconds(1)} -t {TimeSpan.FromSeconds(1)}")
	  .AddParameter("-s 1920x1080")
	  .SetOutput(outputPath)
	  .Start();

	//Output ffmpeg arguments should look like "ffmpeg.exe -i sample.mkv -ss 1 -t 1 -s 1920x1080 output.mp4"

Also your can pass only your own arguments, without helping from IConversion class. Simplest conversion, from one format to another can be obtained in this way:

	string inputFile = Path.Combine(Environment.CurrentDirectory, "Resources", "SampleVideo_360x240_1mb.mkv");
    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
    string arguments = $"-i \"{inputFile}\" \"{outputPath}\"";

	bool conversionResult = await new Conversion().Start(arguments);


In result **arguments** variable should look like this (depends on OS and directories):

    -i "C:\Xabe.FFmpeg\Xabe.FFmpeg.Test\bin\Debug\netcoreapp2.0\Resources\SampleVideo_360x240_1mb.mkv" "C:\Temp\tmpA1AA.mp4"

That string will be passed directly to FFmpeg so final command running in console will looks like:

    ffmpeg.exe -i "C:\Xabe.FFmpeg\Xabe.FFmpeg.Test\bin\Debug\netcoreapp2.0\Resources\SampleVideo_360x240_1mb.mkv" "C:\Temp\tmpA1AA.mp4"



## Conversions queue ##

ConversionQueue provide easy to use interface to queue conversions.
If parallel flag is set to true, Queue will process multiple conversions simultaneously. 
Number of parallel executions is equal number of cores, which give the best performance.
With parallel flag, multithread in IConversion object should be disabled to gain performance.
It is a lot more efficent in conversion small files under few megabytes.

    var queue = new ConversionQueue(parallel: false);
	IConversion conversion = ConversionHelper.ToMp4(Resources.MkvWithAudio, output, multithread: false);
	IConversion conversion2 = ConversionHelper.ToMp4(Resources.MkvWithAudio, output2, multithread: false);
	queue.Add(conversion);
	queue.Add(conversion2);

	queue.Start();

### Events ###

OnException:

	queue.OnException += (number, count, conversion) =>
	{
		System.Console.Out.WriteLine($"Exception when converting file {number}/{count}");
	};


OnConverted:

	queue.OnConverted += (number, count, conversion) =>
	{
		System.Console.Out.WriteLine($"File {number}/{count} converted into {conversion.OutputFilePath}");
	};

## Converting subtitles ##

One of FFmpeg functionality is conversion of subtitles. Xabe.FFmpeg provides some methods to handle subtitles. First of it, it's class **Xabe.FFmpeg.Subtitle**. It has only one method **Convert**.

	var subtitleFormat = SubtitleFormat.SRT;
    bool conversionResult = await new Subtitle(Resources.SubtitleSrt).Convert(outputPath, subtitleFormat);