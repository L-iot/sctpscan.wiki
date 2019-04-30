NAT

This tool does NOT work behind most NAT. It’s not a limitation of the tool but of the NAT routers.
The reason is that most of the routers / firewalls don’t know how to NAT SCTP packets.
You _need_ to use this tool from a computer having a public IP address (i.e. non-RFC1918)


SCTPscan is a tool to scan STREAM CONTROL TRANSMISSION PROTOCOL SCTP enabled machines. Typically, these are Telecom oriented machines carrying SS7 and SIGTRAN over IP.By using SCTPscan, you can find entry points to Telecom networks. This is especially useful when doing pentests on Telecom Core Network infrastructures. SCTP is also used in high-performance networks (Internet2).
