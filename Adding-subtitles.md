# Adding subtitles #

There is two way to add subtitles into video.
First of it is to burn it into video. Next one is to add new stream with subtitles, like in .mkv format.

## Burning subtitles ##

    bool conversionResult = await new Conversion()
        .SetInput(Resources.MkvWithAudio)
        .SetSubtitle(Resources.Subtitle)
        .SetOutput(outputPath)
        .Start();

Or

    bool result = await ConversionHelper.BurnSubtitle(input, output, Resources.Subtitle)
                                                .Start();


## Add subtitle ##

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

