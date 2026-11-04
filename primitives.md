# Primitives

Foundational contracts that appear across three or more subsystems. These two pages are worth reading before touching anything that spans the renderer, Electron host, and sidecar.

- [Session identity](primitives--session-identity): `appSessionId`, `parentAppSessionId`, `childSessionId`, `providerSessionId`, and the generation/revalidation rules that keep racing work from mutating the wrong session.
- [Autonomy and modes](primitives--autonomy-and-modes): the canonical autonomy levels (`off`, `low`, `medium`, `high`), the product names behind them, the `auto`/`spec`/`agi` interaction modes, and how each provider maps them.
