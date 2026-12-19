# TCP File Transfer with SDN

A Python client uploads files to a threaded TCP server in 20 KiB blocks. A separate Mininet lab uses the same application to compare two OpenFlow forwarding policies.

[Client](code/client.py) · [Server](code/server.py) · [STEP protocol specification](STEP-Protocol.pdf)

## Try a local upload

The socket example runs without Mininet. Use Python 3 and two terminals in the repository root. The commands below use a dummy ID and a small text file.

**Terminal 1** starts the server on the loopback interface. The client expects port `1379`.

```bash
python3 code/server.py --ip 127.0.0.1
```

**Terminal 2** installs the progress bar dependency and uploads the file.

```bash
python3 -m pip install tqdm
printf 'Local transfer test\n' > sample.txt
python3 code/client.py --server_ip 127.0.0.1 --id 1234567 --file_path sample.txt
```

Look under `file/1234567/` on the server. The client generates a UUID for the filename and keeps the original extension. Compare the saved file with `sample.txt` to verify the transfer.

## How a transfer works

1. The client logs in and receives a session token.
2. A save request supplies the file size and generated key. The server returns a block size and block count.
3. The client dispatches upload workers. The server tracks block indices and assembles the file.
4. The client checks the returned digest against its local copy.

## Network experiment

![Mininet network with one client, one switch and two servers](topology.png)

[networkTopo.py](code/networkTopo.py) creates an Open vSwitch bridge, a remote controller and three hosts. The client uses `10.0.1.5`, and the two servers use `10.0.1.2` and `10.0.1.3`.

| Ryu application | Behaviour in the lab |
| --- | --- |
| [ryu_forward.py](code/ryu_forward.py) | Learns MAC addresses and installs forwarding rules. |
| [ryu_redirect.py](code/ryu_redirect.py) | Demonstrates how controller policy changes which server receives the client's traffic. |

The network experiment requires a Mininet environment with Open vSwitch, Ryu and graphical terminals. The loopback example tests the file transfer independently.

## Known limitations

This coursework prototype uses ID-derived credentials and MD5 checksums. Use disposable test data in an isolated environment.

In a local test, a 20-byte upload completed normally. For a 105,001-byte file, the saved bytes matched the input, but the client was still waiting for responses after 32 seconds. The worker threads share one socket, so check the saved file separately if progress stalls.

[Python sockets](https://docs.python.org/3/library/socket.html) · [Mininet](https://mininet.org/) · [Ryu](https://ryu-sdn.org/)
