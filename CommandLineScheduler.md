# Command-Line Options for Communication

<hr>

 <ol><li>scheduler.backend </li><li>scheduler.threads </li></ol>



 <hr>



<b>--scheduler.backend <em>arg</em></b>

The I/O method used by the event handler. The default (if this option is not specified) is to try all recommended backends. This is platform specific. See libev for further details and the meaning of select, poll and epoll. 




<b>--scheduler.threads <em>arg</em></b>

An integer argument which sets the number of threads to use in the IO scheduler. The default is 1. 


 


