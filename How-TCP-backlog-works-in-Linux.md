When an tcp server puts a socket into LISTEN state using the **listen** syscall, it needs to specify a backlog for that socket. The **backlog** is usually described as the limit for the queue of incoming connections.

The behavior of the backlog argument on TCP sockets changed with Linux 2.2. Now it specifies the queue length for completely established sockets waiting to be accepted, instead of the number of incomplete connection requests. The maximum length of the queue for incomplete sockets can be set using /proc/sys/net/ipv4/tcp_max_syn_backlog. If the backlog argument is greater than the value in /proc/sys/net/core/somaxconn, then it is silently truncated to that value; the default value in this file is 128. In kernels before 2.4.25, this limit was a hard coded value, SOMAXCONN, with the value 128.

Current Linux versions use two distinct queues: a SYN queue with a size specified by a system wide setting and an accept queue with a size specified by the app.

