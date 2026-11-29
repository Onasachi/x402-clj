# x402-clj

x402 payments for Clojure. Charge AI agents and other clients for an HTTP
endpoint in stablecoins, or pay x402 APIs from Clojure, with spending limits
built in.

> **Status: planning.** Nothing is released yet. This README is the design and
> the 2027 roadmap. The API below is a sketch and will change.

## What x402 is

[x402](https://github.com/x402-foundation/x402) is an open standard, maintained
by the x402 Foundation, for paying for an HTTP request with a stablecoin:

1. The client requests a resource.
2. The server answers `402 Payment Required` with its price: the amount, the
   token, the network and who to pay.
3. The client signs a payment for that price and retries the request with it.
4. The server checks the payment with a facilitator and serves the request,
   and the facilitator settles the payment on-chain.

There are reference SDKs for TypeScript, Python and Go. Clojure has none. As of
November 2026, Clojars has no x402 library, and the Java SDK in the x402
repository is a `1.0.0-SNAPSHOT` servlet filter that speaks only version 1 of
the protocol.

## What x402-clj will do

- **Sell.** Ring middleware reads a route's price from Reitit route data or a
  plain map. It answers 402 with the price, verifies the payment, and settles
  it only after the handler succeeds. A Pedestal interceptor does the same.
- **Buy.** A client for clj-http, hato and the JDK's `HttpClient` pays a 402
  and retries, within limits per request, per day and per payee.
- **Speak both versions.** x402 version 2, with version 1 still accepted,
  tested against the official TypeScript SDK in both directions.
- **Leave cryptography to a proven library.** Signing (secp256k1 and EIP-712)
  uses web3j's crypto module. x402-clj doesn't implement its own.

## A sketch of the API

Selling, with Reitit:

```clojure
(require '[reitit.ring :as ring]
         '[x402.ring :as x402])

(def app
  (ring/ring-handler
   (ring/router
    [["/forecast" {:get {:handler    forecast
                         :x402/price {:usd "0.001" :networks [:base :celo]}}}]]
    {:data {:middleware [(x402/middleware {:pay-to      "0x…"
                                           :facilitator "https://facilitator.example"})]}})))
```

Buying:

```clojure
(require '[x402.client :as client])

(def pay
  (client/create {:signer (client/key-signer (System/getenv "AGENT_KEY"))
                  :limits {:per-request "0.01" :per-day "5.00"}
                  :payees #{"0x…"}}))

(client/request pay {:method :get :url "https://api.example.com/forecast"})
;; Pays a 402 within the limits and retries the request.
;; A price over a limit is refused before anything is signed.
```

## Roadmap for 2027

One milestone every two months:

| Months | Milestone |
|---|---|
| Jan–Feb | The protocol as Clojure data: version 2 messages with version 1 accepted, Malli schemas, header encoding, and a facilitator client (verify, settle, supported). First release on Clojars. |
| Mar–Apr | Selling: the Ring middleware and the Pedestal interceptor. |
| May–Jun | Buying: the client, with limits per request, per day and per payee. |
| Jul–Aug | Payment methods and networks: tokens that pay by EIP-3009, such as USDC, and by Permit2. Base and Celo first, then any EVM network a facilitator supports. |
| Sep–Oct | Compatibility: tests against the official TypeScript SDK in both directions, property-based tests (test.check) for parsing and limits, and examples: a paid Reitit API, an agent that pays it, and paid tools for a Clojure MCP server. |
| Nov–Dec | 1.0: a docs site, a guide to adding x402 to an existing Clojure service, and fixes from feedback. |

## Feedback

The API isn't settled. If you'd use x402-clj, please open an issue saying what
you'd charge for or pay for, and which stack you'd use it with.

## License

MIT. See [LICENSE](LICENSE).
