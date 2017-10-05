# Extracting video #

The simplest way to extract video video file is by **IConversionHelper**:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mkv");
    string outputVideoPath = Path.Combine("D:\\", "Temp", "video.mp4");
    var conversionResult = await ConversionHelper.ExtractVideo(inputVideoPath, outputAudioPath)
	     .Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:

    string inputVideoPath = Path.Combine("D:\\", "Temp", "input.mp4");
    string outputAudioPath = Path.Combine("D:\\", "Temp", "video.mp4");
    var conversionResult = await new Conversion().SetInput(inputVideoPath)
	     .DisableChannel(Channel.Audio)
	     .SetOutput(outputVideoPath)
	     .Start();