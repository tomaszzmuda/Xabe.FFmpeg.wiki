# Concatenate videos #

# Extracting audio #

The simplest way to concatenate video files is by **ConversionHelper**:

    string inputVideoPath0 = Path.Combine("C:\\", "Temp", "video0.mp4");
    string inputVideoPath1 = Path.Combine("C:\\", "Temp", "video1.mp4");
    string inputVideoPath2 = Path.Combine("C:\\", "Temp", "video2.mp4");
    string outputPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var conversionResult = await ConversionHelper.Concatenate(outputPath, inputVideoPath0, inputVideoPath1, inputVideoPath2);

It is possible with [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too but input should be in *.ts format (conversion is just included in ConversionHelper method. To convert look at [Changing video format](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Changing-video-format)):

    string inputVideoPath0 = Path.Combine("C:\\", "Temp", "video0.ts");
    string inputVideoPath1 = Path.Combine("C:\\", "Temp", "video1.ts");
    string outputPath = Path.Combine("C:\\", "Temp", "result.mp4");
    var tsPathList = new[] { inputVideoPath0, inputVideoPath1 };
    var conversionResult = await new Conversion()
                .Concat(tsPathList)
                .StreamCopy(Channel.Both)
                .SetBitstreamFilter(Channel.Audio, Filter.Aac_AdtstoAsc)
                .SetOutput(outputPath)
                .Start()