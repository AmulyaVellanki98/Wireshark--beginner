# **Sample pcap analysis - Lab 1**

Firstly, look around the pcap, you should be familiar with the **protocols**, the **source**, and the **destination IP addresses** listed.

<img width="1587" height="749" alt="image" src="https://github.com/user-attachments/assets/b2d4d1dd-77da-40a5-acba-1f261c3b0d9d" />

---

Now that you've analyzed the pcap file, let’s move on.

---

## **Next filtering the packets:**

You don’t want to manually read every single packet, right?  
For that, we use filtering options as shown below:

`ip.addr == "ipaddress_you_want_to_look_for"`

<img width="1470" height="773" alt="image" src="https://github.com/user-attachments/assets/e340f419-2b49-4593-a0fd-2d8e114a2338" />

The list of packets displayed is now significantly reduced. It only contains packets where either the **source** or the **destination** IP address matches the address you entered.

---

Now you’re starting the actual analysis. Let’s filter for the **TCP protocol** and look at the data it shows.

<img width="1505" height="787" alt="image" src="https://github.com/user-attachments/assets/fecb58d7-88e1-4ed4-a33f-8d77b1d14d36" />

Click the drop-down button to see details such as the **destination port** inside the TCP block (as shown in the picture). Similarly, you can expand all the drop-downs to view the captured data.

<img width="1419" height="777" alt="image" src="https://github.com/user-attachments/assets/195957e8-7d92-40d9-86df-57c21ae51cb1" />

---

Now that you've learned the basics of filtering, let’s look into more specific options.

`ip.src == "ip_you_want_to_analyze"`

This shows all packets sent **from** a particular source.  

Similarly, we can display all packets received by a destination using:

`ip.dst == "destination_ip"`

This shows all packets sent **to** a specific destination IP address. That’s what the picture below demonstrates:

<img width="1469" height="767" alt="image" src="https://github.com/user-attachments/assets/ef15ac2b-6611-4c0b-8c20-558c0cb07204" />

---

We can also filter traffic by protocol and port number.  

For example, filter to select **DNS traffic** (which uses UDP port 53):

`udp.port == 53`

Or filter to select **web traffic** (which uses TCP port 80 by default):

`tcp.port == 80`

<img width="1498" height="811" alt="image" src="https://github.com/user-attachments/assets/18088af0-72dc-475a-beb9-5d01ec67a28d" />

---

Another useful filter is to search inside TCP packet data for specific text.  

For example, to find packets where the request was made using the `curl` command:

`tcp contains "curl"`

<img width="1548" height="806" alt="image" src="https://github.com/user-attachments/assets/68edf35f-008d-45a4-9277-3ea4126bdbc2" />

This filter will show you all packets containing web requests made with **curl** in this sample capture file.
