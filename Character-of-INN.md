## Disclaimer
The code shown here is pseudocode in C. It is just written for better understanding the INN software internals.

## How INN handles multiple simultaneous incoming connections.

As a typical unix-daemon, INN will fork a seperate child process for every
incoming connection, thus, handling every connection using a seperate
process.


```C
for(;;) {
	clientFd = accept(serverFd);
	
	pid = fork();
	if(pid>=0) {
		/* We are in the server process. */
		close(clientFd);
		continue;
	}
	/* Client Process. */
	close(serverFd);
	break;
}

/* ... handle client ... */
```

Because every client is handled by a seperate process, INN is (internally)
inherently singlethreaded, and uses a lot of tricks, that would come at a
prohibitive cost in multithreaded applications. These tricks include static
and/or global variables, extensive per-connection cacheing as well as frequent
mmap- and munmap-calls.

## INN uses MMAP for IO.

INN can use mmap to access files related to the article-storage.
Every article-storage method, and every most overview-storage-methods can be
configured to use `mmap()` to read and write to the filesystem.


