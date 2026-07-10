# Contributing to PARALLAX

Thank you for your interest in PARALLAX — the autonomous reality reconciliation layer.

## How to contribute

### 1. Fork the repository

```bash
git clone https://github.com/ForgedEmir/Parralax.git
cd Parralax
pnpm install
```

### 2. Create a branch

```bash
git checkout -b feat/your-feature-name
```

### 3. Make your changes

- Follow the existing code style (TypeScript strict mode, Prettier formatting)
- Add tests for new functionality
- Update documentation as needed
- Ensure all existing tests pass: `pnpm verify`

### 4. Commit your changes

Write clear, concise commit messages following conventional commits:

```
feat: add protocol for restaurant order verification
fix: correct confidence threshold in edge case
docs: update use-case map for returns workflow
```

### 5. Open a pull request

- Describe what your PR does and why
- Link any related issues
- Include screenshots for UI or visual changes

## Development guidelines

- **Never bypass deterministic policy.** The model perceives, policy decides.
- **Fixture replay must be declared.** Never present it as live inference.
- **Every action needs a proof.** Idempotent receipts + ledger entries.
- **Document protocols clearly.** Each physical invariant must be unambiguous.

## Questions?

Open an issue or reach out to **emir@makhtsaev.be**.
