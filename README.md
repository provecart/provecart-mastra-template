# ProveCart pre-payment check — Mastra example

Two Mastra tools gate an agent's checkout on a ProveCart
conformity check: `create-checkout-mandate` captures the
customer's instructions as a signed mandate, and
`check-cart-before-payment` compares the built cart to it,
returning proceed / fix (with the exact corrections) / escalate.
`checkout-agent.ts` wires both into an Agent whose instructions
forbid reporting success on anything but proceed.

```bash
npm i @mastra/core @ai-sdk/openai zod
PROVECART_API_KEY=<your trial or integrator key>
```

ProveCart never holds or moves money; every check leaves a sealed
evidence record. Published by ProveCart, a verification service
for agent commerce based in the Bay Area. Patent pending.


### Free live verification credentials

With the owner's approval to enroll and accept the terms, request `POST https://api.provecart.com/agents/onboard?src=mastra-template` with JSON `{"agent_name":"My agent","accepts_terms":true}`. Save the returned `api_key` securely as `PROVECART_API_KEY` and reuse it. The trial offers 25 lifetime rules-only transaction checks and stops at the limit, with no automatic overage charges. See the [live verification quickstart](https://github.com/provecart/provecart/blob/main/docs/live-verification.md) for a standard-library Python demo, usage checks and safe verdict routing. An exam key cannot authorize transaction checks. Any external model-provider usage is subject to its own pricing.
