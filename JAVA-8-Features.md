

Future :
Future class represents a future result of an asynchronous computation. This result will eventually appear in the Future after the processing is complete.

ref : [ref](https://www.baeldung.com/java-future)

Long running methods are good candidates for asynchronous processing and the Future interface because we can execute other processes while we're waiting for the task encapsulated in the Future to complete.

A Future is used for asynchronous Programming. It provides two methods, isDone() and get(). The methods retrieve the result of the computation when it completes.

The method that returns the actual result from the calculation is Future.get(). We can see that this method blocks the execution until the task is complete. 

future.cancel(true);


Future vs. CompletableFuture [Ref](https://www.callicoder.com/java-8-completablefuture-tutorial)
A CompletableFuture is an extension to Java's Future API which was introduced in Java 8.



A CompltableFuture is used for asynchronous programming. Asynchronous programming means writing non-blocking code. It runs a task on a separate thread than the main application thread and notifies the main thread about its progress, completion or failure.


Limitations of Future
It cannot be manually completed :

Let’s say that you’ve written a function to fetch the latest price of an e-commerce product from a remote API. Since this API call is time-consuming, you’re running it in a separate thread and returning a Future from your function.

Now, let’s say that If the remote API service is down, then you want to complete the Future manually by the last cached price of the product.

Can you do this with Future? No!

You cannot perform further action on a Future’s result without blocking:

Future does not notify you of its completion. It provides a get() method which blocks until the result is available.

You don’t have the ability to attach a callback function to the Future and have it get called automatically when the Future’s result is available.

Multiple Futures cannot be chained together :

Sometimes you need to execute a long-running computation and when the computation is done, you need to send its result to another long-running computation, and so on.

You can not create such asynchronous workflow with Futures.

You can not combine multiple Futures together :

Let’s say that you have 10 different Futures that you want to run in parallel and then run some function after all of them completes. You can’t do this as well with Future.

No Exception Handling :

Future API does not have any exception handling construct.

Whoa! So many limitations right? Well, That’s why we have CompletableFuture. You can achieve all of the above with CompletableFuture.

CompletableFuture implements Future and CompletionStage interfaces and provides a huge set of convenience methods for creating, chaining and combining multiple Futures. It also has a very comprehensive exception handling support.



