# Homomorphic Voting System

A browser-based voting demo that encrypts each vote with a simplified Paillier-style
scheme before storing it, and hides the tally behind a password gate.

## Features

- Cast a vote for one of three candidates (Elephant, Deer, AARZOO)
- Each vote is encrypted with a Paillier-style public key `(n, g)` plus a random nonce `r`
- Encrypted ciphertexts are collected in the browser
- Results are only revealed after entering the access password

## Files

| File | Purpose |
|------|---------|
| `final.html` | Page markup and voting buttons |
| `final.css` | Styling for the voting card |
| `final.js` | Encryption, vote casting, and result logic |

## Running it

No build step and no dependencies. Clone the repo and open the page:

```bash
git clone https://github.com/<your-username>/homomorphic-voting-system.git
cd homomorphic-voting-system
open final.html      # macOS
# start final.html   # Windows
# xdg-open final.html  # Linux
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/final.html
```

## How the encryption works

The Paillier cryptosystem is a partially homomorphic scheme: multiplying two
ciphertexts corresponds to adding the underlying plaintexts, which means a tally
can in principle be computed without ever decrypting an individual vote.

This project implements the encryption step as:

```
c = (g^m * r^n) mod n²
```

where `m` is the vote value, `(n, g)` is the public key, and `r` is a random
nonce that makes two votes for the same candidate produce different ciphertexts.

## Notes and limitations

This is an educational demo, not a secure voting system:

- The key pair is tiny (`n = 23`) and hardcoded, so the ciphertexts offer no real
  secrecy. Real Paillier uses keys of 2048 bits or more.
- `Math.pow` on JavaScript numbers loses precision well before cryptographic key
  sizes; a real implementation needs big-integer arithmetic.
- `Math.random()` is not a cryptographically secure source of randomness.
- The tally is kept in plaintext in a JavaScript variable, so the homomorphic
  property is demonstrated rather than actually relied on.
- The results password lives in the client-side source and is visible to anyone
  who opens the page.
- `final.html` loads `paillier.js`, which is not part of this repository. The page
  still works without it, since the encryption is implemented inline in `final.js`.

## License

MIT
