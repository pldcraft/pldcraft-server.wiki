We hope to support efficient world representation, meaning that it'd be generally preferable to support low latency over high throughput. Nevertheless, it may be beneficial to support separate channels for chunk streaming (high throughput) and events/actions (low latency).

LokkoAndreas: Google protobuf?
aolko: compress packets with brotli