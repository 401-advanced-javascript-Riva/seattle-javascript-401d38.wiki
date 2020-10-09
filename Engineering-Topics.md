## What is an event loop?

![Event Loop](https://miro.medium.com/max/700/1*FA9NGxNB6-v1oI2qGEtlRQ.png)

Javascript is a combination of synchronous and asynchronous events. JS is primarily single-threaded meaning that when a page is loaded in the browser, and that page executes certain JS functions, there is usually one thread that is taking care of it all! That is quite slow and not always the most efficient. 

The event queue in the model above has a FIRST IN FIRST OUT MODEL and holds all events in the queue. These events are executed until the queue is empty. The event queue is a todo list for the thread and the loop is the thread checking the list until there is nothing left to do. This cycle repeats and repeats. 

The job of the event loop is to look at the Call Stack and the task queue. If the stack is empty, it looks at the queue and takes the first task/event from the queue and pushes it onto the stack. The event loop will **NOT** run until the stack is clear and only then will the callback function run. 

The event loop guarantees that code can be executed before a callback happens and that a Promise won't execute its callback while other code is running. Why is this handy? This makes knowing the order in which the code will run predictable, so that's a win! 

The event loop plays a special role when it comes to Node.js as it is what allows Node to make non-blocking I/O operations. You might be asking yourself, "What does non-blocking mean?". Fair question. Let's say that we need to read content from a file. Node will immediately start reading the file and does not wait for the other steps in the process to complete before it starts reading. Instead it registers a callback event in its memory, and starts doing other operations. Once the file reading is complete, Node remembers the callback it registered for this operation, so it calls that callback and prints the content of the file. 

This approach is non-blocking, meaning that nothing else is blocking the execution cycle of the program and the server is free to do other operations. The more the time server is free the more incoming requests it can handle. According to Nodejs.org, 

>"Blocking is when the execution of additional JavaScript in the Node.js process must wait until a non-JavaScript operation completes. >This happens because the event loop is unable to continue running JavaScript while a blocking operation is occurring. Blocking methods execute synchronously and non-blocking methods execute asynchronously."

To learn more blocking vs non-blocking, visit [Nodejs.org](https://nodejs.org/en/docs/guides/blocking-vs-non-blocking/)

There is much more to learn about the event loop and the rise of async programming. To learn more, click [here.](https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5)

## How to think like a programmer

After reading this article on [freecodecamp.org](https://www.freecodecamp.org/news/how-to-think-like-a-programmer-lessons-in-problem-solving-d1d8bf1de7d2/), it became clear to me that I often solve problems the wrong way. This article provided me with a clear understanding of how to become a better problem-solver and shone some light on the bad habits I had already formed. This article helps to provide guidance on the steps one can take to break problems down and solve them, the right way. Take a look:

1. Don't write code immediately, take time to really understand the problem at hand.
2. When ready to write code, don't try and solve the problem on the first iteration.
3. Read the problem twice and comment out the steps necessary to solve the problem.
4. Break the problem down into smaller sub problems.
5. Solve each problem one-by-one.
6. When it doubt, start solving the simplest problem first, one that doesn't depend on others being solved first.

**What if you're stuck?**

1. Debug- Go step-by-step through the solution to find out where you went wrong.
2. Reassess - Take a step back and really look at the code and steps that you've taken. 
3. Start anew - Have no fear, press that DELETE button if need be and start from scratch.


