# Welcome to the Change Management Tool wiki!

Here, I would like to talk a little bit more about the application architecture. 

The code follows a _queued state machine and event-driven producer-consumer design patterns_. It is also called queued message handlers, I suppose.

This design pattern, though adds some complexity, is the recommended design pattern for mid to large size applications. It is highly responsive to user interactions and allows for multi-threaded applications.

It consists of 2 while loops which I am trying to shed some lights on. 

The main loop, which is a while loop running every 100ms, includes the state machine consumer. 

[![image.png](https://s31.postimg.cc/5rjg3yil7/image.png)](https://postimg.cc/image/ms2ccmvmf/)

The states are as below: 

[![image.png](https://s31.postimg.cc/x3ep4wxi3/image.png)](https://postimg.cc/image/4drt89thz/)

The second loop is the event-driven producer loop.

[![image.png](https://s31.postimg.cc/mum7z7c23/image.png)](https://postimg.cc/image/x4omyg1xj/)

