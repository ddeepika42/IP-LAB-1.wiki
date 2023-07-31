# 1) IPCONFIG
IPCONFIG stands for Internet Protocol Configuration. This is a command-line application which displays all the current TCP/IP (Transmission Control Protocol/Internet Protocol) network configuration, refreshes the DHCP (Dynamic Host Configuration Protocol) and DNS (Domain Name Server). It also displays IP address, subnet mask, and default gateway for all adapters. It is available for Microsoft Windows, ReactOS, and Apple macOS. ReactOS version was developed by Ged Murphy and licensed under the General Public License.

![IPCONFIG](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/b184d6e0-37b2-41b9-8151-b019b2675f0f)
# IPCONFIG /ALL
Displays the full TCP/IP configuration for all adapters. Adapters can represent physical interfaces, such as installed network adapters, or logical interfaces, such as dial-up connections.

![IPCONFIG ALL](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/7b703a88-3b92-4c5d-b2b8-c7f9830da439)
![ALL](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/8ee2fe48-6393-4542-9e10-9d5f86eb490d)
# IPCONFIG /RENEW
Renews DHCP configuration for all adapters (if an adapter is not specified) or for a specific adapter if the adapter parameter is included. This parameter is available only on computers with adapters that are configured to obtain an IP address automatically. To specify an adapter name, type the adapter name that appears when you use ipconfig without parameters.

![IPCONFIG RENEW](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/de1e70cc-0ced-4dee-9f79-29be7d93c240)
# IPCONFIG /FLUSHDNS
Flush DNS command removes this stored cache and forces your device to retrieve the information from the DNS again. The Winsock reset restarts the communication required between your device and the network. 

![IPCONFIG FLUSHDNS](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/98028dee-ddaa-46a5-b430-466c2df9b1d0)
# IPCONFIG /FLUSHDNS, /DISPLAYDNS, /REGISTERDNS
Displays the contents of the DNS client resolver cache, which includes both entries preloaded from the local Hosts file and any recently obtained resource records for name queries resolved by the computer. The DNS Client service uses this information to resolve frequently queried names quickly, before querying its configured DNS servers.
Initiates manual dynamic registration for the DNS names and IP addresses that are configured at a computer. You can use this parameter to troubleshoot a failed DNS name registration or resolve a dynamic update problem between a client and the DNS server without rebooting the client computer. The DNS settings in the advanced properties of the TCP/IP protocol determine which names are registered in DNS

![FLUSH , DISPLAY, REGISTER DNS](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/ab6f728c-f9d8-4137-a12b-ee7c917760bf)

# 2)PING
ping is the primary TCP/IP command used to troubleshoot connectivity, reachability, and name resolution. Used without parameters, this command displays Help content. You can also use this command to test both the computer name and the IP address of the computer.

![PING](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/34e933c1-51bd-41df-8232-fd25d5542411)
# -PING -N, PING -1, PING -F, PING -W
![PING -N,-1,-F,-W](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/9e00d0ef-e890-4d0a-ac5a-3d40879819f5)
![-1, -F](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/c284cf74-f970-4459-91f4-0235f87dd829)

# 3) TRACERT
The Traceroute command (tracert) is a utility designed for displaying the time it takes for a packet of information to travel between a local computer and a destination IP address or domain.

![TRACERT](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/8c45b34d-de13-4eae-9371-c412b692b7e3)
# 4) NSLOOKUP
Nslookup (stands for “Name Server Lookup”) is a useful command for getting information from the DNS server. It is a network administration tool for querying the Domain Name System (DNS) to obtain domain name or IP address mapping or any other specific DNS record. It is also used to troubleshoot DNS-related problems
![NSLOOKUP -TYPE=A, SOA](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/301bc0a8-1167-4c3e-baf2-965fb3f27cd2)

# 5) NETSTAT
The netstat command generates displays that show network status and protocol statistics. You can display the status of TCP and UDP endpoints in table format, routing table information, and interface information. netstat displays various types of network data depending on the command line option selected.

![NETSTAT](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/3234c82f-77ba-4089-bdf7-bd73d5140b8f)
# NETSTAT -A
![NETSTAT -A](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/241a232b-8ed7-423e-832e-064df8efec6f)
![NETSTAT-A](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/ed01f428-751e-485b-b61f-1b9e6dfe93c4)

# NETSTAT -E
![NETSTAT -E](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/a1349bbb-3c4a-442e-b223-91a1cb9ebe16)

# NETSTAT -O, NETSTAT -P, NETSTAT -S
![NETSTAT -O, -P, -S](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/1fe8c873-22f6-4429-96c2-a99b3dfeda2c)

# NETSTAT -AN
![NETSTAT -AN](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/fb74078f-5502-4c39-9ccf-607a95dd5b22)
![NETSTAT-AN](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/2eae48b9-6647-4f60-9237-015e8329daec)

# NETSTAT -AN |FIND "LISTENING"
![NETSTAT -AN LISTENING](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/cc8af5f7-7be8-4141-8000-25b7eb0b1cb5)

# NET USE
![NET USE](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/ca84f301-9c19-4926-8843-58682257fd75)

# -NET GROUP /DOMAIN
![NET GROUP DOMAIN](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/1272e6d3-5735-4dc6-8538-56211e753a42)

# SET U, SET L
![set U , L](https://github.com/ddeepika42/IP-LAB-1/assets/59677495/24342bf7-7528-4587-8ee2-02d5cf8f4c3c)
















