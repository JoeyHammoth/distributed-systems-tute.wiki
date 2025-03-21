# Lecture 5

## Recap
Multithreaded server to serve multiple clients concurrently. Many clients can make request from the server and the server can serve all the requests. Note that TCP for connection-oriented communication is more reliable and enable managed flow control. UDP is for connection-less communication and flow control is managed by the programmer. Server offers service to client. Client makes the request. 

## Concurrency 
OS supports concurrency. 

## Middleware
Middleware is a layer of a software system between applications and OS powering the nodes of a distributed system. The OS facilitates the encapsulation and protection of resources inside servers. It also facilitates the invocation of mechanisms required to access those resources including concurrent access/processing. 

## Network OS (NOS)
DOS is difficult to maintain and is not extensible for large networks. NOS is widely used. NOS is easily extensible and maintainable. NOS provides a degree of autonomy of machines even in closely knit organizations. A combination of NOS and middleware is popular and provides a balance between autonomy and transparency. 

## Building a DS
DOS or NOS are not enough to build a DS. NOS is a good starting point but we need an additional layer gluing everything together. NOS + middleware (for transparency, binding to the server and connects to it). On top of the middleware, you can create applications. 

## Summary
Middleware is the high level features for DS (management, comm, app specific), uniform layer where to build DS Services and runtime env for apps. OS is the low/med level or core features. It manages the processes/threads, local hardware (CPU, disks, memory), security (users, groups, domain, Access control lists(ACL)) and basic networking. 

## Multithreading 
- OS Level utilizes multitasking where multiple apps are running at once.
- Application level utilizes multithreading where multiple operations are performed at the same time within an application.
Round robin is utilizing the illusion of concurrency where time is allocated for each client. In modern systems, multiple apps run concurrently, meaning that there are multiple processes on a computer. 

## Program Structure
In a single threaded program, there is a start and end, where the thread refers to the flow of control and the thread is moving from top to bottom. For threaded applications, they perform many tasks at once, meaning that there are multiple threads within a single process. For a multithreaded application, there is a main thread and many thread children and threads may switch or exchange data/results. 

## Single and Multithreaded Processes 
Threads are light weight processes within a process. 

