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




