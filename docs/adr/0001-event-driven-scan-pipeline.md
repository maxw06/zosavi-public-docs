# ADR 0001: Event-driven scan pipeline

Status: Accepted

Context: Scans need to be processed asynchronously so uploads stay fast and workloads can burst without blocking the client.

Decision: Use an event/queue-driven pipeline where edge handlers enqueue work for dedicated scan processors.

Consequences: Adds a queueing dependency and retry semantics, but keeps client latency low and lets processors scale independently.
