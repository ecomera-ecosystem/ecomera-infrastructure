# Distributed trace propagation

Ecomera uses Micrometer Tracing with Brave and reports spans to Zipkin. The Config Server serves
shared tracing defaults from `src/main/resources/config/application.yml`; its native search path is
`classpath:/config`. Service-specific configuration enables Kafka producer observations for
order-service and payment-service, and listener observations for notification-service.

Set `ZIPKIN_URL` to a reachable Zipkin collector endpoint. Use
`http://localhost:9411/api/v2/spans` when services run on the host, or
`http://zipkin:9411/api/v2/spans` when they run on the Compose network. Restart the Config Server
and its clients after changing the served configuration so each service loads the new settings.

## Identifiers

- A **trace** represents one request or operation and has a `traceId`.
- A **span** represents one operation and has a `spanId`.
- A child span records its caller in `parentSpanId`; the root span has no parent.

Synchronous HTTP and Feign calls propagate the active context in B3 headers. With the configured
B3 propagation, the outgoing request carries the trace and span identifiers (and the sampling
decision), allowing the next service to continue the trace.

Feign clients need the `feign-micrometer` dependency and Micrometer observation capability enabled.
The cart, order, and payment services are configured as Feign callers; the target WebMVC service
extracts the propagated B3 context.

Kafka is an asynchronous boundary. The observed Kafka template writes trace context to Kafka
record headers, and the observed listener extracts it when consuming the record. The notification
payload does not need trace identifiers. Check the trace ID and producer/consumer span relationship
in Zipkin to confirm the runtime behavior.

## Propagation paths

A Gateway request that exercises cart-service and its product-service Feign call should produce a
trace containing the Gateway, cart-service, Feign client, and product-service spans:

```text
Client -> API Gateway -> cart-service -> Feign -> product-service
```

An order or payment action that emits a notification should produce Kafka producer and consumer
spans:

```text
order-service or payment-service -> Kafka -> notification-service
```

Each separate client HTTP request normally starts its own trace. A full shopping session made up
of several independent requests is not expected to appear as one trace.

## Verify in Zipkin

1. Start Zipkin and Kafka. Confirm the Config Server and affected services can reach them.
2. Restart the Config Server and services so they load the issue branch configuration.
3. Make one Gateway request that exercises the cart-to-product Feign call. Open that trace and
   confirm the Gateway, cart, Feign, and product spans share a `traceId`.
4. Trigger an order or payment action that publishes to `ecomera.notifications`. Inspect the
   producer and notification consumer spans, including their trace ID and parent relationship.
5. If a service is missing, confirm it loaded the Config Server's shared configuration, has
   sampling enabled, and can reach the configured Zipkin endpoint. For Kafka, confirm template
   and listener observations are enabled and inspect the record headers for B3 context.
