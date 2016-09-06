> [How To Benchmark HTTP Latency with wrk on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-benchmark-http-latency-with-wrk-on-ubuntu-14-04)

1. Run app on local-box (for example, `192.168.1.6` on port `5000`)
2. `docker-machine ssh`
3. `export APP1_PRIVATE_IP=192.168.1.6`
4. ` docker run --rm williamyeh/wrk -t4 -c10000 -d50s -H 'Host: example.com' --timeout 2s http://$APP1_PRIVATE_IP:5000/api/categories/`