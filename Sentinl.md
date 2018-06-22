# Sentinl

This page describes how to add [Sentinl](https://github.com/sirensolutions/sentinl) plugin to docker-elk.

### Install plugin

Add following line to Kibana Dockerfile.

```
RUN kibana-plugin install https://github.com/sirensolutions/sentinl/releases/download/tag-{release}/sentinl-{release}.zip
```
[Sentinl releases table](https://github.com/sirensolutions/sentinl/releases)

### Sentinl with SerachGuard

If you want to use docker-elk with Sentinl and SearchGuard, an extra [security configuration](https://docs.search-guard.com/latest/search-guard-sentinl) is required.




