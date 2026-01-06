# CONNECT-IP Integration Tests

## Running the tests

Building the Docker images:
```sh
make build
```

Running the ping and the HTTP tests:
```sh
make ping
make target=logs_ping copylogs
          
make http
make target=logs_http copylogs

make iperf
make target=logs_iperf copylogs
```
