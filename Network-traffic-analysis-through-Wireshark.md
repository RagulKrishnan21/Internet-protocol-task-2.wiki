**1.Understand PING and document it, then answer the following question.**

 (A)Use ping on google.com and document your results on the output you received.

 Find the IP address, Time to live value, and round-trip time value from the results you got. 

![Screenshot (59)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/cb57dc8c-03bc-49e5-9d33-b3f3618857a8)

           IP address            : 2404:6800:4002:82c::200e
           Time to live value    :
           Round-trip time value : Max:103ms/Min:68ms
(B) By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.

![Screenshot (60)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/d35b249d-c407-44f8-b06f-89b760969e6d)

      Generally the ping command sends 4 (Internet Control Message Protocol) echo request packets to the destination and waits for their corresponding replies. 
      This is sufficient for basic network connectivity checking and latency measurement. In some scenarios sending more packet might be beneficial in,
              1.Getting statistical accuracy.
              2.Ensuring Network stability.
              3.Packet Loss Detection.
              4.Load Balancing and Testing.
              5.Round trip time variability.

(c) Ping your local host. Explain the purpose of doing it.

![Screenshot (61)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/fbd01233-75cc-4d55-918d-511ac2c9d0f1)

        Pinging localhost helps in network troubleshooting. The local address is a loopback address which allows the host to communicatee with itself. 
        This is beneficial in,
             1.verifying host's network stack of operating system.
             2.checks ICMP traffic within the system. Failure indicates the problem in local firewall or configurations.
             3.Verifying TCP/IP configurations.
             4.For a quick check of network applications or service.

***

**2. Read the Unix manual page for traceroute OR help for tracert. Describe the three things that you found most useful in the result.**

       **Tracert** is a network diagnostic tool in windows.

        1.It shows the path that packet takes from the localhost to remote destination host along with their names and Ip address.
        2.By analyzing the ip address of the intermediate we can approximate the geolocation of the hops.
        3.It provides the no.of.hops and Round trip time of each hop. This helps us to detect latency issues.

(a)

![Screenshot (62)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/6cd0fb44-be2c-45a8-9057-6f4ca441cd69)

(b)

![Screenshot (64)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/d29f1502-951f-4d3d-ae3a-fb26b111f67f)


     1.My machine was 14 hops away from google.com.
     2.In the below image the TTL and Ip addresses are different. That is because of the change in route, which packets may take. This difference based 
       on network topology, traffic in that route or due to the hops that drop packets so often and so on.

![Screenshot (65)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/f6e03059-8e51-48ee-92dc-45050f9d6343)

***

**3. You have to read about NETSTAT from the manual page or help, before answering the below questions:**

(a) Use netstat to display information about the routing table

![Screenshot (66)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/a6d9f1a5-ea0d-4a90-8239-ac78438d9ccb)

![Screenshot (67)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/0b0a8796-bdf2-4128-bd41-7069415a6bbd)


(b) Use netstat to display about ethernet statistics.

![Screenshot (68)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/1ee06476-eee7-4104-b206-2b958618e911)


***


**4. What is the purpose of NSLOOKUP? Answer the following questions below:**

(a) Use nslookup to find out the internet address of the domain amrita.edu.

![Screenshot (69)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/2bdc9746-d330-4f15-880b-dadaf6111eac)

(b) What is the mail exchanger for the domain google.com.

![Screenshot (70)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/83ac1bc5-67b8-416c-8b57-73c1cc552c61)

(c) What is the name server for amrita.edu

![Screenshot (71)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/07e3393d-8c1b-4959-ace8-d8047d654762)

***

**5. What is ARP and RARP?**

      ARP(Address Resolution Protocol) and RARP(Reverse address resolution protocol) are two different protocols to map two different addresses in 
      network. ARP is used to resolve IP addresses to MAC addresses and RARP is complete opposite. It is used to resolve IP addresses from MAC addresses.

(a) Use arp command to find the gateway address and host systems hardware address.

![Screenshot (72)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/7c27e40c-5c11-40e1-8f94-506f415c7c01)

(b) How do you find the arp entries for a particular interface?

![Screenshot (73)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/48c50e5d-3f3e-4103-851e-c67967f71a94)

(c) How do delete an arp entry?


(d) How do you add and arp entry in arpcache?

By using the command arp -s ip-address MAC-address



***

**7(1).You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.**

**a. Find the data transferred.**

            Data: 7061737321402324

![Screenshot (74)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/41d5036d-b2a2-43da-bac4-feba76fd5137)

**(b) Find the source and destination IP of that log.**

        Source:192.168.31.89         Destination:192.168.31.16
        Source:192.168.31.16         Destination:192.168.31.89

![Screenshot (74)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/41d5036d-b2a2-43da-bac4-feba76fd5137)

**(c) Find the Data length (Bytes) and verify the checksum status on destination.**

        Data length: 8 bytes.
        checksum status: Good.

![Screenshot (74)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/41d5036d-b2a2-43da-bac4-feba76fd5137)

**7(2). Now you have found that some kind of file has been downloaded by insider in unencrypted web traffic. Your task is to**

**a. Find the name and type of file.**

![Screenshot (79)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/96f889c8-aa52-4625-b9fd-4dfea1e1f5ab)

**b. Export that file from that web traffic, then analyze the file for any secret information.**

![Screenshot (81)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/3fc7f038-9db8-4fdc-a7df-c2f694d139c8)

**c. Find the hostname in which the file is stored.**

    Host Name:192.168.31.67

![Screenshot (82)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/cba375dc-a052-4962-be35-5c09c0522953)


**7(3). Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.**

a. Analyze the traffic and find those conversations and extract the sensitive information in it.

Hi..Hello customer support team, this is Sashi here. I would like the password to clear this level. Could you help in that. Okay and Don't share the password to anyone. Sure.L as in lastofus I as in Igenic M as in mass effect B as in battlefield O as in outlast. Thank you. Thank you.

![Screenshot (76)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/c057e5b3-8487-4967-aad5-33447665d421)

b. Find the call-ID when the status of the call is ringing.

![Screenshot (77)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/a35d3e5d-a597-4741-b5ab-26c75bf88791)

**4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.**

![Screenshot (78)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/a6460fcb-4772-4790-b4e1-f491a6a80f15)

b. Geo locate all the endpoint of wireless devices.


![Screenshot (84)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/617c2253-cd9c-496b-8569-3231ccd56473)

![Screenshot (83)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/14453c21-9a2a-4f2f-bbc6-65babd5cc8a8)

c. Analyze the protocol level information transfer between wireless devices.


![Screenshot (85)](https://github.com/RagulKrishnan21/Internet-protocol-task-2/assets/140303514/22345ee8-f1dd-4300-9a1e-a678c82694af)








