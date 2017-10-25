# Conversions queue #

ConversionQueue provide easy to use interface to queue conversions.
If parallel flag is set to true, Queue will process multiple conversions simultaneously. 
Number of parallel executions is equal number of cores, which give the best performance.
With parallel flag, multithread in IConversion object should be disabled to gain performance.
It is a lot more efficent in conversion small files under few megabytes.

    var queue = new ConversionQueue(parallel: true);
	IConversion conversion = ConversionHelper.ToMp4(Resources.MkvWithAudio, output, multithread: false);
	IConversion conversion = ConversionHelper.ToMp4(Resources.MkvWithAudio, output2, multithread: false);
	queue.Add(conversion);

	await queue.Start();

