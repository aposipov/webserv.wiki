## 

## socket creation
`int server_fd = socket(domain, type, protocol)`
- **domain or AF** AF_INET, AF_INET6, AF_UNIX
- **type** SOCK_STREAM (TCP ), SOCK_DGRAM(UDP ), SOCK_RAW
- **protocol** 0  
  
`server_fd = socket(AF_INET, SOCK_STREAM, 0) < 0`
if socket() < 0 error
