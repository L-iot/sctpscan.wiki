

NAT

This tool does NOT work behind most NAT. It’s not a limitation of the tool but of the NAT routers.
The reason is that most of the routers / firewalls don’t know how to NAT SCTP packets.
You _need_ to use this tool from a computer having a public IP address (i.e. non-RFC1918)

