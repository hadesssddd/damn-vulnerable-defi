# Damn Vulnerable DeFi v4 — Soluciones (15/18)

Soluciones desarrolladas y verificadas en **Termux/Android** usando **Foundry 1.10.1**, **solc 0.8.37** y **Slither 0.11.6**.

## Estado: 15/18 resueltos

### Resueltos
01 Unstoppable · 02 Naive Receiver · 03 Truster · 04 Side Entrance · 05 The Rewarder · 06 Selfie · 07 Compromised · 09 Puppet V2 · 10 Free Rider · 11 Backdoor · 12 Climber · 14 Puppet V3 · 15 ABI Smuggling · 16 Shards · 18 Withdrawal

### Bloqueados por limitaciones de entorno (Termux/Android)
- **08 Puppet V1** — `InvalidJump` en bytecode Vyper 0.1.0b4 (`UniswapV1Exchange.json`, CVE-2020-37288)
- **13 Wallet Mining** — `solc 0.8.25` sin binario ARM64 + `SIGSYS` (seccomp Android) + `evm_version = "osaka"` por default en Foundry 1.10.1-dev
- **17 Curvy Puppet** — `InvalidJump` en bytecode Vyper del Curve pool (`get_virtual_price()`)

## Verificación

```bash
forge test
```

Resultado: **31 passed, 4 failed, 0 skipped (35 total)** — los 4 fallos corresponden exclusivamente a los 3 retos bloqueados.

## Estructura

- `test/<challenge>/` — Soluciones de cada reto
- `src/` — Contratos base con pragmas relajados a `^0.8.0`
- Rama de soluciones: `solutions-work`
- Tag de cierre: `v15-18`
