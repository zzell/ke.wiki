### Domain name system

Hierarchical and decentralized naming system for computers, services, or other resources
connected to the Internet or a private network. It associates various information with domain
names assigned to each of the participating entities. Most prominently, it translates more 
readily memorized domain names to the numerical IP addresses needed for locating and identifying
computer services and devices with the underlying network protocols. 

DNS steps:
- Client -> Resolver server (ISP internet service provider)
- Resolver -> Root server (13 sets placed around the world, 12 different organizations)
  (Root serve does not know the ip address, but it knows TLD server's ip)
- Resolver (not root) -> Top Level Domain server 
  (TLD does not know the ip address, but it knows ANS server's ip)
- Resolver (not TLD) -> Authoritative Name Server 
  (ANS is responsible to know the ip address)

Caching on all levels.
