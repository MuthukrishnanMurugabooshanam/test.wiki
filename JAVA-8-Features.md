since Java 1.5, Future class represents a future result of an asynchronous computation. This result will eventually appear in the Future after the processing is complete.

Long running methods are good candidates for asynchronous processing and the Future interface because we can execute other processes while we're waiting for the task encapsulated in the Future to complete.

The method that returns the actual result from the calculation is Future.get(). We can see that this method blocks the execution until the task is complete. 

future.cancel(true);

ref : (https://www.baeldung.com/java-future)