Here is a **minimal, clean, production-style `README.md`** tailored exactly for your **Anchor Token Vault program**.
You can copy-paste this directly.

---

# Token Vault (Solana + Anchor)

## Contract Summary
This program implements a secure SPL Token Vault on Solana using Anchor.
A Program Derived Address (PDA) owns a vault token account, ensuring that only
the vault owner can withdraw deposited tokens. Users can deposit SPL tokens
into the vault, while withdrawals are restricted to the vault owner.

Key properties:
- PDA-controlled token custody
- Owner-only withdrawals
- Mint-safe deposits and withdrawals
- No redundant balance storage (SPL token account is source of truth)

---

## How to Build & Test

### Prerequisites
- Rust (stable)
- Solana CLI
- Anchor CLI

### Build
```bash
anchor build
````

### Local Test Validator

```bash
solana-test-validator
```

### Deploy (Localnet)

```bash
anchor deploy
```

### Run Tests

```bash
anchor test
```

---

## State & Flows

### State

**Vault Account**

* `owner: Pubkey` — Owner authorized to withdraw
* PDA derived using: `["vault", owner_pubkey]`

**Vault Token Account**

* SPL token account
* Owned by vault PDA
* Holds deposited tokens

---

### Flows

#### Initialize

* Creates vault PDA
* Creates vault token account
* Sets vault owner

#### Deposit

* User transfers SPL tokens to vault token account
* Mint of user token must match vault mint
* Any user can deposit

#### Withdraw

* Only vault owner can withdraw
* Vault PDA signs CPI transfer
* Tokens transferred to owner's token account

---

## Known Limitations

* Single-token vault per owner
* No time-lock or withdrawal delay
* No emergency pause or freeze
* No event emission (logs only)
* Not audited

---

## License

MIT

