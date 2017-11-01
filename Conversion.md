# Conversion #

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