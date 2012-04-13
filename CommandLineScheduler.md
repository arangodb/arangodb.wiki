# Command-Line Options for Communication

<hr>

 <ol><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerThreads">scheduler.threads</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerBackend">scheduler.backend</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerShowIoBackends">show-io-backends</a> </li></ol>



 <hr>



<a name="1CommandLineSchedulerThreads"></a>


<b>--scheduler.threads <em>arg</em></b>

An integer argument which sets the number of threads to use in the IO scheduler. The default is 1. 


 <hr>



<a name="1CommandLineSchedulerBackend"></a>


<b>--scheduler.backend <em>arg</em></b>

The I/O method used by the event handler. The default (if this option is not specified) is to try all recommended backends. This is platform specific. See libev for further details and the meaning of select, poll and epoll. 


 <hr>



<a name="1CommandLineSchedulerShowIoBackends"></a>


<b>--show-io-backends</b>

If this option is specified, then the server will list available backends and exit. This option is useful only when used in conjunction with the option scheduler.backend. An integer is returned (which is platform dependent) which indicates available backends on your platform. See libev for further details and for the meaning of the integer returned. This describes the allowed integers for <tt>scheduler.backend</tt>, see <a href="CommandLineScheduler">here</a> for details. 


