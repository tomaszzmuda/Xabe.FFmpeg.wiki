 # Changing video format #

**ConversionHelper** contains few predefinied methods to change video format e.g.:

      string inputVideoPath = Path.Combine("C:\\", "Temp", "input.mp4");
      string outputPathOgv = Path.Combine("C:\\", "Temp", "result.ogv");
      string outputPathTs = Path.Combine("C:\\", "Temp", "result.ts");
      string outputPathWebm = Path.Combine("C:\\", "Temp", "result.webm");

      await ConversionHelper.ToOgv(inputVideoPath, outputPathOgv).Start();
      await ConversionHelper.ToTs(inputVideoPath, outputPathTs).Start();
      await ConversionHelper.ToWebM(inputVideoPath, outputPathWebm).Start();

More conversion types is possible by [Conversion](https://github.com/tomaszzmuda/Xabe.FFmpeg/wiki/Conversion):

      string inputVideoPath = Path.Combine("C:\\", "Temp", "input.mp4");
      string outputPathTs = Path.Combine("C:\\", "Temp", "result.ts");

      await new Conversion()
                .SetInput(inputVideoPath)
                .StreamCopy(Channel.Both)
                .SetBitstreamFilter(Channel.Video, Filter.H264_Mp4ToAnnexB)
                .SetCodec(VideoCodec.MpegTs)
                .SetOutput(outputPathTs).Start();


