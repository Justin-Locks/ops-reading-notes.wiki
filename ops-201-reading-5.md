What is an SMB Port? A Detailed Description of Ports 445 + 139
https://www.upguard.com/blog/smb-port

SMB works through a client-server approach, where a client makes specific requests and the server responds accordingly. This is known as a response-request protocol. This protocol facilitates file shares between networked computers.

SMB was originally designed by Barry Feigenbaum at IBM in 1983 with the aim of turning DOS INT 21h local file access into a networked file system and was originally designed to run on top of NetBIOS over TCP/IP (NBT) using IP port 139 and UDP ports 137 and 138.

SMB 1.0 (1984)
‍Created by IBM for file sharing in DOS. It introduced opportunistic locking as a client-side [caching mechanism](https://www.upguard.com/blog/cache) designed to reduce network traffic.

Samba (1992)
‍Samba is an open-source implementation of the SMB protocol and Microsoft Active Directory for Unix systems and Linux distributions that supports file sharing and print services, authentication and authorization, name resolution, and service announcements between Linux/Unix servers and Windows clients.

CIFS (1996)
‍Microsoft-developed SMB dialect that debuted in Windows 95 and added support for larger file sizes, transport directly over TCP/IP, symbolic links, and hard links.

NQ (1998)
‍NQ is a family of portable SMB client and server implementations developed by Visuality Systems. NQ is portable to non-Windows platforms such as Linux, iOS, and Android and supports SMB 3.1.1 dialect.

Netsmb (2004)
‍Netsmb is a family of in-kernel SMB client and server implementations in BSD operating systems.

SMB 2.0 (2006)
‍Released with Windows Vista and Windows Server 2008, SMB v2 reduced chattiness to improve performance, enhance scalability and resiliency, and added support for WAN acceleration.

Tuxera SMB (2009)
‍Tuxera is also a proprietary SMB implementation that runs in either kernel or user-space.

Likewise (2009)
‍Likewise developed a CIFS/SMB implementation that provided a multiprotocol, identity-aware platform for network access to files in OEM storage products built on Linux/Unix based platforms.

SMB 2.1 (2010)
‍Introduced with Windows Server 2008 R2 and Windows 7. The client oplock leasing model replaced opportunistic locking to enhance caching and improve performance. It also introduced large maximum transmission unit (MTU) support and improved energy efficiency, enabling clients to open files from an SMB server to enter sleep mode.

SMB 3.0 (2012)
‍Debuted in Windows 8 and Windows Server 2012. It introduced several significant improvements to availability, performance, backup, security, and management.

MoSMB (2012)
‍MoSMB is a proprietary SMB implementation for Linux and other Unix-like systems, developed by Ryussi Technologies. It supports only SMB 2.x and SMB 3.x.‍

SMB 3.02 (2014)
‍Introduced in Windows 8.1 and Windows Server 2012 R2 and included performance updates and the ability to disable CIFS/SMB 1.0 support, including the removal of related binaries.

SMB 3.1.1 (2015)
‍Released with Windows 10 and Windows Server 2016 and added support for advanced encryption, preauthentication integrity to prevent [man-in-the-middle attacks](https://www.upguard.com/blog/man-in-the-middle-attack) and cluster dialect fencing.