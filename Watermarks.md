# Watermarks #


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
