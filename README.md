# Common Time

**English** | [日本語](./README.ja.md)

Common Time (hereinafter referred to as CT) is a verifiable time-position specification based on blockchain block height.

- **Common time position**: By using CT, users referencing the same reference blockchain, profile, and specification can derive the same time position from the same block.
- **Across various blockchains**: Not tied to a specific blockchain, it can reference different blockchains depending on the profile.
- **Independent of real time**: CT provides a time position based on blockchain progression rather than real-world times such as UTC.

### Notes

- CT does not accurately represent elapsed real-world time.
- It is affected by block generation stoppages, delays, fluctuations, and reorganizations.
- CT is not a substitute for UTC. UTC is a time scale for representing real-world time and serves a different purpose than CT.

## Specification

[See specification](specification/README.md)

> [!NOTE]
> - This project is experimental and has not reached a stable specification.
> - Since the specifications are written based on the Japanese version, the English version will be provided after the specifications are finalized.

## Documents

- [ADR](docs/adr/README.md)
- [Guidelines](docs/guidelines/README.md)

## Roadmap

- [x] Write CT-0001
- [x] Write CT-0002
- [x] Design CT-0003 and the standard unit system
- [ ] Evaluate the readability and writability of the unit system, and finalize the rationale for its coefficients
- [ ] CT-0004: Design the notation
- [ ] CT-0005: Define the elements required for profiles
- [ ] Create concrete profiles (e.g., Bitcoin, Ethereum)
- [ ] CT-0006: Establish the versioning and governance policy
- [ ] Create the reference implementation
- [ ] Translate the specifications into English

## License

| Material | Scope | License |
| :--- | :--- | :--- |
| Reference implementations | `reference-implementation/` | [MIT](LICENSE) |
| Specifications and documentation | `README*.md` `specification/` `docs/` | [CC BY 4.0](LICENSE-DOCUMENTATION) |
