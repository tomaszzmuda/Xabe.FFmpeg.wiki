# Gifs #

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