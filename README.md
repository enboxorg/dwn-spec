# Enbox Decentralized Web Node Specification

### Specification

Latest Draft: https://dwn-spec.pages.dev

### Conformance Artifacts

- **JSON Schemas (Draft 2020-12):** [`schemas/json-schemas/`](./schemas/json-schemas/)
- **Conformance Test Vectors:** [`test-vectors/`](./test-vectors/)

### Companion Specifications

- **DWN Sync Protocol**: https://dwn-sync-spec.pages.dev (`enboxorg/dwn-sync-spec`)
- **DWN Transport Protocol**: https://dwn-transport-spec.pages.dev (`enboxorg/dwn-transport-spec`)
- **Enbox Connect Protocol**: https://web5-connect-spec.pages.dev (`enboxorg/web5-connect-spec`)

### Implementation

| Implementer | Language   | Repo                                                                     | Environments |
| ----------- | ---------- | ------------------------------------------------------------------------ | ------------ |
| Enbox       | TypeScript | [enboxorg/enbox](https://github.com/enboxorg/enbox) (`packages/dwn-sdk-js`) | Server, Web  |

### Development

This spec is built using [Spec-Up](https://github.com/nickreserved/spec-up), a tool for generating W3C-style spec documents from Markdown.

```bash
npm install
npm run edit    # live-reload dev server
npm run render  # one-shot build
```

The rendered spec is output to `spec/index.html`.
