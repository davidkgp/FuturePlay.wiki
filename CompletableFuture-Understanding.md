# CompletableFuture Understanding
***


### Shall I use methods with Async suffix or the variant without it
***
There are methods in CompletableFuture with method variation of Aynch. _e.g. thenApply whose variation of asynch is thenApplyAsynch_.
* The methods without async execute their task in the same thread as the previous task.
* The asynch variant always submits the succeeding task to the pool, so each of the tasks can be handled by different thread.
