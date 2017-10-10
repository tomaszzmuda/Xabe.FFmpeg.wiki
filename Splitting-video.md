The simplest way to split video file is by **ConversionHelper**:

            var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
            var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
            TimeSpan start = TimeSpan.FromSeconds(1);
            TimeSpan duration = TimeSpan.FromSeconds(3);
            var conversionResult = await ConversionHelper.Split(inputPath, start, duration, outputPath).Start();

This effects are possible to create by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) too:
            
            var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
            var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
            TimeSpan start = TimeSpan.FromSeconds(1);
            TimeSpan duration = TimeSpan.FromSeconds(3);
            var conversionResult = await new Conversion()
                .SetInput(inputPath)
                .Split(start, duration)
                .SetOutput(outputPath).Start();
