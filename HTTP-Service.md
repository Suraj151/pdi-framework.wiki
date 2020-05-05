# HTTP Service

This service provide HTTP client request ability to application. Arduino http client library is used as member of this service. 

#### members of service
```c
/**
 * @var	HTTPClient  client
 */
HTTPClient client;

/**
 * @var	char array  host
 */
char host[HTTP_HOST_ADDR_MAX_SIZE];

/**
 * @var	int|80  port
 */
int port=80;
```