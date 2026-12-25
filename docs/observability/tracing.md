# Distributed trace propagation

The API Gateway and downstream services use Micrometer Tracing with Brave and report spans to
Zipkin. Config Server serves the shared
`ecomera-config-server/src/main/resources/config/application.yml` to its clients, which sets
100% development sampling, B3 propagation, and the Zipkin endpoint. The endpoint uses the
`ZIPKIN_URL` environment variable and defaults to
`http://localhost:9411/api/v2/spans` for services running on the host. Services running inside
the Compose network must resolve `ZIPKIN_URL` to
`http://zipkin:9411/api/v2/spans`.

## Trace and span identifiers

- A **trace** represents one request or operation across services and is identified by a
  `traceId`.
- A **span** represents one operation, such as handling an HTTP request, making a Feign call,
  publishing a Kafka record, or consuming it. Each span has its own `spanId`.
- A child span records its caller's ID as `parentSpanId`. The root span has no parent.

Within one trace, spans share the same `traceId`, while their `spanId` and `parentSpanId` values
describe the parent-child path. A Kafka consumer may execute later and on another thread, but
the producer's context is carried in the record headers so the consumer span can continue the
trace.

## Propagation path

```text
Client
  -> API Gateway (WebFlux server span)
  -> cart-service (WebMVC server span)
  -> product-service (Feign client + WebMVC server spans)

order-service or payment-service
  -> Kafka producer span (ecomera.notifications)
  -> notification-service Kafka consumer span
```

For synchronous HTTP and Feign calls, tracing instrumentation extracts the incoming B3 context
and injects it into the outgoing request. B3 carries the `traceId`, current `spanId`, parent
relationship, and sampling decision. B3 can be represented as the single `b3` header or as
multi-headers such as `X-B3-TraceId`, `X-B3-SpanId`, `X-B3-ParentSpanId`, and `X-B3-Sampled`.

For Kafka, Spring Kafka's producer and listener observations extract/inject the same tracing
context through Kafka record headers. Producer observation is enabled for both order-service and
payment-service; listener observation is enabled for notification-service. The notification
payload itself does not need to contain trace identifiers.

## Verify in Zipkin

1. Start Zipkin and the Kafka broker with `docker compose up -d zipkin kafka` from
   `ecomera-infrastructure`, then start the Config Server and the services.
2. Check Config Server's `/{application}/default` response for an affected service, for example
   `/ecomera-api-gateway/default` or `/ecomera-payment-service/default`. Confirm it includes the
   shared `management.tracing` and `management.zipkin.tracing` properties; the payment and order
   responses should also include `spring.kafka.template.observation-enabled=true`, and notification
   should include `spring.kafka.listener.observation-enabled=true`.
3. Send a request through the Gateway that exercises the cart-to-product Feign call. Search
   Zipkin for the trace and confirm the gateway, cart, Feign, and product spans share a
   `traceId` with the expected parent-child relationships.
4. Trigger an order or payment action that publishes to `ecomera.notifications`. Find the
   producer and notification consumer spans and confirm that the consumer carries the producer
   trace context.
5. If spans are missing, confirm each service loaded Config Server's shared config, the Zipkin
   endpoint is reachable from that service's network, and Kafka producer/listener observation is
   enabled.

Sampling is set to `1.0` in the shared development configuration so every trace is recorded.
Choose a lower rate for production traffic as appropriate.
