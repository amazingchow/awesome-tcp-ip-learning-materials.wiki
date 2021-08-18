### Install the tcpdump (Ubuntu for example)

```shell
$ sudo apt-get update
$ sudo apt-get install -y tcpdump
```

### Install the tcpdump (MacOS)

```shell
$ sudo port install tcpdump
```

### Before the tcpdump, just write server/client code for testing

tcp_svr.py
```python
# -*- coding: utf-8 -*-
import socket
from time import gmtime, strftime


if __name__ == "__main__":
    HOST = "127.0.0.1"
    PORT = 18989

    svr_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    svr_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    svr_socket.bind((HOST, PORT))
    svr_socket.listen(5)

    while 1:
        print("Waiting for client connection ...")
        conn, addr = svr_socket.accept()
        conn.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
        print("Connected by", addr)
        with conn:
            while 1:
                try:
                    data = conn.recv(512)
                except ConnectionResetError as e:
                    print("Client connection closed")
                    break
                if len(data) == 0:
                    while conn.recv(512):
                        pass
                    conn.shutdown(socket.SHUT_RDWR)
                    conn.close()
                    break 
                else:
                    print("Recv:", data.decode("utf-8"))
                    conn.sendall("{}".format(strftime("%Y-%m-%d %H:%M:%S", gmtime())).encode("utf-8"))
```

tcp_cli.py
```python
# -*- coding: utf-8 -*-
import faker
__Faker = faker.Faker()
import socket
import time


if __name__ == "__main__":
    HOST = "127.0.0.1"
    PORT = 18989

    cli_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    cli_socket.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
    
    while 1:
        try:
            cli_socket.connect((HOST, PORT))
            print("Connected to {}:{}".format(HOST, PORT))
            break
        except ConnectionRefusedError as e:
            print("Server refused connection, retrying ...")
            time.sleep(1)
            continue
    
    send_cnt = 0
    while 1:
        if send_cnt == 300:
            break
        try:
            msg = "Hello, my name is {}, what time is it now?".format(__Faker.name())
            cli_socket.sendall(msg.encode("utf-8"))
        except ConnectionResetError as e:
            print("Server connection closed")
            break
        data = cli_socket.recv(512)
        print("Recv:", data.decode("utf-8"))
        time.sleep(2)
        send_cnt += 1

    cli_socket.shutdown(socket.SHUT_RDWR)
    cli_socket.close()
```