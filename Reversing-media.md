Reversing is easy by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion) method:

            var inputPath = Path.Combine("C:\\", "samples", "video0.mp4");
            var outputPath = Path.Combine("C:\\", "samples", "result.mp4");
            var conversionResult = new Conversion()
                .SetInput(inputPath)
                .Reverse(Channel.Both)
                .SetOutput(outputPath)
                .Start();
It is possible to reverse audio, video or both by channel parameter. 