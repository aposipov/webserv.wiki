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
```
struct addrinfo {
int ai_flags;              // AI_PASSIVE, AI_CANONNAME, т.д.
int ai_family;             // AF_INET, AF_INET6, AF_UNSPEC
int ai_socktype;           // SOCK_STREAM, SOCK_DGRAM
int ai_protocol;           // используйте 0 для"any"
size_t ai_addrlen;         // размер ai_addr в байтах
struct sockaddr *ai_addr;  // struct sockaddr_in или _in6
char *ai_canonname;        // полное каноническое имя хоста
struct addrinfo *ai_next;  // связанный список, следующий
};
```
```
struct sockaddr {
unsigned short sa_family; // семейство адресов, AF_xxx
char sa_data[14];         // 14 байт адреса протокола
};
```
sa_family может быть разнообразной, но будет либо AF_INET (IPv4) или AF_INET6
для всего, что мы делаем в этом документе.
sa_data содержит адрес назначения и номер порта для сокета. Это весьма громоздко,
но ведь вы не хотите утомительно упаковывать адрес в sa_data вручную.
Для работы со структурой sockaddr программисты создают параллельную структуру
struct sockaddr_in (“in” это “Internet”) для использования с IPv4.
И что важно, указатель на структуру sockaddr_in может быть приведен к указателю
на структуру sockaddr и наоборот.
```
struct sockaddr_in {
short int sin_family; // Семейство адресов, AF_INET
unsigned short int sin_port; // Номер порта
struct in_addr sin_addr; // Интернет адрес
unsigned char sin_zero[8]; // Размер как у struct sockaddr
};
```
Эта структура позволяет обращаться элементам адреса сокета. Обратите внимание, что
sin_zero , который включён для расширения длины структуры до длины sockaddr,
должен быть обнулён функцией memset(). Также заметьте, что sin_family
соответствует sa_family структуры sockaddr и должен быть установлен в “AF_INET”.
Напоследок, должен быть в Порядке Байтов Сети (используйте htons()!)
```
// Интернет адрес (исторически обоснованная структура)
struct in_addr {
uint32_t s_addr; // это 32-битный int (4 байта)
};
```
И последнее, но не совсем, есть ещё одна простая структура struct
sockaddr_storage, созданная достаточно большой, чтобы содержать обе IPv4 и IPv6
структуры. Судя по некоторым вызовам вы не знаете наперёд каким адресом загружать
вашу структуру sockaddr: IPv4 или IPv6. Так передайте эту параллельную структуру,
подобную struct sockaddr, только больше, и приведите к нужному типу:
```
struct sockaddr_storage{
sa_family_t ss_family; // семейство адресов
// это выравнивание длины, зависит от реализации, проигнорируйте
char __ss_pad1[SS_PAD1SIZE];
int64_t __ss_align;
char __ss_pad2[SS_PAD2SIZE];
};
```
**inet_pton()**, преобразует IP адрес в записи “цифры-точки” в структуру struct in_addr либо struct in6_addr в зависимости от указанных AF_INET или AF_INET6. (“pton” означает “presentation to network” или можете
называть “printable to network”, если так проще запомнить.  
`inet_pton(AF_INET, “192.0.2.1”, &(sa.sin_addr));`  
то если у вас есть struct in_addr и вы хотите напечатать её в представлении цифр-и-точек? (Или struct in6_addr, которая нужна в, ух, “шестнадцатирично-с-двоеточием” представлении.) В этом случае вам нужно
воспользоваться функцией inet_ntop() (“ntop” означает “network to presentation” или
можете называть “network to printable”  
`inet_ntop(AF_INET, &(sa.sin_addr), ip4, INET_ADDRSTRLEN);`  
(Быстрое примечание: старый способ использования функций inet_addr() и
inet_aton() устарел и не работает с IPv6.)  
## getaddrinfo()
```
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
int getaddrinfo(const char *node,  // например, "www.example.com" или IP
const char *service,               // например, "http" или номер порта
const struct addrinfo *hints,
struct addrinfo **res);
```
Вы передаёте этой функции три входных параметра и она возвращает указатель на
связанный список результатов, res.
Параметр node это имя или IP адрес хоста, к которому надо подключиться.
Следующий параметр service может быть номером порта, вроде “80”, или именем
отдельной службы (приведены в The IANA Port List или файле /etc/services вашей18
Unix машины) как “http”, “ftp”, “telnet”, “smtp” или любой другой.
Наконец, параметр hints указывает на struct addrinfo, которую вы уже
заполнили нужной информацией.
## socket()
```
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```
`int server_fd = socket(domain, type, protocol)`
- **domain or PF** PF_INET, PF_INET6, PF_UNIX
- **type** SOCK_STREAM (TCP Transmission Control Protocol” ), SOCK_DGRAM(UDP User Datagram Protocol), SOCK_RAW
- **protocol** 0  
  
Что это за аргументы? Они позволяют указать какой тип сокета вам нужен (IPv4 или
IPv6, потоковый или дейтаграммный и TCP или UDP). Люди обычно жёстко
устанавливают эти значения и вы можете поступить абсолютно так же. ( domain ставится
PF_INET или PF_INET6, type это SOCK_STREAM или SOCK_DGRAM и protocol может
быть установлен в 0 для выбора правильного протокола для заданного типа. Или вы
можете вызвать getprotobyname() и выбрать нужный протокол, “tcp” or “udp”).
(PF_INET это близкий родственник AF_INET , который вы используете при
инициализации поля sin_family в вашей структуре sockaddr_in. Они настолько
близкие родственники, что имеют одинаковое значение и многие программисты при
вызове передают socket() в первом аргументеAF_INET вместо PF_INET. Теперь
возьмите молока и печенья, поскольку настало время сказания. Однажды, давным-давно,
людям представилось, что может быть семейство адресов (“ AF” в “ AF_INET”) сможет
поддерживать несколько протоколов, определяемых их семейством протоколов (“ PF” в
“PF_INET”). Этого не случилось. И жили они долго и счастливо. Конец. Так что
правильней всего использовать AF_INET в вашей struct sockaddr_in и PF_INET в
вашем вызове socket())
`server_fd = socket(AF_INET, SOCK_STREAM, 0) < 0`  
if socket() < 0 error  
```
int s;
struct addrinfo hints, *res;
// поиск
// [полагаем, что структура “hints" уже заполнена]
getaddrinfo("www.example.com", "http", &hints, &res);
// [нужно проверить выход getaddrinfo() на ошибки и просмотреть
// связанный список "res" на действительный элемент, не полагаясь
// на то, что это первый (как во многих других примерах.)]
// [Примеры смотри в разделе Клиент-Сервер.]
s = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```
## bind()
```
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr *my_addr, int addrlen);
```
sockfd это файловый дескриптор сокета, возвращенный socket()-ом.
my_addr это указатель на struct sockaddr, которая содержит информацию о
вашем адресе, а именно, порт и IP address. addrlen длина этого адреса в байтах.
```
struct addrinfo hints, *res;
int sockfd;

// сначала заполнить адресные структуры с помощью getaddrinfo():

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // использовать либо IPv4 либо IPv6
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE; // заполнить мой IP для меня

getaddrinfo(NULL, "3490", &hints, &res);

// создать сокет:
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// связать с портом, полученным из getaddrinfo():
bind(sockfd, res->ai_addr, res->ai_addrlen);
```
## listen()
```
int listen(int sockfd, int backlog);
```
sockfd это обычный файловый дескриптор сокета из системного вызова socket().
backlog это число разрешённых входных подключений во входной очереди.
## accept()
```
#include <sys/types.h>
#include <sys/socket.h>

int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```
sockfd это дескриптор слушающего сокета. Достаточно просто.
addr обычно будет указателем на локальную структуру sockaddr_storage. Сюда
приходит информация о входящих подключениях (с её помощью вы можете определить
какой хост вызывает вас и с какого порта).
addrlen is это локальная целая переменная, которая должна содержать размер
struct sockaddr_storage до того как её адрес будет переданaccept(). accept()
больше, чем указано, байтов в addr не запишет. Если запишет меньше указанного, то
изменит значение addrlen.
```
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>

#define MYPORT "3490" // номер моего порта для подключения пользователей
#define BACKLOG 10 // размер очереди ожидающих подключений

int main(void)
{
struct sockaddr_storage their_addr;
socklen_t addr_size;
struct addrinfo hints, *res;
int sockfd, new_fd;

// !! не забудьте проверить ошибки для этих вызовов !!
// сначала заполнить адресные структуры с помощью getaddrinfo():

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // использовать либо IPv4 либо IPv6
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE; // заполнить мой IP для меня
getaddrinfo(NULL, MYPORT, &hints, &res);

// создать сокет, связать и слушать:
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);
listen(sockfd, BACKLOG);

// принять входящие подключения:
addr_size = sizeof their_addr;
new_fd = accept(sockfd, (struct sockaddr *)&their_addr, &addr_size);
// связываемся по дескриптору сокета new_fd!
```
## send()
```
int send(int sockfd, const void *msg, int len, int flags);
```
sockfd это дескриптор сокета, куда вы хотите отправить данные (возможно он был
возвращён socket() или получен accept().)
msg это указатель на посылаемые данные.
len это длина этих данных в байтах.
flags просто установите в 0 . (См. man страницу вызова send(), там есть
информация относительно flags.)
send() возвращает количество действительно посланных байтов - это может быть
меньше числа байтов, указанного для передачи!
```
char *msg = "Beej was here!";
int len, bytes_sent;
...
len = strlen(msg);
bytes_sent = send(sockfd, msg, len, 0);
```
## recv()
```
int recv(int sockfd, void *buf, int len, int flags);
```
sockfd это дескриптор сокета для чтения,
buf это буфер куда читать,
len это максимальная длина буфера,
flags can опять может быть установлен в 0 (см. man страницу recv().)
recv() возвращает действительное количество записанных в буфер байтов или -1 при
ошибке ( и соответственно установив errno ).
Погодите! recv() может возвращать 0. Это означает, что удалённая сторона закрыла
для вас подключение! Это способ сказать вам об этом.