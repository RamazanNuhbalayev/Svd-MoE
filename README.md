# PQ-SVD-MoE Prototype Architecture

The diagrams below describe the prototype topology and a request lifecycle. The
cryptographic flow is an architectural target: NIST ML-KEM (formerly Kyber)
provides key encapsulation, while FHE applies only to supported encrypted
operations. The diagrams do not imply that a conventional LLM can perform
general inference directly on arbitrary FHE ciphertext.

## System topology and network mesh

```mermaid
graph TD
    subgraph Client["Industrial input and client edge"]
        Pump["Simulated sucker-rod pump telemetry<br/>Load cell · position · SPM · motor torque"]
        Crypto["Client crypto<br/>NIST ML-KEM key encapsulation · FHE payload"]
        Edge["Client edge<br/>Dilithium signature verification · response decryption"]
        Pump --> Crypto
    end

    subgraph RouterColab["Orchestrator / Router · Google Colab Instance 1 · NVIDIA T4"]
        TunnelServer["WebSocket / WebTransport server<br/>localtunnel endpoint"]
        BlindRouter["FHE Blind Router"]
        Policy["LinUCB / SAC routing policy engine"]
        Aggregator["PoVI consensus aggregator"]
        Validator["Validator sub-process<br/>Cross-node perplexity · output discrepancy · verification proofs"]
        TunnelServer --> BlindRouter
        BlindRouter --> Policy
        Aggregator --> Validator
        Policy --> Aggregator
    end

    subgraph ComputeMesh["Distributed expert mesh · dedicated NVIDIA T4 per instance"]
        E1["Expert 1 · Colab Instance 2<br/>Open-source base LLM, e.g. quantized LLaMA 3 8B · dynamic LoRA<br/>Petroleum / telemetry diagnostics"]
        E2["Expert 2 · Colab Instance 3<br/>Open-source base LLM, e.g. quantized LLaMA 3 8B · dynamic LoRA<br/>Cybersecurity / audit"]
        E3["Expert 3 · Colab Instance 4<br/>Open-source base LLM, e.g. quantized LLaMA 3 8B · dynamic LoRA<br/>Scientific / code"]
        E4["Expert 4 · Colab Instance 5<br/>Open-source base LLM, e.g. quantized LLaMA 3 8B · dynamic LoRA<br/>General validation"]
    end

    Sync["Adapter sources<br/>Hugging Face / Google Drive"]

    Crypto -->|"Encrypted request"| TunnelServer
    Policy -->|"Tunnelled dispatch if selected"| E1
    Policy -->|"Tunnelled dispatch if selected"| E2
    Policy -->|"Tunnelled dispatch if selected"| E3
    Policy -->|"Tunnelled dispatch if selected"| E4
    E1 -->|"Candidate / peer-check output"| Validator
    E2 -->|"Candidate / peer-check output"| Validator
    E3 -->|"Candidate / peer-check output"| Validator
    E4 -->|"Candidate / peer-check output"| Validator
    Validator -->|"Validated result + proof"| Aggregator
    Aggregator -->|"Signed response via tunnel"| TunnelServer
    TunnelServer -->|"Encrypted response"| Edge

    Sync -.->|"Fetch / refresh LoRA adapters"| E1
    Sync -.->|"Fetch / refresh LoRA adapters"| E2
    Sync -.->|"Fetch / refresh LoRA adapters"| E3
    Sync -.->|"Fetch / refresh LoRA adapters"| E4
```

The localtunnel endpoint exposes the router's WebSocket/WebTransport ingress.
The links to the experts represent dispatch and response paths through the
prototype's tunnelled network; each expert can use its own tunnel endpoint as
needed. LinUCB/SAC selects the primary expert, while the validator can compare
that candidate with peer outputs before PoVI aggregation.

## Request sequence and data flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client edge
    participant Tunnel as localtunnel ingress
    participant Router as Router · Colab 1 · T4
    participant Policy as LinUCB / SAC
    participant Expert as Selected expert · Colab 2–5 · T4
    participant Validator as PoVI validator
    participant Peers as Peer experts

    Client->>Client: Read pump telemetry: load cell, position, SPM, torque
    Client->>Client: Encapsulate key with NIST ML-KEM (Kyber); encrypt supported fields with FHE
    Client->>Tunnel: Send encrypted request over WebSocket / WebTransport
    Tunnel->>Router: Forward request through localtunnel
    Router->>Router: FHE Blind Router inspects only supported encrypted routing data
    Router->>Policy: Provide eligible expert metadata and routing context
    Policy->>Policy: Apply LinUCB / SAC policy and select primary expert
    Policy->>Expert: Dispatch request to selected domain expert
    Expert->>Expert: Run base LLM with the fetched domain LoRA adapter
    Expert->>Validator: Return candidate output and evaluation metadata
    Validator->>Peers: Request peer predictions for cross-node validation
    Peers->>Validator: Return peer outputs and perplexity measurements
    Validator->>Validator: Compute perplexity and output discrepancy scores
    Validator->>Validator: Produce verification proof and peer-prediction score
    Validator->>Router: Submit verified candidate and proof
    Router->>Router: PoVI consensus aggregation
    Router->>Router: Sign response with Dilithium
    Router->>Tunnel: Return signed, client-encrypted response
    Tunnel->>Client: Forward response through localtunnel
    Client->>Client: Verify Dilithium signature and decrypt response at the edge
```

FHE routing and expert inference require compatible implementations and key
handling; this flow distinguishes encrypted transport/routing from the model's
inference operation rather than claiming generic FHE support inside a base LLM.

## ASCII high-level architecture

```text
  INDUSTRIAL INPUT / CLIENT EDGE
  Sucker-rod pump telemetry
  (load cell, position, SPM, motor torque)
          |
          v
  [NIST ML-KEM key setup + FHE-supported encryption]
          |
          | encrypted request / signed encrypted response
          v
  +-------------------------------------------------------+
  | ORCHESTRATOR — Google Colab Instance 1 (NVIDIA T4)    |
  |                                                       |
  | localtunnel -> WebSocket / WebTransport server       |
  |                     |                                 |
  |              FHE Blind Router                         |
  |                     |                                 |
  |             LinUCB / SAC policy                       |
  |                     |                                 |
  |             PoVI consensus aggregator <--- Validator |
  +---------------------|-------------------------^-------+
                        | dispatch                 | scores,
                        |                           | proof
                        v                           |
  +--------------------- DISTRIBUTED MESH ---------+
  |                                                    |
  | Instance 2 · T4       Instance 3 · T4             |
  | Petroleum / telemetry Cybersecurity / audit      |
  | base LLM + LoRA        base LLM + LoRA             |
  |            \            /                          |
  |             \          /                           |
  |              Cross-node validation                 |
  |             /          \                           |
  |            /            \                          |
  | Instance 4 · T4       Instance 5 · T4             |
  | Scientific / code     General validation          |
  | base LLM + LoRA        base LLM + LoRA             |
  +----------------------------------------------------+
                ^                         |
                | adapter fetch / refresh | peer outputs
  +-------------+-------------------------v-------------+
  | Hugging Face / Google Drive      Perplexity,        |
  | dynamic lightweight LoRA        discrepancy scores,|
  | adapters                         verification proof|
  +-----------------------------------------------------+

  Response path: PoVI result -> Dilithium signature -> localtunnel
                -> client edge verifies signature and decrypts
```
