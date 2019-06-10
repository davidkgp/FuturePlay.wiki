# CompletableFuture Understanding
***
### Future vs CompletableFuture

* **Manual Completion**

_Future _ provides _isDone()_ to check if the future has completed or not and _get()_(**blocking**) method to get the result of future. 
> There is no option to forcibly complete the future and prevent it from waiting infinitely

`CompletableFuture justInitialized = new CompletableFuture();`
`try {`
    `justInitialized.get();`
`} catch (ExecutionException e) {`
    `e.printStackTrace();`
`}`
This will be waiting for eternity unless you manually kill the jvm.So CompletableFuture has _complete(Object value)_ method that does the task of manually complete the future.There are multiple variation of complete in the CompletableFuture 



### Shall I use methods with Async suffix or the variant without it
***
There are methods in CompletableFuture with method variation of Aynch. _e.g. thenApply whose variation of asynch is thenApplyAsynch_.
* The methods without async execute their task in the same thread as the previous task.
* The asynch variant always submits the succeeding task to the pool, so each of the tasks can be handled by different thread.
