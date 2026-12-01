# CS 168 Spring 2025 · Project 1: Traceroute

本地说明按课程原文整理。从仓库根目录进入 [starter 目录](starter/)，作业代码在 [traceroute.py](starter/traceroute.py)。[官方 Project 1](https://sp25.cs168.io/proj1/)

## 学习路线

1. [Setup](#setup) 
2. [Traceroute Guide](#guide) 
3. [Project 1A · Basic Traceroute](#proj1a)
   - [Stage 1 · Run Traceroute Manually](#proj1a-stage-1-run-traceroute-manually)
   - [Stage 2 · Parsing Packets](#proj1a-stage-2-parsing-packets)
   - [Stage 3 · Basic Traceroute](#proj1a-stage-3-basic-traceroute)
4. [Project 1B · Traceroute Error Handling](#proj1b)
   - [B1 · Avoiding Unnecessary Timeouts](#proj1b-avoiding-unnecessary-timeouts)
   - [B2–B8 · Handling Invalid Packets](#proj1b-handling-invalid-packets)
   - [B9–B12 · Packet Loss and Missing Packets](#proj1b-packet-loss-and-missing-packets)
   - [B13–B15 · Duplicate Packets](#proj1b-duplicate-packets)
   - [B16 · Response from Wrong Traceroute](#proj1b-response-from-wrong-traceroute)

<a id="setup"></a>

## Project 1: Setup

<a id="setup-operating-system-installation"></a>

### Operating System Installation

This project has been tested to work on Linux and Mac.

If you’re on Windows, we recommend using WSL.

<a id="setup-python-installation"></a>

### Python Installation

This project has been tested to work on Python 3.11. (It probably works on newer versions of Python as well, but use at your own risk.)

If you run `python3 --version` or `python --version` in your terminal and you see output of the form `Python 3.11.*`, you’re all set.

<a id="setup-starter-code"></a>

### Starter Code

[Open the starter code in this checkout.](starter/)

From the root of this repository, enter `projects/project1/starter`. Run the Python commands below from that directory.

To check that your setup works, in your terminal, run:

```
sudo python3 traceroute.py cmu.edu
```

If you see something like this, everything should be set up correctly:

```
traceroute to cmu.edu (128.2.42.10)
 1: *
 2: *
 3: *
(some lines omitted...)
26: *
27: *
28: *
29: *
30: *
```

You should only edit `traceroute.py`. There are comments clearly indicating the places where you should fill in code.

Guidelines:

- Don’t modify any other files.
- Don’t add any new files.
- Don’t add any imports.
- Don’t edit any code outside the sections indicated by the comments.
- Don’t add any hard-coded global variables.
- Adding helper methods is fine (and encouraged).
- In general, if we haven’t told you to use something, you probably don’t need it. Our goal is not to trick you!

<a id="setup-new-spec"></a>

### New Spec

Note: This spec has been rewritten for Fall 2024 to be clearer and provide a few extra hints. It may contain bugs.

[If you would like to work off the previous version of the spec, you can find it here.](https://github.com/berkeley-cs168/cs168-sp24-traceroute-student)

Spec changelog:

- [Aug 29] [Guide](#guide-33-icmp-header-fields): ICMP checksum is 16 bits, not 8 bits.
- [Sep 2] [Guide](#guide-33-icmp-header-fields): The ICMP payload contains a copy of the header of the original packet (UDP-over-IPv4) that triggered the error. It does not contain a copy of the payload of the original UDP-over-IPv4 packet.
- [Sep 2] [Guide](#guide-suggested-reference-materials): Added suggested reference materials.
- [Sep 2] [Test B7, Irrelevant UDP Response](#proj1b-test-b7-irrelevant-udp-response): The “Port Unreachable” message is ICMP-over-IP. It is not UDP-over-IP.
- [Sep 4] [Stage 1, Manual Traceroute](#proj1a-stage-1-run-traceroute-manually): As seen in the starter code, there’s a range of destination port numbers you can use, not just a single one.
- [Sep 4] [Test B16, Irrelevant TTL Response](#proj1b-test-b16-irrelevant-ttl-response): Clarified what the previous traceroute probe was doing.
- [Sep 4] [Stage 1, Manual Traceroute](#proj1a-testing-and-debugging-1): Clarified some weird router behavior with endianness.
- [Sep 19] [Test B13, Duplicate Responses](#proj1b-tips-1): Added some tips.

<a id="guide"></a>

## Traceroute Guide

This guide contains all the knowledge you need to complete Project 1A and Project 1B.

This guide doesn’t depend on any previous lectures, though Lectures 1–4 (introduction lectures) may be helpful.

[Here is a slideshow version of this guide.](https://docs.google.com/presentation/d/1Ti4oUP0di9LXrlz3KTlMEYEwhhldMAEst8HqyRZlsq8)

<a id="guide-1-networking-background"></a>

### 1. Networking Background

<a id="guide-11-protocols"></a>

#### 1.1. Protocols

In this class, much of our focus will be on **protocols** that specify how machines exchange in communication. What is the format of the messages they exchange, and how do they respond to those messages?

Everybody using the protocol needs to agree on how the data is formatted, and what they should do in response to different messages.

As an analogy, consider a protocol for asking a question in class. First, you should raise your hand. You should wait for the teacher to call on you before you say your question. If the teacher doesn’t call on you, you could say “Excuse me!” to get their attention.

Here’s an example of a protocol. Alice and Bob both say hello, then Alice requests a file, and Bob replies with the file. To define this protocol, we need to define syntax (e.g. how to write “give me this file” in 1s and 0s), and semantics (e.g. Alice must receive a hello from Bob before requesting a file).

Different protocols are designed for different needs. For example, if Alice needs to get the file as quickly as possible, we might design a protocol without the initial hello messages.

Designing a good protocol can be harder than it seems! We might also need to account for edge cases, bugs, and malicious behavior. For example, what if Alice requests a file, and Bob replies with hello? How should Alice respond?

<a id="guide-12-building-the-internet"></a>

#### 1.2. Building the Internet

To design the Internet, let’s think about the postal system as an analogy. How do we design the postal system?

**Building block 1**: We need some physical technology to move data across space. It could be a mailman walking, a mail truck, an airplane, the Pony Express, carrier pigeons, etc.

Similarly, in the Internet, we need some physical technology to move bits across space. It could be voltages on an electrical wire, light signals on an optical fiber, wireless radio waves, etc.

**Building block 2**: Using our physical technology, we can create links to connect everybody in the local town.

Similarly, in the Internet, we can use our physical technology to link up everybody in a local area.

![Lan](assets/01-lan.png)

**Building block 3**: What if we wanted to connect houses in different towns? We could create direct links between every pair of houses, but this is expensive.

![Mesh](assets/02-mesh.png)

Instead, we could introduce a post office in each town. Now, we just need a single cross-town link to connect the two post offices.

![Router](assets/03-router.png)

If I’m in Oakland, and I want to send mail to you in Berkeley: I send my letter to the Oakland post office. The Oakland post office forwards the letter to the Berkeley post office. Finally, the Berkeley post office forwards the letter to you.

With enough post offices, we can connect all the towns in the world!

<a id="guide-13-properties-of-the-internet"></a>

#### 1.3. Properties of the Internet

Notice that our design decomposed the system into layers of abstraction. Each layer relies on services from the layer below. Each layer then provides its services to the layer above.

**Layer 1 (Physical)** moves bits across space.

**Layer 2 (Link)** creates links in a local network. Layer 2 relies on the technology we built at Layer 1.

**Layer 3 (Internet)** connects up local networks to form the Internet. Layer 3 relies on the local networks we built at Layer 2.

The Internet is often called a **“network of networks.”** Each operator runs its own local network (think of it like a small town). Then, the local networks connect to each other to form the Internet.

![Network of networks](assets/04-network-of-networks.png)

There are two types of machines on the Internet:

**End hosts** are the machines actually talking to each other (e.g. your laptop, your phone, Google’s web server). In the analogy, these are the houses. We usually draw end hosts as circles.

**Routers** (also known as switches) are the machines that receive messages and forward them toward their destination. In the analogy, these are the post offices. We usually draw routers as squares.

In our model, a link connects two machines. However, the source and destination are not necessarily directly connected with a link.

Instead, a message can take multiple **hops** to reach the destination. When a router receives a message, it must **forward** the message closer to its final destination.

![Path through network](assets/05-path-through-network.png)

For now, we won’t discuss how the routers figure out where to forward the messages. Though, do note that if you send a bunch of messages to the same destination, they’re not all guaranteed to take the same path.

The Internet only offers **best-effort** service. This means that messages could get lost, reordered, corrupted, etc. The network will try its best to deliver your message, but there are no guarantees.

If we want something better than best-effort, we’ll have to build more layers.

<a id="guide-14-higher-layers"></a>

#### 1.4. Higher Layers

**Layer 4 (Transport)** adds extra features (e.g. re-sending lost messages) to guarantee reliable delivery. Layer 4 also provides a feature called ports (discussed further below). Layer 4 relies on the best-effort global delivery that we built at Layer 3.

**Layer 7 (Application)** is where we build actual programs that use the Internet. It relies on the features (reliability, ports) we built at Layer 4.

![Layers](assets/06-layers.png)

In this project, our main focus will be at Layer 3 (Internet) and Layer 4 (Transport).

<a id="guide-15-headers"></a>

#### 1.5. Headers

Suppose A wants to send a message to B.

A takes the bits of the message and transmits them to the next router along the path. The router has no idea what to do with these packets!

![No headers](assets/07-no-headers.png)

When we send a message, we need to include some metadata, so that the intermediate routers and the recipient know what to do with the bits they receive.

In the postal analogy: We have to put the letter in an envelope. The envelope describes what to do with the letter.

The main unit of data on the Internet is a **packet**. A packet contains a **header** with metadata about the message, followed by a **payload** containing the message itself.

![Header](assets/08-header.png)

What metadata goes in the header?

We have to include the destination address, so that the packet can be delivered to the correct recipient.

We often also include the source address, in case the recipient wants to send replies back.

For this project, we won’t discuss where these addresses come from. We’ll magically assume that all machines have unique IP addresses, which are written as four numbers separated by dots (e.g. 3.3.3.3).

Machines also have human-readable names like `www.berkeley.edu`, and you might see them in the project sometimes. For this project, we won’t discuss where these names come from. We’ll magically assume that everyone can convert between names and addresses as needed (check out DNS if you want a preview).

<a id="guide-16-multiple-headers"></a>

#### 1.6. Multiple Headers

Let’s go back to the postal analogy briefly. Suppose the boss of Company A wants to write a letter to the boss of Company B. How does the message get sent?

![Multiheader1](assets/09-multiheader1.png)

Company A’s boss folds the letter and hands it to their secretary. Then, the secretary puts the letter in an envelope with Company B’s boss’s full name.

![Multiheader2](assets/10-multiheader2.png)

The secretary passes this letter to the mailroom. The postal worker puts the letter in a box with Company B’s street address on it, and puts the package in a delivery truck.

![Multiheader3](assets/11-multiheader3.png)

At this point, the letter itself is wrapped in multiple layers of identifying information (envelope, box). The delivery company sends the letter to Company B (possibly across several trucks, planes, mailmen, etc.).

![Multiheader4](assets/12-multiheader4.png)

When the letter reaches Company B, the mailroom removes the box and passes the envelope to the secretary.

![Multiheader5](assets/13-multiheader5.png)

Then, the secretary sees the boss’s name on the envelope, removes the envelope, and passes the letter up to the Company B boss.

![Multiheader6](assets/14-multiheader6.png)

Notice that as we moved to lower abstraction layers, we wrapped more headers around the data. Then, as we moved to higher abstraction layers, we peeled layers off the data.

![Wrapping unwrapping](assets/15-wrapping-unwrapping.png)

Each layer only has to understand its own header, and is “communicating” (in some sense) with its peers at the same layer. When Secretary A writes the name on the envelope, that’s meant for Secretary B to read (not the mailmen, or the boss).

More formally, on the Internet, peers at the same layer communicate by establishing a protocol at that layer. The protocol only makes sense to entities at that specific layer.

![Layer peers](assets/16-layer-peers.png)

In this project, our main focus will be the Layer 3 (Internet) and Layer 4 (Transport) headers.

This means that our packets will have an outer, lower-layer header (e.g. Layer 3), and an inner, higher-layer header (e.g. Layer 4).

<a id="guide-17-demultiplexing"></a>

#### 1.7. Demultiplexing

As long as the sender and recipient both agree on the stack of protocols being used, they can choose whatever stack of protocols they want (generally one per layer).

When the recipient gets the packet, it must unwrap the headers, passing the packet up through higher-layer protocols.

![Demultiplex](assets/17-demultiplex.png)

How did IP know to pass the packet to the TCP code, not the UDP code?

How did TCP know to pass the packet to the HTTP code, not the SMTP code?

To solve this problem, we will add an additional header field for **demultiplexing**. This header field tells us what the next higher-layer protocol is. In other words, it tells us what protocol we should use to parse the remaining payload, after we strip away our layer’s header.

![Layer3 demultiplex](assets/18-layer3-demultiplex.png)

<a id="guide-18-demultiplexing-with-ports"></a>

#### 1.8. Demultiplexing with Ports

Demultiplexing also works at Layer 4.

Each running application on your computer is associated with a **port number**.

When the Layer 4 protocol receives a packet, it uses the port number to pass the packet to the corresponding application.

![Layer4 demultiplex](assets/19-layer4-demultiplex.png)

In the postal analogy: Imagine if you and your housemate both have the street address. If someone sends a letter to your house, is it for you or your housemate? We can distinguish by assigning room numbers to each housemate.

Note that demultiplexing can work at both Layer 3 and Layer 4. In the outer Layer 3 header, we write which Layer 4 protocol is up next. Then, in the inner Layer 4 header, we write which application is up next.

![Demultiplex headers](assets/20-demultiplex-headers.png)

Note that if two applications are exchanging messages back-and-forth, both applications have a port number.

![Ports](assets/21-ports.png)

Recall that Layer 4 can be used to implement different features, such as demultiplexing and reliability. Different protocols offer different features.

In this project, we’ll use **UDP** (User Datagram Protocol) as our Layer 4 protocol. UDP offers demultiplexing with ports, but it does not offer reliability.

Disclaimer: In networking, there are two different things, both called “ports.” We just saw *logical ports*, which are numbers used to identify applications in software. There’s a naming conflict with *physical ports*, which are the holes you plug a cable into. In this project, we’ll mainly deal with logical ports (and will clarify if it’s unclear).

<a id="guide-2-introducing-traceroute"></a>

### 2. Introducing Traceroute

<a id="guide-21-time-to-live-ttl"></a>

#### 2.1. Time-to-Live (TTL)

Routers on the Internet can be buggy.

![Topology: Your Computer to 1.1.1.1 to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 to 3.3.3.3, creating a loop between 3.3.3.3. Destination (5.5.5.5) never reachable.](assets/routing-loop.svg)

Suppose you want to send packets to 5.5.5.5.

You forward the packet to 2.2.2.2.

Then, 2.2.2.2 decides to forward the packet to 3.3.3.3.

Now, imagine 3.3.3.3 and 4.4.4.4 are buggy routers. 3.3.3.3 sends the packet to 4.4.4.4, which sends the packet back to 3.3.3.3, which sends the packet back to 4.4.4.4, and so on. Our packet is trapped in an infinite loop!

It would be a waste of resources if 3.3.3.3 and 4.4.4.4 kept forwarding the same packet forever.

To solve this problem, we’ll add an extra header in the Layer 3 (IP) header, called the **time-to-live (TTL)**. The TTL imposes a maximum number of hops that a packet can take before it expires.

When a router receives a packet, it first decrements the TTL (modifying the header) before forwarding the packet.

If you receive a packet with a TTL of 1, you’ll modify the header and reach a TTL of 0. This means that the packet has expired, so you should drop the packet (ignore it and don’t forward it).

When a router receives an expired packet, it should also send an error message back to the original sender, so that the sender knows that their packet was dropped.

<a id="guide-22-exploiting-ttl"></a>

#### 2.2. Exploiting TTL

Normally, if you send a packet and receive a response packet, you don’t know what path the packets used to travel through the network. In other words, you can’t figure out which intermediate routers forwarded your packet. None of the header fields tell you about the path the packet used.

Can you think of a way to exploit the TTL field to discover the routers along the path between you and a specific destination?

*Manul zone. You may stare at the manul while you think about the question. The manul requests that you don’t scroll to see the answer until you’ve given it some deep thought.*

[Picture of a manul.](https://commons.wikimedia.org/wiki/File:Otocolobus_manul_by_Henry_S%C3%B6derlund.jpg)

*End of the manul zone.*

The key realization is: If we set the TTL low enough, the packet will expire before reaching the destination. When the packet expires, the router will send you an error message. The error message header will say: “From router, to you.” This allows you to discover a router along the path to the destination!

The **traceroute** utility tries to discover all the routers along the path between you and a specified destination, by sending packets with successively higher TTLs.

At a high level, traceroute works like this:

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 to 5.5.5.5 (Destination)](assets/single-path-longer.svg)

Send a packet to the destination, with TTL 1. This will reach the first router and expire there. The first router (1.1.1.1) will send you an error message, which lets you discover the first router.

Send a packet to the destination, with TTL 2. This will reach the second router and expire there. The second router (2.2.2.2) will send you an error message, which lets you discover the second router.

Send a packet to the destination, with TTL 3. This will reach the third router (3.3.3.3) and expire there. The third router will send you an error message, which lets you discover the third router.

Notice that every packet you send is intended for the specified destination. You’re never sending packets intended for intermediate routers (since the whole point of traceroute is, you don’t know who those routers are).

The packets we send are UDP-over-IP packets. By contrast, the routers’ error messages are ICMP-over-IP packets. The ICMP protocol has a different header structure, which allows the router to encode the specific type of error in the header (in this case, the error is “TTL Exceeded”).

Note: In real life, not all routers are guaranteed to send back an error message. Traceroute just needs to print out all the routers it discovers (even if some of the routers on the path were not discovered).

<a id="guide-23-repeated-probing"></a>

#### 2.3: Repeated Probing

There are two small problems with our traceroute design so far.

1. The Internet is best-effort, and the Layer 4 protocol we chose (UDP) doesn’t provide reliability. This means that the packets we’re sending could get dropped, and the reply packets from routers could also get lost.
2. What if there are multiple paths between you and the specific destination? There might be two routers that are both 3 hops away from you. Ideally, we’d like to discover the routers along all the paths.

![Two Path Topology: Your Computer to 1.1.1.1 to 2.2.2.2 to 3.3.3.3 to 6.6.6.6 to 7.7.7.7 (Destination), and Your Computer to 1.1.1.1 to 4.4.4.4 to 5.5.5.5 to 6.6.6.6 to 7.7.7.7 (Destination)](assets/multi-path.svg)

To solve both of these problems, instead of sending just one packet for each TTL, we will send multiple packets for each TTL.

By the way, each packet we send during traceroute is sometimes called a **probe**. Sending multiple probes helps mitigate both problems!

1. Probes and responses can still get dropped, but we’re now sending multiple probes, so we’ve increased the chance of at least one probe/response being successful.
2. If we send multiple probes, we can try to hit all the routers a certain number of hops away.

   Note that in real-life, there’s no guarantee that we discover all routers at a given distance from our probes. For example, all probes with TTL 3 could take the top path, so that we only discover 3.3.3.3 but not 5.5.5.5. To simplify things, our project autograder will magically guarantee that your probes will hit all routers.

<a id="guide-24-unreachable-ports"></a>

#### 2.4: Unreachable Ports

How do we know when we’re done running traceroute?

Consider the example from earlier:

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 to 5.5.5.5 (Destination)](assets/single-path-longer.svg)

When you send a packet with TTL 4, it’s going to reach the destination.

If the destination doesn’t reply to us, we won’t know that we’ve finished tracing a path to the destination. We’d keep sending packets with TTL 5, TTL 6, TTL 7, etc. and get no replies.

To convince the destination to send us a reply, we’ll intentionally send the packet to an **unreachable port** at the destination.

Recall that on a computer, each running service is associated with a port number. If we pick a port number that’s not associated with any running service, the destination computer will get confused and send back a “Port Unreachable” error message: “The port you asked for does not correspond to an existing application.”

The “Port Unreachable” message is sent as an ICMP-over-IP packet. Remember: The ICMP protocol has a different header structure, including an error code (in this case, the error is “Port Unreachable”).

Note: This behavior is highly dependent on the configuration at the destination machine. To simplify things, the autograder will make all destinations send the Port Unreachable message, but not all real-life machines send this message.

Note: There’s no formal standard for this, but many computers are configured to never use port number 33434, so that traceroute can use this port to trigger Port Unreachable messages.

<a id="guide-3-header-structure"></a>

### 3. Header Structure

In this project, as you implement traceroute, you’ll have to send out packets, filling in any necessary header fields.

You’ll also need to receive packets and process any relevant header fields.

In this section, we’ll highlight the relevant header fields you need to know for this project.

<a id="guide-31-ip-header-fields"></a>

#### 3.1: IP Header Fields

| Field | Length (in bits) | Description |
| --- | --- | --- |
| Version | 4 | Version of the IP protocol being used.   For this project, we always use IPv4 (version 4). |
| Header Length | 4 | Length of the IP header. Measured in 4-byte words.   (This is needed because of the variable-length options at the end). |
| Type of Service | 8 | Used to mark packets as high-priority.   Not needed for this project. |
| Total Packet Length | 16 | Length of the entire packet (header and payload). Measured in bytes. |
| Identification | 16 | Used for fragmentation. Not needed for this project. |
| Flags | 3 | Used for fragmentation. Not needed for this project. |
| Offset | 13 | Used for fragmentation. Not needed for this project. |
| TTL | 8 | Number of hops left before this packet expires. |
| Protocol | 8 | Which higher-layer protocol should we pass the IP payload to?   Relevant codes for this project: 1 = ICMP. 17 = UDP. |
| Checksum | 16 | Checks that the packet wasn't corrupted in transit. For this project, you can ignore checksums:  - All outgoing packets will set this field to 0 (indicating no checksum was computed). - You don't need to verify checksums on incoming packets. |
| Source Address | 32 | IP address of the machine sending the packet. |
| Destination Address | 32 | IP address of the destination machine. |
| Options | Variable | Variable-length field to request advanced functionality.   If no special processing is needed, this field is empty (0 bytes long).   For this project, you can (mostly) ignore options:  - All outgoing packets won't have this field. - If an incoming packet has Options, you can ignore them. |

<a id="guide-32-udp-header-fields"></a>

#### 3.2: UDP Header Fields

| Field | Length (in bits) | Description |
| --- | --- | --- |
| Source Port | 16 | Port number of the application sending this packet. |
| Destination Port | 16 | Port number of the application we're contacting at the destination. |
| Packet Length | 16 | Length of the entire packet (header and payload). Measured in bytes. |
| Checksum | 16 | Checks that the packet wasn't corrupted in transit. For this project, you can ignore checksums. |

<a id="guide-33-icmp-header-fields"></a>

#### 3.3: ICMP Header Fields

| Field | Length (in bits) | Description |
| --- | --- | --- |
| Type | 8 | Error type. Relevant codes for this project: 3 = Destination Unreachable. 11 = Time Exceeded. |
| Code | 8 | Error code. Relevant codes for this project: 3 = Destination Port Unreachable. 0 = TTL Expired. |
| Checksum | 16 | Checks that the packet wasn't corrupted in transit. For this project, you can ignore checksums. |
| Rest of Header | 32 | Contents vary depending on the ICMP type and code.   For the ICMP errors in this project, these bits are always set to 0. |

The ICMP payload contains a copy of the header of the original packet (UDP-over-IPv4) that triggered the error.

<a id="guide-suggested-reference-materials"></a>

### Suggested Reference Materials

Traceroute:

- [Traceroute on Wikipedia](https://en.wikipedia.org/wiki/Traceroute)
- [BSD Traceroute Man Page](https://man.freebsd.org/cgi/man.cgi?query=traceroute)
- [Linux Traceroute Man Page](https://linux.die.net/man/8/traceroute)

Protocols:

- [IPv4 Wikipedia (Packet structure)](https://en.wikipedia.org/wiki/Internet_Protocol_version_4#Packet_structure)
- [UDP Wikipedia (UDP datagram structure)](https://en.wikipedia.org/wiki/User_Datagram_Protocol#UDP_datagram_structure)
- [ICMP Wikipedia (Datagram Structure)](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol#Datagram_structure)
- [IP RFC](https://datatracker.ietf.org/doc/html/rfc791)
- [UDP RFC](https://datatracker.ietf.org/doc/html/rfc768)
- [ICMP RFC](https://datatracker.ietf.org/doc/html/rfc792)

<a id="proj1a"></a>

## Project 1A: Basic Traceroute

In this project, you will write a traceroute implementation in Python.

Lectures needed for this project: None. The [Traceroute Guide](#guide) has all the information you need for this project. Lectures 1–4 (introduction lectures) may be helpful, though.

You can work on this project alone, or with one partner. Reminder: [Our course policies page has a collaboration policy](https://sp25.cs168.io/policies) that you must follow.

<a id="proj1a-project-overview"></a>

### Project Overview

<a id="proj1a-breakdown"></a>

#### Breakdown

This project is split into two parts: Project 1A and Project 1B. You need to finish Project 1A before you can start Project 1B.

Project 1A is split into stages to guide you through the project. You don’t need to follow the stages exactly in order. You can even ignore the stages and just implement traceroute from scratch if you want.

<a id="proj1a-testing-and-debugging"></a>

#### Testing and Debugging

The autograder tests are not provided to you locally, but you can submit to the autograder as many times as you’d like. The score you see on Gradescope is your score for the project (there are no hidden tests).

Another useful way to debug is to run your traceroute implementation on a real-life IP, and see if the results make sense. Example:

```
sudo python3 traceroute.py cmu.edu
```

<a id="proj1a-code-overview"></a>

### Code Overview

You will be implementing the `traceroute` function in `traceroute.py`.

Some useful helper functions for sending and receiving packets are implemented in `util.py` (you can read this file, but don’t modify it). We’ve also described them below.

<a id="proj1a-your-task-traceroute"></a>

#### Your Task: Traceroute

Your goal is to implement the `traceroute` function so that it reveals all the routers between your computer and the specified destination.

Traceroute takes in three arguments:

- `ip` (string) is the specified destination.
- `sendsock` is an object you can use to send packets (more details below).
- `recvsock` is an object you can use to receive packets (more details below).

Traceroute returns a list of lists, with the following properties:

- The `i`th sublist contains the IP addresses of all the routers you found that are distance `i+1` away.
- For example, the 0th sublist contains all the routers that are distance 1 away.
- The routers inside each sublist can be in any order.
- If no routers were found for a certain distance, the `i`th sublist can be empty.
- If `ip` is discovered, the final sublist should just be `[ip]`.

Traceroute should also call `util.print_result` (more details below) on each sublist to display the routers at each distance. We won’t grade the printed output, but it’s useful for debugging (also, it looks cool).

<a id="proj1a-example-of-calling-traceroute"></a>

#### Example of Calling Traceroute

Example: Suppose the network topology looks like this.

![Two Path Topology: Your Computer to 1.1.1.1 to 2.2.2.2 to 3.3.3.3 to 6.6.6.6 to 7.7.7.7 (Destination), and Your Computer to 1.1.1.1 to 4.4.4.4 to 5.5.5.5 to 6.6.6.6 to 7.7.7.7 (Destination)](assets/multi-path.svg)

Assuming no errors occur, and our probes hit every router, then calling `traceroute` with `ip=7.7.7.7` should return something like this:

```
[["1.1.1.1"],
 ["2.2.2.2", "4.4.4.4"],
 ["3.3.3.3", "5.5.5.5"],
 ["6.6.6.6"],
 ["7.7.7.7"]]
```

Also, `traceroute` should print output that looks something like this:

```
traceroute to 7.7.7.7
 1: 1.1.1.1
 2: 2.2.2.2
    4.4.4.4
 3: 3.3.3.3
    5.5.5.5
 4: 6.6.6.6
 5: 7.7.7.7
```

<a id="proj1a-sending-packets"></a>

#### Sending Packets

`sendsock` is an object you can use to send outgoing packets. It has the following useful methods:

- `sendsock.set_ttl(ttl)` sets the TTL to that number for all subsequent outgoing packets.
  - `ttl` (integer) is the TTL to set.
- `sendsock.sendto(msg.encode(), (ip, port))` sends an outgoing packet.
  - `msg` (string) is the UDP payload of the packet. We call `encode` to convert the string to raw bytes.
  - `ip` (string) is the destination IP address.
  - `port` (integer) is the destination port.

Example usage:

```
# Send a packet "Hello" to 4.4.4.4, port 33434, with TTL 12.
sendsock.set_ttl(12)
sendsock.sendto("Hello".encode(), ("4.4.4.4", 33434))

# Send a packet "Potato" to 5.5.5.5, port 33464, with TTL 20.
sendsock.set_ttl(20)
sendsock.sendto("Potato".encode(), ("5.5.5.5", 33464))
```

<a id="proj1a-receiving-packets"></a>

#### Receiving Packets

`recvsock` is an object you can use to receive incoming packets. It has the following useful methods:

- `recvsock.recv_select()` checks if there are any incoming packets available to be received.
  - If there is at least one packet to be received, it returns True.
  - Otherwise, the function waits until a packet is available, or a timeout expires.
  - If the timeout expires, it returns False.
- `buf, address = recvsock.recvfrom()` receives a single incoming packet.
  - It returns `buf`, the raw bytes of the packet (e.g. IPv4 header, followed by a UDP or ICMP header, followed by payload). To print out the bytes, you can call `.hex()` on the raw bytes.
  - It also returns `address`, a tuple containing the IP address and port that sent the packet.
  - If there is no packet to be received, the function throws an exception. Therefore, you should always call `recvsock.recv_select()` before calling `recvsock.recvfrom()`.

Example usage:

```
if recvsock.recv_select():  # Check if there's a packet to process.
    buf, address = recvsock.recvfrom()  # Receive the packet.

    # Print out the packet for debugging.
    print(f"Packet bytes: {buf.hex()}")
    print(f"Packet is from IP: {address[0]}")
    print(f"Packet is from port: {address[1]}")
```

<a id="proj1a-print-result"></a>

#### Print Result

`print_result(routers: list[str], ttl: int)` can be used to print nicely-formatted output.

It takes in a TTL and a list of IP addresses (all the routers found by probing with that TTL).

Your implementation should call this function once for every TTL you probe.

Example usage:

```
util.print_result(["128.2.255.210", "128.2.42.10"], 7)
```

This will cause the TTL, the IP addresses of both machines, and their corresponding names, to be printed out nicely, like this:

```
 7: POD-D-DCNS-CORE2.GW.CMU.NET (128.2.255.210)
    CMU-VIP.ANDREW.CMU.EDU (128.2.42.10)
```

<a id="proj1a-stage-1-run-traceroute-manually"></a>

### Stage 1: Run Traceroute Manually

Now that we know how to send and receive packets, let’s try running traceroute manually. There’s nothing to submit for this stage, but we think it’ll help for later stages.

For this stage, you can temporarily comment out these lines of starter code:

```
# for ttl in range(1, TRACEROUTE_MAX_TTL+1):
#     util.print_result([], ttl)
# return []
```

1. In `traceroute`, write code that sends a packet to `ip` with a TTL of 1 and prints out the reply packet (as raw hex bytes). The payload can be any short message you want, e.g. “Potato.” The starter code has destination port numbers you can use.
2. Then, try running that code:

   ```
    sudo python3 traceroute.py cmu.edu
   ```
3. Copy-paste the bytes of the reply packet into [an online packet decoder like this one](https://hpd.gasmi.net/). You might have to ask the decoder to parse the packet as an IPv4 packet (since we’ve already stripped away the Layer 2 header).
4. Use the packet decoder and your knowledge of headers to read this packet. Some things to investigate:
   - Who sent the reply packet? Was it cmu.edu, or some intermediate router?
   - Did you discover an intermediate router? If so, what is its IP address? How did you learn that IP address from the headers?
   - What is the intermediate router trying to tell you? Is it trying to report an error? If so, how do you know what it’s trying to say?
   - What are all the different headers in this packet, and why are they here?
5. Back in `traceroute`, try changing the TTL to 2, 3, 4, or 5, and re-running the code to send out the packet with your new TTL:

   ```
    sudo python3 traceroute.py cmu.edu
   ```

   You might have to try a few different TTLs here, since some routers along your path to cmu.edu might not reply to you.
6. Copy-paste the bytes of the new reply packet into the packet decoder, and investigate the packet.
   - Did you discover a new intermediate router?
   - What is the packet trying to tell you?
7. Back in `traceroute`, try changing the TTL to 30. This should be enough hops to reach cmu.edu. Re-run the code to send out the packet with your new TTL:

   ```
    sudo python3 traceroute.py cmu.edu
   ```
8. Copy-paste the bytes of the new reply packet into the packet decoder, and investigate the packet.
   - Who sent the reply packet? Was it cmu.edu, or some intermediate router?
   - What is the packet trying to tell you? How do you know?

<a id="proj1a-testing-and-debugging-1"></a>

#### Testing and Debugging

Running `traceroute.py` manually on your computer can be finicky, because you’re actually contacting real-life routers, which might do weird things.

Some real-life routers you probe might give you weird output, or no output at all. It’s okay to ignore these routers. All of the routers in the autograder will behave exactly as we describe in the spec.

Here’s one common example of weird real-life router behavior that we’ve noticed. When you try to decode a packet, you might sometimes get an error saying “the packet is invalid/malformed,” like this:

![Packet decoder with little-endian length field.](assets/little-endian-length-1.png)

In the IPv4 header of this packet, the two bytes corresponding to the Total Length field are 0x24 and 0x00. (Make sure you understand how we found these two bytes!)

This project (our autograder, your code, and the online packet decoder) expects that these bytes are sent in big-endian, which means you’d read the total length to be 0x2400 = 9216:

![Packet decoder with little-endian length field.](assets/little-endian-length-2.png)

The packet is definitely not 9216 fields, though.

If you read the bytes as little-endian instead, you’d read the total length to be 0x0024 = 36. The IPv4 payload is indeed 36 bytes in this packet.

In summary, it seems like some real-life routers might fill in the IPv4 Total Length field differently:

- Some use little-endian, and some use big-endian.
- Some calculate length of payload and header, and some calculate length of payload only.

The screenshots above show a router that calculated the length of payload only, and sent the length in little-endian. This confused the packet decoder (and confuse your code as well).

The routers on the autograder will always use big-endian, and calculate length of the payload and the header, so you don’t need to worry about weird routers like this one when writing your code.

<a id="proj1a-stage-2-parsing-packets"></a>

### Stage 2: Parsing Packets

When you ran traceroute manually, each time you received a packet, you probably had to interpret the bytes of the various headers. Your traceroute implementation will need to do this parsing in code!

<a id="proj1a-your-task"></a>

#### Your Task

To help you parse headers in code, we’ve provided three helper classes, corresponding to the three relevant protocols in the packets you’ll receive: `IPv4`, `ICMP`, and `UDP`.

These classes are missing constructors. Your job is to fill in the constructors (the `__init__` functions).

The constructors take in `buffer`, which are the raw bytes of of the packet header. For example, the constructor in `ICMP` takes in the bytes of the ICMP packet header.

Your constructor code should initialize all of the instance variables by parsing the bytes of the given packet.

<a id="proj1a-hints"></a>

#### Hints

`buffer` is a raw byte array, but you’ll need to extract individual bits. This line of code converts `buffer` to a bitstring, `b`, that you can perform string operations on:

```
b = ''.join(format(byte, '08b') for byte in [*buffer])
```

This line of code converts a bitstring into an integer:

```
bitstring = '10010'          # A string of 1s and 0s.
number = int(bitstring, 2)   # 2, because it's a base-2 number.
print(number)                # Prints 18.
```

<a id="proj1a-testing-and-debugging-2"></a>

#### Testing and Debugging

From Stage 1, you have code that sends a packet and receives a reply packet.

To check your parsing code, you can call the constructor on the raw bytes you receive (slicing if needed to extract specific headers), and print the output. The classes already have `__str__` methods implemented for you to help the output look nice.

Then, you can compare the printed output with the online packet decoder to see if you’re parsing packets correctly.

When your parser looks good, you can submit to Gradescope to check your implementation.

A correct implementation should pass these tests:

- A1. IPv4 Header (Basic)
- A2. IPv4 Header (Random)
- A3. ICMP Header
- A4. UDP Header

<a id="proj1a-stage-3-basic-traceroute"></a>

### Stage 3: Basic Traceroute

Time to implement traceroute!

<a id="proj1a-your-task-1"></a>

#### Your Task

Fill in `traceroute` to discover all routers between you and the destination `ip`.

Some reminders:

- The payload can be any short message you want, e.g. “Potato.”
- For each TTL, you should send `PROBE_ATTEMPT_COUNT` packets with that TTL.
- An IP should only be listed once per sublist (no duplicates in a sublist).
- When you see a response from the destination (`ip`), you should stop and return the routers you discovered along the way.
- The constructors you just wrote will be helpful for parsing packets.

<a id="proj1a-testing-and-debugging-3"></a>

#### Testing and Debugging

You can run your implementation to see if your output looks similar to the output of a real-world traceroute:

```
traceroute cmu.edu                  # A real traceroute.
sudo python3 traceroute.py cmu.edu  # Your traceroute.
```

Your output probably won’t be exactly the same, because packets could travel along different paths each time you run traceroute.

When your traceroute output looks good, you can submit to Gradescope to check your implementation.

A correct implementation should pass these tests (in addition to the other tests so far):

- A5. Test Random Traceroute
- A6. Test Multipath

<a id="proj1a-submission-and-grading"></a>

### Submission and Grading

Congratulations! You’ve implemented a basic traceroute implementation.

To submit Project 1A, submit only the `traceroute.py` file to the Project 1A autograder on Gradescope.

As long as you followed the academic integrity policies, the score you see on Gradescope is your final score for Project 1A (no hidden tests).

<a id="proj1b"></a>

## Project 1B: Traceroute Error Handling

Project 1B picks up where you left off in Project 1A. You’ll continue working on the same `traceroute.py` file.

In Project 1A, we assumed that the network works perfectly, but in real life, weird things can happen:

- The network could have bugs that cause you to receive duplicate packets, or unrelated packets.
- The network could also drop packets, or routers and hosts might refuse to send reply packets.

In Project 1B, you’ll enhance your existing traceroute implementation to handle various errors that might occur in the network.

You can work on this project alone, or with one partner. Reminder: [Our course policies page has a collaboration policy](https://sp25.cs168.io/policies) that you must follow.

<a id="proj1b-project-overview"></a>

### Project Overview

<a id="proj1b-breakdown"></a>

#### Breakdown

In Project 1B, you can handle the errors in any order you want. We’ve roughly ordered them by difficulty, from easiest to hardest.

We suggest reading through all of the errors before you start, and thinking carefully about your design to keep your code clean. If you think about every test individually, without seeing the bigger picture, you might fix one test and accidentally break a test you were previously passing.

<a id="proj1b-score"></a>

#### Score

Don’t stress about getting a perfect score on this project. Most tests can be passed if you carefully follow the spec, but a few tests are intentionally quite difficult to pass.

For reference, here is the distribution of grades from Spring 2024 (it was out of 105 points instead of 100 in that semester):

![Minimum is 0/105, maximum is 105/105, mean is 93.33/105, median is 100/105, standard deviation is 17.75](assets/sp24-traceroute-distribution.png)

<a id="proj1b-tips-for-clean-code"></a>

#### Tips for Clean Code

This project doesn’t require a lot of code to complete. The staff solution is 100-200 lines long.

However, a clean, concise implementation requires thinking carefully about your design before you start coding. If your code is gross, we won’t look at it, and we’ll tell you to clean it up first.

- Don’t guess-and-check. If you just try stuff and see if it works, you’ll probably waste a bunch of time. Make sure that you deeply understand what every line of code is doing.
- Clean up your code as you go. Often, if you refactor your code to make it more readable, whatever bug you’re stuck on will pop out at you.
- Don’t write highly-nested code. Often, in network programming, we have to check several conditions for an error before processing a packet. This is gross and hard to debug:

  ```
    def morning_routine():
        if condition1:
            if condition2:
                if condition3:
                    if condition4:
                        take_shower()

        put_on_clothes()
  ```
- Instead, something like this is much better. On a related note, helper functions will be very helpful for cleaning up your code. My solution uses 2 helper functions, and other solutions use even more.

  ```
    def morning_routine():
        take_shower_helper()
        put_on_clothes()

    def take_shower_helper():
        if not condition1:
            return

        if not condition2:
            return

        if not condition3:
            return

        if not condition4:
            return

        take_shower()
  ```

<a id="proj1b-testing-and-debugging"></a>

#### Testing and Debugging

For most of Project 1B, the main way to check your implementation will be to submit your code to Gradescope.

Unfortunately, in network programming, there are many situations that can be extremely difficult or reproduce locally. As a result, in real-world network programming, you will often be in a situation where the only path to figuring a bug out, is to take a step back, read your code carefully, trace what it does in your head, and think through how that code could produce the problems you’re encountering.

I want to stress, I know this is hard and even painful at times, but if you take the time to do this, it will save you time.

Remember to keep the coding tips in mind. If your code is unreadable, you’ll have a harder time finding any bugs.

<a id="proj1b-avoiding-unnecessary-timeouts"></a>

### Avoiding Unnecessary Timeouts

<a id="proj1b-receiving-packets-avoiding-timeouts"></a>

#### Receiving Packets: Avoiding Timeouts

Recall our code for receiving packets:

```
if recvsock.recv_select():  # Check if there's a packet to process.
    buf, address = recvsock.recvfrom()  # Receive the packet.
```

As you modify your code, you’ll need to be careful about unnecessary timeouts with `recv_select`, because they will slow down your code.

For example, if you use this code to receive two packets, the third call to `recv_select` will always timeout (because there’s no third packet to receive):

```
def read_two_packets_slow():
    while recvsock.recv_select():
        recvsock.recvfrom()
```

By contrast, in this code, both calls to `recv_select` returns True (corresponding to the two packets you receive), and there are no timeouts:

```
def readtwo_packets_fast():
    if recvsock.recv_select():
        recvsock.recvfrom()
    if recvsock.recv_select():
        recvsock.recvfrom()
```

<a id="proj1b-test-b1-avoiding-unnecessary-timeouts"></a>

#### Test B1: Avoiding Unnecessary Timeouts

This test runs traceroute on a simple topology, with no packet drops or other errors (similar to Test Random Traceroute from Project 1A).

The test checks that your code does not time out on a call to `recv_select` in this simple case.

Instead, all calls to `recv_select` must return True due to packet reception.

<a id="proj1b-tips"></a>

#### Tips

Your Project 1A implementation might already be passing this test. However, as you implement more features in Project 1B, your changes might start causing this test to fail. We suggest keeping this test in mind as you work through the project.

Usually, if you’re failing this test, it’s because you’re attempting to drain the entire receive queue (like the whlie loop above) before moving on to the next TTL. This technically works, but will be very slow.

Instead, you need to move to the next TTL after you’ve received the three responses to the three probes you’ve sent.

<a id="proj1b-handling-invalid-packets"></a>

### Handling Invalid Packets

These tests check that your code ignores invalid packets, without crashing.

Each of the tests in this section follows the same structure:

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

First run: 3.3.3.3 generates the invalid packet to the first two probes it receives.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"]]`

Second run: 3.3.3.3 generates the invalid packet to all three probes it receives.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], [], ["4.4.4.4"]]`

<a id="proj1b-test-b2-invalid-icmp-type"></a>

#### Test B2: Invalid ICMP Type

*Estimated difficulty: Easy*

If you receive an ICMP response packet whose error type is not “time exceeded” or “destination unreachable,” you should ignore the packet.

This could happen if, for example, your computer ran the `ping` utility (which uses a different ICMP error type) before running traceroute, and a badly delayed packet from `ping` arrives during your traceroute. Whatever the reason, these responses should be ignored.

<a id="proj1b-test-b3-invalid-icmp-code"></a>

#### Test B3: Invalid ICMP Code

*Estimated difficulty: Easy*

If you receive an ICMP response packet where the error type is “time exceeded,” but the error code is not “TTL exceeded in transit,” you should ignore the packet.

<a id="proj1b-test-b4-invalid-ip-protocol"></a>

#### Test B4: Invalid IP Protocol

*Estimated difficulty: Easy*

If you receive an ICMP response, but the IP protocol header field is something that’s not ICMP, you should ignore the packet.

This could happen if, for example, the network corrupts the packet, or there was a bug in your operating system.

<a id="proj1b-test-b5-unparseable-response"></a>

#### Test B5: Unparseable Response

*Estimated difficulty: Easy*

If you receive an IPv4 packet with garbage as the IPv4 payload, you should ignore the packet.

<a id="proj1b-test-b6-truncated-buffer"></a>

#### Test B6: Truncated Buffer

*Estimated difficulty: Easy*

If you receive an IPv4 packet that’s too short (later bytes are missing), your code should detect the problem and ignore the packets without crashing.

<a id="proj1b-test-b7-irrelevant-udp-response"></a>

#### Test B7: Irrelevant UDP Response

*Estimated difficulty: Medium*

If you receive a UDP packet from a router, instead of an ICMP “time exceeded” packet, you should ignore the packet.

<a id="proj1b-test-b8-ip-options"></a>

#### Test B8: IP Options

*Estimated difficulty: Medium*

If you receive an IP packet with a non-empty Options field (length of the header is now >20 bytes), your code should ignore the options, but otherwise process the packet as normal.

<a id="proj1b-packet-loss-and-missing-packets"></a>

### Packet Loss and Missing Packets

These tests check that your code handles packets getting dropped in the network, or hosts/routers refusing to send a reply, or packets getting lost in the network.

<a id="proj1b-test-b9-router-loops"></a>

#### Test B9: Router Loops

*Estimated difficulty: Easy*

If routers are buggy, the path to the destination might include a loop. No matter how high you set the TTL, packets to the destination will always get trapped in this loop until their TTL expires.

This test simulates a topology with a routing loop. Your code should return the routers in the loop over and over again, until you reach the maximum TTL and return (without ever seeing the destination).

![Topology: Your Computer to 1.1.1.1 to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 to 3.3.3.3, creating a loop between 3.3.3.3. Destination (5.5.5.5) never reachable.](assets/routing-loop.svg)

Input destination: `"5.5.5.5"`

Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"], ["3.3.3.3"], ["4.4.4.4"], ... ]`

`["3.3.3.3"]` and `["4.4.4.4"]` should repeat until we hit the maximum TTL of 30.

<a id="proj1b-test-b10-missing-host"></a>

#### Test B10: Missing Host

*Estimated difficulty: Medium*

Sometimes, the destination IP won’t answer your traceroute probe. This could be because:

- The destination IP doesn’t exist.
- The destination machine is configured to not reply to traceroute probes.
- Along the path to the destination, there’s a network firewall that drops your traceroute probe packet.

This test simulates a topology where the destination doesn’t exist. Your code should keep sending probes until you reach the maximum TTL and return (without ever seeing the destination).

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

Input destination: `"5.5.5.5"` (doesn’t exist)

Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"], [], [], [], ... ]`

Any traceroute probe that reaches 4.4.4.4 gets dropped, so the return value should have empty lists for all TTLs from 4 to 30.

<a id="proj1b-test-b11-silent-routers"></a>

#### Test B11: Silent Routers

*Estimated difficulty: Medium*

Some routers on the Internet won’t respond to traceroute probes at all, for various reasons.

This test simulates a router that refuses to respond to traceroute probes.

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

Input destination: `"4.4.4.4"`

Expected output: `[["2.2.2.2"], [], ["4.4.4.4"]]`

Router 3.3.3.3 stays silent the entire time, and does not respond to your traceroute probes.

<a id="proj1b-test-b12-occasional-drops"></a>

#### Test B12: Occasional Drops

*Estimated difficulty: Easy (after finishing the previous test)*

Sometimes, packets on the Internet get dropped.

This test simulates packets getting dropped. From your code’s perspective, it’s basically the same as if the router refused to respond to ICMP probes.

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

First run: The first two probes with TTL 2 (aimed at 3.3.3.3) get dropped before reaching 3.3.3.3.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"]]`

Second run: All probes with TTL 2 (aimed at 3.3.3.3) get dropped before reaching 3.3.3.3.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], [], ["4.4.4.4"]]`

<a id="proj1b-duplicate-packets"></a>

### Duplicate Packets

These tests check that your code correctly ignores duplicate packets, and responses to duplicate packets.

Each of the tests in this section follows the same structure:

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

Input destination: `"4.4.4.4"`

Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"]]`

Any duplicate packets, or responses to duplicate packets, should be ignored.

<a id="proj1b-test-b13-duplicate-responses"></a>

#### Test B13: Duplicate Responses

*Estimated difficulty: Hard*

Sometimes, you’ll send one packet, but the response will get duplicated. You should ignore the duplicate response.

In this test, when you send a probe with TTL 2 (aimed at 3.3.3.3), the reply from 3.3.3.3 gets duplicated in transit.

<a id="proj1b-test-b14-duplicate-probes"></a>

#### Test B14: Duplicate Probes

*Estimated difficulty: Hard*

Sometimes, you’ll send one packet, and the packet you send gets duplicated. This causes the router to receive two copies of your packet, and reply twice. You should ignore the second reply.

In this test, when you send a probe with TTL 2 (aimed at 3.3.3.3), the probe gets duplicated. This causes 3.3.3.3 to generate multiple ICMP responses.

<a id="proj1b-test-b15-delayed-duplicates"></a>

#### Test B15: Delayed Duplicates

*Estimated difficulty: Hard*

Sometimes, packets (probes or responses) can be duplicated *and* badly delayed.

As a result, when sending a probe aimed at 3.3.3.3, you may get a duplicate response from a previous probe aimed at 2.2.2.2.

Or, when sending a probe aimed 2.2.2.2, that probe might be duplicated. Later, when you send a probe aimed at 3.3.3.3, you might get a response from the duplicate probe aimed at 2.2.2.2.

In this test, probes and responses may be duplicated and badly-delayed in transit. This may cause the response probe from any particular router to be preceded by duplicate responses from previous routers, or responses to duplicate probes to previous routers.

<a id="proj1b-response-from-wrong-traceroute"></a>

### Response from Wrong Traceroute

<a id="proj1b-test-b16-irrelevant-ttl-response"></a>

#### Test B16: Irrelevant TTL Response

*Estimated difficulty: Hard*

If you receive a valid ICMP time exceeded packet, but the packet was generated in response to a probe to a different destination that your code did not send, you should ignore the packet.

This could happen if, for example, a packet from a previous run of traceroute for a different destination is badly-delayed and picked up by this run of traceroute instead.

![Topology: Your Computer to 2.2.2.2 to 3.3.3.3 to 4.4.4.4 (Destination)](assets/single-path.svg)

First run: 3.3.3.3 generates the invalid packet to the first two probes it receives.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], ["3.3.3.3"], ["4.4.4.4"]]`

Second run: 3.3.3.3 generates the invalid packet to all three probes it receives.

- Input destination: `"4.4.4.4"`
- Expected output: `[["2.2.2.2"], [], ["4.4.4.4"]]`

<a id="proj1b-tips-1"></a>

#### Tips

First off, the duplicate packet and wrong traceroute tests are the hardest tests in the project. If you have other tests you aren’t passing yet, I would highly recommend focusing on those first.

At a conceptual level, what you need to do here is fairly simple. When working at TTL=x, if you receive an ICMP Time Exceeded packet, you need to know if it was generated in response to a probe you sent at TTL=x.

Figuring out how to do this requires a significant conceptual leap which, if you’re stuck, you probably haven’t had yet. This is not something where you can just tweak a for loop, or add a try-catch, or move an if statement and stumble onto the solution.

The solution doesn’t require huge amounts of code, but it does require a solid understanding of the underlying concepts as well as some additional insights.

Of course, this leads to the question, how do we have this conceptual leap?

Some activities that may help you get unstuck include:

- Re-read the spec carefully. There are details and hints that may point you in the right direction.
- Re-read all comments provided in the starter code carefully. There are hints embedded in there that may help.
- Make sure you fully understand what’s included in the ICMP response packets.
- Check out some of the resources linked in the traceroute guide.
- Check out some of the professional traceroute implementations.

If you work through those suggestions and pair that effort with a significant dose of careful thought, you greatly increase your likelihood of figuring it out. Unfortunately, this process will require you to slow down, do some significant research, and think. There’s not really a shortcut here.

**Added Sep 19, 2024**: If you’re having trouble with detecting duplicate responses, here are some common bugs that we’ve noticed.

- Make sure that you don’t leave duplicates waiting in the receive queue. Here’s an example:

  If you send 3 packets, and they’re all duplicated, you get 6 responses back. These 6 responses sit in the receive queue, waiting for you to process them.

  If you only process 3 of the 6 responses before moving on to the next TTL, then at the next TTL, you end up processing the remaining 3 responses.

  This often causes your output to have an extra entry at the duplicated TTL. For example, if we expect:

  `[[2.2.2.2], [3.3.3.3], [4.4.4.4]]`

  This bug may cause you to instead output something like this:

  `[[2.2.2.2], [3.3.3.3], [3.3.3.3], [4.4.4.4]]`

  `[[2.2.2.2], [3.3.3.3], [], [4.4.4.4]]`
- Remember that timeouts are okay if the network has errors (e.g. duplicated, dropped, or corrupted packets). Test B1 is specifically checking that your code does not time out when the network has no errors (i.e. you receive one response per probe).

  In other words, at a given TTL, if you receive 3 unique responses to your 3 probes, you can move on to the next TTL without receiving any further packets (which would likely time out).

  However, if you receive a duplicate response, you can continue receiving responses to help drain the queue before moving on to the next TTL.

There are many different ways to solve these bugs, depending on how you designed the rest of your code. As mentioned above, there usually isn’t a one-line tweak that you can do to fix these bugs, and you may need to do some deep thinking and redesigning to deal with these bugs.

<a id="proj1b-submission-and-grading"></a>

### Submission and Grading

Congratulations! Your traceroute is now robust to all sorts of weird network errors.

To submit Project 1B, submit only the `traceroute.py` file to the Project 1B autograder on Gradescope.

As long as you followed the academic integrity policies, the score you see on Gradescope is your final score for Project 1B (no hidden tests).
