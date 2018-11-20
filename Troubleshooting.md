<h3 >Usage of OpenJDK</h3>
  	
The usage of OpenJDK instead of Oracle's JDK is basically possible.
However, it can be necessary to install OpenJFX explicitly.
Since Version 4.0.0 of the tool no additional steps are necessary to use Kieker Trace Diagnosis with OpenJDK.

<h3>Unable to create file logs/Kieker Trace Diagnosis.log</h3>
  			If this error message appears during the start, it is very likely that <i>Kieker Trace Diagnosis</i> does not have write permissions in the current working directory.
  			In this case the application can not write any log files, but can be used as usual.

<h3>OutOfMemoryError</h3>
			If an <i>OutOfMemoryError</i> is raised while using the tool, the monitoring logs are to big to be loaded by <i>Kieker Trace Diagnosis</i>.
			In this case the parameter <i>-Xmx</i> in the start script should be set to a higher value.