# Conversions queue #

ConversionQueue provide easy to use interface to queue conversions.
If parallel flag is set to true, Queue will process multiple conversions simultaneously. 
Number of parallel executions is equal number of cores, which give the best performance.
With parallel flag, multithread in IConversion object should be disabled to gain performance.
It is a lot more efficent in conversion small files under few megabytes.

    var queue = new ConversionQueue(parallel: false);
	IConversion conversion = ConversionHelper.ToMp4(Resources.MkvWithAudio, output, multithread: false);
	IConversion conversion2 = ConversionHelper.ToMp4(Resources.MkvWithAudio, output2, multithread: false);
	queue.Add(conversion);
	queue.Add(conversion2);

	queue.Start();

## Events ##

OnException:

	queue.OnException += (number, count, conversion) =>
	{
		System.Console.Out.WriteLine($"Exception when converting file {number}/{count}");
	};


OnConverted:

	queue.OnConverted += (number, count, conversion) =>
	{
		System.Console.Out.WriteLine($"File {number}/{count} converted into {conversion.OutputFilePath}");
	};