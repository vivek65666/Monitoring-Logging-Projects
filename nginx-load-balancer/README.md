# Nginx Reverse Proxy and Load Balancer

Nginx load-balances two copies of the Flask app from `../devops-log-monitoring`, running in Docker Compose.

## Architecture
Client -> Nginx (port 80) -> app1 / app2 (Flask + Gunicorn, port 8080, internal only)

## Run
```bash
docker compose up --build -d
docker compose ps
```

## Tests
- **Load balancing:** `curl -s -o /dev/null -D - localhost/work | grep -i x-upstream` repeated 6 times alternates between the two app containers (round-robin).
- **Status page:** `docker compose exec nginx wget -qO- http://127.0.0.1/nginx_status`
- **Failover:** `docker compose stop app1` -> all requests still return HTTP 200 from app2. Nginx logs `Host is unreachable` for app1 and retries on app2. After `docker compose start app1`, both servers receive traffic again.

## Key configuration
- `upstream` block with two servers
- `max_fails` and `fail_timeout` for passive health checks
- `proxy_next_upstream` to retry failed requests on the other server
- `X-Upstream` response header and custom access log format showing which container served each request
- `stub_status` restricted to localhost

## What I learned
- Round-robin load balancing with Nginx upstreams
- Passive health checks and automatic failover
- Why the first request after a failure is slower (connect timeout before retry)
- Keeping app containers internal and exposing only Nginx

## Screenshots
See the `screenshots/` folder.

## Cleanup
```bash
docker compose down
```
![Nginx load balancing and failover test](screenshots/nginx-load-balancer.webp)
