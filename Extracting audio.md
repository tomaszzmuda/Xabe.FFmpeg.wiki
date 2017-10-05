# Extracting audio #

The simplest way to extract audio video file is by **IConversionHelper**:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "audio.mp3");
    var conversionResult = await ConversionHelper.ExtractAudio(inputVideoPath, outputAudioPath)
	     .Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "audio.mp3");
    var conversionResult = await new Conversion().SetInput(inputVideoPath)
		 .DisableChannel(Channel.Video)
		 .SetOutput(outputAudioPath)
		 .Start();