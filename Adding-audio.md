# Adding audio #

# Extracting audio #

The simplest way to add audio to video file is by **ConversionHelper**:

    string inputVideoPath = Path.Combine("C:\\", "Temp", "video.mp4");
    string inputAudioPath = Path.Combine("C:\\", "Temp", "audio.mp3");
    string outputAudioPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await ConversionHelper.AddAudio(inputVideoPath, inputAudioPath, outputAudioPath)
	     .Start();

It is possible by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:

    string inputVideoPath = Path.Combine("C:\\", "Temp", "video.mp4");
    string inputAudioPath = Path.Combine("C:\\", "Temp", "audio.mp3");
    string outputAudioPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await new Conversion()
                .SetInput(inputVideoPath, inputAudioPath)
                .StreamCopy(Channel.Video)
                .SetAudio(AudioCodec.Aac, AudioQuality.Hd)
                .SetOutput(outputAudioPath)
                .Start();