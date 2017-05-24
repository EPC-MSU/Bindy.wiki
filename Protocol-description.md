## Overview

Each Bindy connection is a sequence of messages over a TCP connection.
A connection is established through a two-way handshake. First, a party that initiates the connection (called "A" on the diagram) sends fixed size unencrypted username identifier and an IV. Upon receiving this data a party that receives the connection (called "B" on the diagram) generates session key, encrypts it with user secret key and replies with the standard "set session key" encrypted message packet. Upon receiving this "set session key" packet "A" should decrypt it, and reply with "link information" message packet encrypted with session key. Upon receiving this "link information" packet "B" should decrypt it and reply with "link information" message packet encrypted with session key. After this connection is considered established. Both parties continue to use session key to encrypt messages. Both "A" and "B" may send a message into an established channel at any time. A message may or may not trigger one or many response messages.
![image](https://cloud.githubusercontent.com/assets/7059193/4386587/e07cca1e-43d1-11e4-8785-ae6e1dc93f75.png)
Each message consists of the message header packet and message body packet, sent one after the other. Every packet is encrypted and authenticated with AES. Their structure is as follows:
Message header, fixed size: encrypted header data + MAC (8 + 16 bytes).
Message body, variable size: encrypted message + MAC (length defined in message header + 16 bytes).
IV for the message header is taken from the last 16 bytes of the last packet, IV for the message body is taked from the last 16 bytes of the encrypted message header.
![image](https://cloud.githubusercontent.com/assets/7059193/3246979/344cad84-f180-11e3-988c-842081e53057.png)
![image](https://cloud.githubusercontent.com/assets/7059193/3246978/344a776c-f180-11e3-83c1-49ee92180f6b.png)

Each Bindy class instance keeps a configurable number of connections to its peers. The link information data is saved in settings file. Other than known peers the client sends and listens to the local-area network broadcasts and optionally may perform a heuristical search for addresses in IPv4 space to discover peers.

## Administration API
Bindy remote administration API is build around concept of std::future/std::promise pair. The important point is that this concept enables transfer of a value between two tasks(executing in different threads) without explicit use of a lock(and even makes blocking waiting optional and user-configurable). 
std::promise is used by the "producer/writer" of the asynchronous operation.
std::future is used by the "consumer/reader" of the asynchronous operation.
The reason it is separated into these two separate "interfaces" is to hide the "write/set" functionality from the "consumer/reader". A thread with access to the std::future object can wait(via ::wait() method which effectively equivalent to waiting on locked mutex) for the result to be set, whilst another thread that has access to the corresponding std::promise object can call ::set_value() to store the value and make the future ready(equivalent to the mutex unlocking).

Each function, which serves as an entry point for remote administration API, performs three tasks:
1. Validates user input arguments(e.g. user name length);
2. Performs supplied data serialization to wire format;
3. Sets callbacks for success and failure replies;

## Message types
Each message participating in request-reply sequence MUST contain special 16 byte long UUID block which enables correlation between request and response to be handled correctly.
Blue blocks indicate meta package information, green stands for actual message payload, grey — currently reserved and unused. 
### PacketInitRequest
This message should be used to pass some vital information about client instance to the server. Currently the payload is empty.
### PacketInitReply
This message is the reply to PacketInitRequest message and should provide some vital information about server instance to the new client. Currently the payload is empty.
### PacketData
This package type indicates raw binary data transmitted through Bindy infrastructure by the host application. It's meaningless from the Bindy point of view and the payload is not interpreted by remote Bindy instance in any way – it's directly passed to user supplied callback.
### PacketLinkInfo
This message carries information about p2p relations of remote Bindy instance. Currently contains no payload.
### PacketAckSuccess
This message indicates some kind of failure during remote call execution and can only be used in the reply. Payload consists of utf8-encoded error message string of arbitrary length.
### PacketAckFailure
This message indicates some kind of failure during remote call execution and can only be used in the reply. Actual payload depends on request type.
### PacketTermRequest
When received by Bindy instances, this message triggers connection termination to the sender(may not be immediate, but Bindy MUST NOT process any messages after this).
### PacketTermReply
This message is used as an acknowledgement that the remote instance won't accept new messages originating from local Bindy instance any more. Currently not used.
### PacketAddUser
This message triggers user creation on remote Bindy instance.

Request payload contains:
* Name for the new user(utf8-encoded string up to 128 bytes long);
* 16 bytes long AES-128 key;

![request](https://cloud.githubusercontent.com/assets/3274505/26349916/1c9f1484-3fba-11e7-9df1-57b4feae1480.png)

Reply payload contains:
* 16 bytes long UUID for the newly created user on remote Bindy instance;

![response](https://cloud.githubusercontent.com/assets/3274505/26349925/2010bfd2-3fba-11e7-9346-21089142507e.png)

### PacketDelUser
This message triggers user removal on remote Bindy instance.

Request payload contains:
* UUID of the user to be deleted on remote Bindy instance;

![image](https://cloud.githubusercontent.com/assets/3274505/26349927/244ba968-3fba-11e7-9afa-741df06c8140.png)

Reply contains no payload and serves merely as a confirmation.

![image](https://cloud.githubusercontent.com/assets/3274505/26349930/261b4d48-3fba-11e7-8876-bb660ec0e142.png)

### PacketChangeKey
This message triggers key replacement for specified user on remote Bindy instance.

Request payload contains:
* User UUID on remote Bindy host;
* New 16 bytes long AES-128 key;

![image](https://cloud.githubusercontent.com/assets/3274505/26349932/280ea3a2-3fba-11e7-9e50-7bef868eadb9.png)

Reply contains no payload and serves merely as a confirmation.

![image](https://cloud.githubusercontent.com/assets/3274505/26349936/29c7ab76-3fba-11e7-97f7-c5c5afcb3e4b.png)

### PacketSetMaster
This message triggers master user change to specified user;

Request payload contains:
* User UUID to be deleted on remote Bindy host;

![image](https://cloud.githubusercontent.com/assets/3274505/26349943/2c7b32fc-3fba-11e7-8187-c19620498f31.png)

Reply contains no payload and serves merely as a confirmation.

![image](https://cloud.githubusercontent.com/assets/3274505/26349947/2e562b4a-3fba-11e7-93f8-4026018db36b.png)