<h1>AegisProof-mini</h1>

<p>
  <strong>A minimal, auditable Groth16 reference implementation.</strong>
</p>

<p>
  AegisProof-mini is a small reference implementation of a zero-knowledge
  proof system designed to demonstrate a clear and auditable trust boundary.
  It proves knowledge of a secret without revealing the secret itself.
</p>

<h2>Project Overview</h2>

<p>
  The core circuit proves the following statement:
</p>

<p>
  <code>commitment = Poseidon(secret)</code>
</p>

<p>
  The prover knows the private value <code>secret</code>, while the verifier
  receives only the public <code>commitment</code> and a Groth16 proof.
</p>

<h2>Architecture</h2>

<pre>
Private secret
      │
      ▼
┌───────────────┐
│ Circom Circuit│
│    Poseidon   │
└───────┬───────┘
        │
        ▼
   commitment
        │
        ▼
┌───────────────┐
│    Prover     │
│   Groth16     │
└───────┬───────┘
        │
        ▼
      Proof
        │
        ▼
┌───────────────┐
│   Verifier    │
│    Groth16    │
└───────┬───────┘
        │
        ▼
   Sepolia
</pre>

<h2>Core Parameters</h2>

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Proof system</td>
      <td>Groth16</td>
    </tr>
    <tr>
      <td>Curve</td>
      <td>BN254</td>
    </tr>
    <tr>
      <td>snarkjs curve identifier</td>
      <td><code>bn128</code></td>
    </tr>
    <tr>
      <td>Circuit constraints</td>
      <td>415</td>
    </tr>
    <tr>
      <td>Wires</td>
      <td>417</td>
    </tr>
    <tr>
      <td>Private inputs</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Public inputs</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Public signal</td>
      <td><code>commitment</code></td>
    </tr>
    <tr>
      <td>Commitment function</td>
      <td>Poseidon</td>
    </tr>
    <tr>
      <td>Witness storage</td>
      <td>Memory-only</td>
    </tr>
    <tr>
      <td>HTTP API</td>
      <td>None</td>
    </tr>
    <tr>
      <td>License</td>
      <td>GPL-3.0-or-later</td>
    </tr>
  </tbody>
</table>

<p>
  The deployed verifier is used to verify Groth16 proofs on Sepolia.
</p>

<h2>Verification Layers</h2>

<table>
  <thead>
    <tr>
      <th>Layer</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circuit</td>
      <td>Defines the statement being proved.</td>
    </tr>
    <tr>
      <td>Groth16</td>
      <td>Generates and verifies zero-knowledge proofs.</td>
    </tr>
    <tr>
      <td>Artifact integrity</td>
      <td>Detects modification of circuit and proving artifacts.</td>
    </tr>
    <tr>
      <td>Authenticity</td>
      <td>Optional ML-DSA-87 authenticity layer for artifact metadata.</td>
    </tr>
    <tr>
      <td>Solidity verifier</td>
      <td>Provides on-chain Groth16 verification.</td>
    </tr>
    <tr>
      <td>Sepolia</td>
      <td>Provides a public testnet verification environment.</td>
    </tr>
  </tbody>
</table>

<h2>Security Model</h2>

<p>
  AegisProof-mini is intentionally designed around explicit trust boundaries.
</p>

<ul>
  <li>
    The secret is a private circuit input and is not included in the proof
    envelope.
  </li>
  <li>
    The commitment is the only public circuit input.
  </li>
  <li>
    Witness data is kept in memory during normal proof generation.
  </li>
  <li>
    Circuit and proving artifacts are protected by SHA-256 integrity checks.
  </li>
  <li>
    Verification fails closed when artifact integrity checks fail.
  </li>
  <li>
    The Solidity verifier checks the expected public-input structure.
  </li>
  <li>
    Sepolia tooling rejects unexpected chain IDs before state-changing
    operations.
  </li>
  <li>
    Secrets and RPC credentials are excluded from deployment metadata and
    logs.
  </li>
</ul>

<h2>Sepolia Deployment</h2>

<p>
  AegisProof-mini includes an experimental Solidity verifier deployed to the
  Ethereum Sepolia testnet.
</p>

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Network</td>
      <td>Ethereum Sepolia</td>
    </tr>
    <tr>
      <td>Chain ID</td>
      <td>11155111</td>
    </tr>
    <tr>
      <td>Verifier</td>
      <td><code>0x6a8Ae56aDd6ba2ea0CDCD9Fe64203C610621b790</code></td>
    </tr>
    <tr>
      <td>Groth16 verification</td>
      <td>On-chain</td>
    </tr>
  </tbody>
</table>

<p>
  The deployed verifier is intended for verification experiments and
  reproducibility testing. It does not provide the full artifact-integrity or
  ML-DSA authenticity layer on-chain.
</p>

<h2>Wiki Pages</h2>

<ul>
  <li>
    <a href="Circuit%E2%80%90Specification">
      Circuit Specification
    </a>
    — Circuit inputs, constraints, witness handling, and security properties.
  </li>
<li>
  <a href="https://github.com/zenoamo/AegisProof-mini/wiki/Groth16-%26-Key-Management">
    Groth16 &amp; Key Management
  </a>
  — Proving keys, verification keys, and trusted setup.
</li>
<li>
  <a href="https://github.com/zenoamo/AegisProof-mini/wiki/Artifact%E2%80%90Integrity">
    <strong>Artifact Integrity</strong>
  </a>
  — SHA-256 manifests and integrity verification.
</li>
<li>
  <a href="https://github.com/zenoamo/AegisProof-mini/wiki/Solidity-Verifier---Sepolia-Deployment">
    <strong>Solidity Verifier</strong>
  </a>
  — On-chain Groth16 verification.
</li>
  <li>
    <strong>Sepolia Deployment</strong>
    — Deployment records, verification transactions, and network safeguards.
  </li>
  <li>
    <strong>Testing &amp; CI</strong>
    — Positive, negative, tamper, integrity, and security checks.
  </li>
  <li>
    <strong>Security Model</strong>
    — Trust boundaries, threat assumptions, and known limitations.
  </li>
  <li>
    <strong>Reproducibility</strong>
    — Build inputs, artifact hashes, and verification procedures.
  </li>
  <li>
    <strong>Troubleshooting</strong>
    — Common development and verification issues.
  </li>
</ul>

<h2>Repository Structure</h2>

<pre>
src/
├── prover/
├── verifier/
├── integrity/
├── authenticity/
└── cli/

experimental/
└── sepolia/

artifacts/
├── main.wasm
├── main.r1cs
├── mini.zkey
└── verification key

docs/
└── project documentation
</pre>

<h2>Testing</h2>

<p>
  The project includes positive, negative, tamper, integrity, authenticity,
  key-binding, and Sepolia verification tests.
</p>

<pre>
npm test
npm run keys:check
npm run integrity
npm run sepolia:test
</pre>

<h2>Known Limitations</h2>

<ul>
  <li>
    The current trusted setup uses a single-contributor ceremony and is not a
    production MPC ceremony.
  </li>
  <li>
    The deployed Solidity verifier verifies Groth16 proofs but does not
    reproduce the full off-chain artifact-integrity pipeline.
  </li>
  <li>
    The current circuit proves only knowledge of a secret corresponding to a
    Poseidon commitment.
  </li>
  <li>
    The CLI <code>--secret</code> option may expose the secret through the
    operating system process list depending on the execution environment.
  </li>
</ul>

<h2>Design Principle</h2>

<blockquote>
  Keep trust boundaries explicit and auditable.
</blockquote>

<p>
  AegisProof-mini intentionally favors a small implementation, explicit
  invariants, reproducible artifacts, and clearly documented security
  assumptions over feature breadth.
</p>

<hr>

<p>
  <strong>AegisProof-mini</strong><br>
  Minimal, auditable Groth16 reference implementation.
</p>

<p>
  <em>Keep trust boundaries explicit. Keep proofs verifiable. Keep secrets private.</em>
</p>

<p>
  GPL-3.0-or-later
</p>
