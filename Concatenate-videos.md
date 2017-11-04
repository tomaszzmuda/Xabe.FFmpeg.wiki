# Concatenate videos #

# Extracting audio #

The simplest way to concatenate video files is by **ConversionHelper**:

    string inputVideoPath0 = Path.Combine("C:\\", "Temp", "video0.mp4");
    string inputVideoPath1 = Path.Combine("C:\\", "Temp", "video1.mp4");
    string inputVideoPath2 = Path.Combine("C:\\", "Temp", "video2.mp4");
    string outputPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await ConversionHelper.Concatenate(outputPath, inputVideoPath0, inputVideoPath1, inputVideoPath2);

It is possible with [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too but input should be in *.ts format:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "audio.mp3");
    var conversionResult = await new Conversion().SetInput(inputVideoPath)
		 .DisableChannel(Channel.Video)
		 .SetOutput(outputAudioPath)
		 .Start();