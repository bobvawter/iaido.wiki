This page contains an annotated configuration which was generated using the following bootstrap command. The `iaido --check` option can be used to parse and re-emit a configuration file as new options are added.

The configuration structure is defined in https://pkg.go.dev/github.com/bobvawter/iaido/pkg/config.

```sh
iaido  --config iaido.yaml \
       --bootstrapAddr 127.0.0.1 \
       --bootstrap 26257:127.0.0.1:26258 \
       --bootstrap 26257:127.0.0.1:26259 \
       --bootstrap 26257:127.0.0.1:26260 \
       --bootstrap 8080:127.0.0.3:8080   \
       --bootstrap 8080:127.0.0.4:8080   \
       --bootstrap 8080:127.0.0.5:8080
```

```yaml
# If non-empty, an HTTP server with diagnostic information will be bound to this address.
diagAddr: 127.0.0.1:13013
# An amount of time to wait for connections to finish when an Iaido process is terminated.
gracePeriod: 5s
# The frontends array defines the Iaido listeners.
frontends:
  - backendPool:
        # If non-zero, backends will be placed into tiers automatically.
        # Each tier will contain backends that are all within this duration.
        latencyBucket: 10ms
        # This defines how quickly the connections associated with a backend pool
        # will be affected by any configuration changes.  This acts to "smear" any
        # changes over a period of time.
        maintenanceTime: 30s
        # Each backendPool has one or more tiers of backends defined. If the
        # latencyBucket setting above is non-zero, the tiers will be managed
        # automatically. If latencyBucket is zero, then the operator can
        # explicitly define groupings of backend targets to "fill and spill".
        tiers:
            # dialFailureTimeout sets an upper bound on how long to wait for
            # a connection before marking a backend as disabled.
          - dialFailureTimeout: 1s
            # forcePromotionAfter allows lingering connections to second-, third-, etc.
            # level tiers to be forcefully promoted to a better tier.
            forcePromotionAfter: 0s
            # maxBackendConnections acts on a per-target basis to limit the total
            # number of concurrent connections. A zero value implies no limit.
            #
            # If the limit is reduced to below the current number of connections,
            # excess connections will be pruned over the next maintenanceTime.
            maxBackendConnections: 0
            # Each target associates a port number with one or more hostnames or IP
            # addresses to connect to.
            targets:
              - disabled: false
                # A target may define multiple hostnames or IP addresses. If a
                # hostname resolves to multiple addresses, each address will
                # be treated as a separate entity.
                hosts:
                  - 127.0.0.1
                port: 26258
                proto: TCP
              - disabled: false
                hosts:
                  - 127.0.0.1
                port: 26259
                proto: TCP
              - disabled: false
                hosts:
                  - 127.0.0.1
                port: 26260
                proto: TCP
    # bindAddress controls where the listener binds to.
    # An empty or "0.0.0.0" address will bind to all network interfaces on the host.
    bindAddress: 127.0.0.1:26257
    # idleDuration defines a duration after which connections that have had
    # no traffic will be pruned.
    idleDuration: 1h0m0s
    # rebalanceDuration controls how often the pool latency will be tested.
    rebalanceDuration: 10s
  - backendPool:
        latencyBucket: 10ms
        maintenanceTime: 30s
        tiers:
          - dialFailureTimeout: 1s
            forcePromotionAfter: 0s
            maxBackendConnections: 0
            targets:
              - disabled: false
                hosts:
                  - 127.0.0.3
                  - 127.0.0.4
                  - 127.0.0.5
                port: 8080
                proto: TCP
    bindAddress: 127.0.0.1:8080
    idleDuration: 1h0m0s
    rebalanceDuration: 10s
```