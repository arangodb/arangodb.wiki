# Command-Line Options for Communication

<a name="1CommandLineSchedulerThreads"></a>
 <hr>

<tt>&lt;b>--scheduler.threads <em>arg</em></b></tt><hr>

 An integer argument which sets the number of threads to use in the IO scheduler. The default is 1. 




<a name="1CommandLineSchedulerBackend"></a>
 <hr>

<tt>&lt;b>--scheduler.backend <em>arg</em></b></tt><hr>

 The I/O method used by the event handler. The default (if this option is not specified) is to try all recommended backends. This is platform specific. See libev for further details and the meaning of select, poll and epoll. 




<a name="1CommandLineSchedulerShowIoBackends"></a>
 <hr>

<tt>&lt;b>--show-io-backends</b></tt><hr>

 If this option is specified, then the server will list available backends and exit. This option is useful only when used in conjunction with the option scheduler.backend. An integer is returned (which is platform dependent) which indicates available backends on your platform. See libev for further details and for the meaning of the integer returned. This describes the allowed integers for <tt>scheduler.backend</tt>, see <a href="CommandLineScheduler">here</a> for details. 


