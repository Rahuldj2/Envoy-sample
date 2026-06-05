# Envoy Sample Project

A minimal setup to understand how Envoy works as a proxy.

## Architecture

```
You  →  Envoy (:10000)  →  Backend (:8080)
              ↓
        Admin UI (:9901)
```

## How to run

```bash
docker compose up --build
```

## Try it

**Send a request through Envoy:**
```bash
curl http://localhost:10000/hello
```

**Check the Envoy admin dashboard** (tons of stats and config info):
```
http://localhost:9901
```

**Useful admin endpoints:**
```bash
curl http://localhost:9901/clusters        # upstream cluster health
curl http://localhost:9901/stats           # all metrics
curl http://localhost:9901/config_dump     # full live config
```

## Key concepts in envoy.yaml

| Concept | What it does |
|---|---|
| **listener** | Where Envoy accepts incoming connections (port 10000) |
| **filter chain** | Chain of network/HTTP filters applied to each connection |
| **HttpConnectionManager** | HTTP-aware filter that handles routing |
| **route_config** | Maps URL paths to upstream clusters |
| **cluster** | Defines the upstream service(s) Envoy forwards to |
| **admin** | Built-in management API (port 9901) |
