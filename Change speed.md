# Change speed #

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