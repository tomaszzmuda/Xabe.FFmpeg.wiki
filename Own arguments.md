# Own arguments #

It is impossible to wrap all funcionality of FFmpeg in C#. To perform more complex tasks it will be necessary to pass your own arugments directly to FFmpeg.

Simplest conversion, from one extension to another can be obtained in this way:

	string inputFile = Path.Combine(Environment.CurrentDirectory, "Resources", "SampleVideo_360x240_1mb.mkv");
    string outputPath = Path.ChangeExtension(Path.GetTempFileName(), Extensions.Mp4);
    string arguments = $"-i \"{inputFile}\" \"{outputPath}\"";

	bool conversionResult = await new Conversion().Start(arguments);


In result **arguments** variable should look like this (depends on OS and directories):

    -i "C:\Xabe.FFmpeg\Xabe.FFmpeg.Test\bin\Debug\netcoreapp2.0\Resources\SampleVideo_360x240_1mb.mkv" "C:\Temp\tmpA1AA.mp4"

That string will be passed directly to FFmpeg so final command running in console will looks like:

    ffmpeg.exe -i "C:\Xabe.FFmpeg\Xabe.FFmpeg.Test\bin\Debug\netcoreapp2.0\Resources\SampleVideo_360x240_1mb.mkv" "C:\Temp\tmpA1AA.mp4"

