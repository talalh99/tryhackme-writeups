# Packets & Frames

**Path:** Pre Security (SEC0)
**Status:** Completed
**Date completed:** Dec 12, 2026

## 1. Objective
Understand how data is broken into packets and frames to travel across a network, and how TCP manages a connection from start to finish.

## 2. Tools used
- TryHackMe in-browser lab environment
- Interactive TCP conversation game (Alice & Bob)

## 3. Commands / steps taken
- Learned the difference between packets (Network layer, IP addressing, routed between networks) and frames (Data Link layer, MAC addressing, delivered on the local network).
- Task 2 was an interactive game simulating a TCP conversation between two people, where I had to pick the correct flag at each step:
  - **SYN** — "Can you hear me Bob?" — client starts the connection.
  - **SYN/ACK** — "Yes, I can hear you!" — server acknowledges and responds.
  - **ACK** — "Okay great" — client confirms; the three-way handshake is complete and the connection is established.
  - **DATA / ACK** — data is sent ("Cheesecake is on sale!") and the receiver acknowledges it ("I hear ya!"). I picked wrong once here (Incorrect Answer) before getting it right.
  - **FIN/ACK** — "I'm all done" — closing the connection cleanly.
- Finished the game and got the flag: `THM{TCP_CHATTER}`.

- Task 4 covered UDP/IP, then Task 5 (Ports 101 practical): ports are where data is exchanged — like a harbour, only compatible ships can dock. Ports are numbered 0–65535, with common ports 0–1024 assigned to standard protocols (e.g. FTP on 21, web on 80), so every application knows where to send/receive.
- Connected to a port myself with netcat: `nc 8.8.8.8 1234` — connection received, flag: `THM{YOU_CONNECTED_TO_A_PORT}`.

## 4. Key takeaway
I better understand how TCP actually talks now. It's not just sending data — it's a structured conversation: SYN to start, SYN/ACK to answer, ACK to confirm, then data with acknowledgements so nothing gets lost, and FIN to close properly. Seeing it as a back-and-forth chat made the three-way handshake click, and packets vs frames makes sense too: packets get data between networks, frames deliver it locally.

## Screenshots
![SYN](images/tcp-01-syn.png)
![SYN/ACK](images/tcp-02-synack.png)
![ACK](images/tcp-03-ack.png)
![DATA](images/tcp-04-data.png)
![Incorrect answer](images/tcp-05-incorrect.png)
![FIN/ACK](images/tcp-06-finack.png)
![Flag](images/tcp-07-flag.png)

![Ports 101 task](images/ports-01-task.png)
![netcat connect](images/ports-02-nc.png)
![Port flag](images/ports-03-flag.png)
