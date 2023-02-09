## 
**Big-Endian** число, сохраняемое сначала старшими цифрами  
**Little-Endian** отлично от предыдущего  
**htons()** host to network short  
**htonl()** host to network long  
**ntohs()** network to host short  
**ntohl()** network to host long  
## socket creation
`int server_fd = socket(domain, type, protocol)`
- **domain or AF** AF_INET, AF_INET6, AF_UNIX
- **type** SOCK_STREAM (TCP Transmission Control Protocol” ), SOCK_DGRAM(UDP User Datagram Protocol), SOCK_RAW
- **protocol** 0  
  
`server_fd = socket(AF_INET, SOCK_STREAM, 0) < 0`
if socket() < 0 error
