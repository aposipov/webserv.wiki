## types
**Big-Endian** число, сохраняемое сначала старшими цифрами  
**Little-Endian** отлично от предыдущего  
**Big-Endian** также называется Порядком Байтов Сети ( Network Byte Order) потому что такой порядок
используется сетью. Ваш компьютер хранит числа в Порядке Байтов Хоста ( Host Byte Order).
Есть два типа чисел, которые вы можете преобразовать, короткие (два
байта) и длинные (четыре байта). Эти функции также работают с беззнаковыми
числами. Скажем, вы хотите преобразовать короткое целое (short) из Порядка Байтов
Хоста (Host Byte Order) в Порядок Байтов Сети (Network Byte Order). Начинаем с “h” для
“host”, дополняем “to”, затем “n” для “network”, и “s” для “short”: h-to-n-s, или htons()
(читаем: “Host to Network Short”).  
**htons()** host to network short  
**htonl()** host to network long  
**ntohs()** network to host short  
**ntohl()** network to host long 
## structure
 
## socket creation
`int server_fd = socket(domain, type, protocol)`
- **domain or AF** AF_INET, AF_INET6, AF_UNIX
- **type** SOCK_STREAM (TCP Transmission Control Protocol” ), SOCK_DGRAM(UDP User Datagram Protocol), SOCK_RAW
- **protocol** 0  
  
`server_fd = socket(AF_INET, SOCK_STREAM, 0) < 0`
if socket() < 0 error
