```
#include <iostream>
#include <cstring>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>

class Server {
public:
  Server(int port, int backlog) : port(port), backlog(backlog) {}

  void start() {
    int server_fd, client_fd;
    struct sockaddr_in address;
    int opt = 1;
    int addrlen = sizeof(address);
    char buffer[BUFFER_SIZE] = {0};

    // Creating socket file descriptor
    if ((server_fd = socket(AF_INET, SOCK_STREAM, 0)) == 0) {
      perror("socket failed");
      exit(EXIT_FAILURE);
    }

    // Forcefully attaching socket to the port
    if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR | SO_REUSEPORT, &opt, sizeof(opt))) {
      perror("setsockopt");
      exit(EXIT_FAILURE);
    }
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(port);

    // Forcefully attaching socket to the port
    if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
      perror("bind failed");
      exit(EXIT_FAILURE);
    }
    if (listen(server_fd, backlog) < 0) {
      perror("listen");
      exit(EXIT_FAILURE);
    }
    if ((client_fd = accept(server_fd, (struct sockaddr *)&address, (socklen_t*)&addrlen)) < 0) {
      perror("accept");
      exit(EXIT_FAILURE);
    }
    int valread = read(client_fd, buffer, BUFFER_SIZE);
    std::cout << "Request: " << buffer << std::endl;
    char *response = "HTTP/1.1 200 OK\n\n<html><body><h1>Hello World</h1></body></html>";
    send(client_fd, response, strlen(response), 0);
    std::cout << "Response sent" << std::endl;
  }

private:
  const int BUFFER_SIZE = 1024;
  int port;
  int backlog;
};

int main() {
  Server server(8080, 5);
  server.start();
  return 0;
}
```