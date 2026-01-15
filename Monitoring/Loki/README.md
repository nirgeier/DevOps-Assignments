# Loki

## Overview
Loki is a horizontally-scalable, highly-available, multi-tenant log aggregation system inspired by Prometheus. It is designed to be very cost-effective and easy to operate. It does not index the contents of the logs, but rather a set of labels for each log stream.

## Key Concepts
- **Labels**: Metadata attached to log streams, used for indexing.
- **Promtail**: The agent which ships the contents of local logs to a private Loki instance or Grafana Cloud.
- **LogQL**: Loki's query language.

## Official Documentation
- [Grafana Loki](https://grafana.com/oss/loki/)
