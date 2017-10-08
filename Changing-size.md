# Changing size #

The simplest way to change video size is by **ConversionHelper**:

    var inputPath = Path.Combine("C:\\", "samples", "video1280x720.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "video640x360.mp4");
    var size = new VideoSize(640, 360);
    var conversionResult = await ConversionHelper.ChangeSize(inputPath, outputPath, size).Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:

    var inputPath = Path.Combine("C:\\", "samples", "video1280x720.mp4");
    var outputPath = Path.Combine("C:\\", "samples", "video640x360.mp4");
    var size = new VideoSize(640, 360);
    var conversionResult = await new Conversion()
                .SetInput(inputPath)
                .SetScale(size)
                .SetOutput(output);