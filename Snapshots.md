The simplest way to get snapshot is by **ConversionHelper**:

            var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
            var outputPath = Path.Combine("C:\\", "samples", "result.png");
            var source = new VideoInfo(inputPath);
            var size = new Size(source.VideoProperties.Width, source.VideoProperties.Height);
            var captureTime = TimeSpan.FromSeconds(2);
            var conversionResult = await ConversionHelper.Snapshot(inputPath, outputPath, size, captureTime).Start();

Parameter **size** can be null then (or when some value is zero) size is getting from video file properties. If **captureTime** is null then snapshot will be taken from 1/3 duration of movie. 

Conversion always returns snapshot in **png** file format so **outputPath** should be with correct extension. 

The same result can be created by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:

            var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
            var outputPath = Path.Combine("C:\\", "samples", "result.png");
            var source = new VideoInfo(inputPath);
            var size = new Size(source.VideoProperties.Width, source.VideoProperties.Height);
            var captureTime = TimeSpan.FromSeconds(2);
            var conversionResult = await new Conversion()
                .SetInput(inputPath)
                .SetVideo(VideoCodec.Png)
                .SetOutputFramesCount(1)
                .SetSeek(captureTime)
                .SetSize(size)
                .SetOutput(outputPath).Start();
