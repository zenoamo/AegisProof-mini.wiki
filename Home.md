<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AegisProof-mini</h1><p><strong>A minimal, auditable Groth16 zero-knowledge proof reference implementation.</strong></p><p>AegisProof-mini is a small reference implementation for proving knowledge of a private secret without revealing the secret itself.</p><p>The project combines:</p><ul><li><p><strong>Circom</strong> circuit constraints</p></li><li><p><strong>Groth16</strong> zero-knowledge proofs</p></li><li><p><strong>BN254 / bn128</strong></p></li><li><p><strong>Poseidon</strong> commitment</p></li><li><p>deterministic cryptographic artifact integrity checks</p></li><li><p>optional <strong>ML-DSA-87</strong> artifact authenticity</p></li><li><p>Solidity verification</p></li><li><p>Ethereum <strong>Sepolia</strong> integration</p></li></ul><p>The project intentionally keeps the core implementation small and explicit so that the proof flow, trust boundaries, artifact handling, and on-chain verification can be inspected independently.</p><hr><h2>What Does AegisProof-mini Prove?</h2><p>The circuit uses one private input:</p><pre><code class="language-text">secret
</code></pre><p>and one public input:</p><pre><code class="language-text">commitment
</code></pre><p>The core constraint is:</p><pre><code class="language-text">commitment = Poseidon(secret)
</code></pre><p>A prover can therefore demonstrate knowledge of a secret that corresponds to a public commitment without revealing the secret.</p><p>The proof does <strong>not</strong> reveal the secret.</p><hr><h2>High-Level Architecture</h2><pre><code class="language-text">                 Private
                  secret
                    │
                    ▼
             ┌─────────────┐
             │   Circom    │
             │   Circuit   │
             └──────┬──────┘
                    │
                    │ Poseidon(secret)
                    ▼
              commitment
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
      Groth16              public input
       prover              commitment
          │                   │
          └─────────┬─────────┘
                    ▼
                  proof
                    │
                    ▼
             ┌─────────────┐
             │  Verifier   │
             │  BN254      │
             └──────┬──────┘
                    │
                    ▼
              verification
                    │
                    ▼
             Sepolia / Solidity
</code></pre><p>The private witness remains in memory during proving and is not included in the proof envelope.</p><hr><h2>Core Parameters</h2>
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


<p>The deployed verifier is used for Groth16 verification.</p><p>The on-chain verifier does <strong>not</strong> independently verify:</p><ul><li><p>SHA-256 artifact manifests</p></li><li><p>ML-DSA-87 artifact signatures</p></li><li><p>local proving-key integrity</p></li></ul><p>Those responsibilities remain outside the Solidity verifier boundary.</p><p>Sepolia integration tests include positive and negative verification cases and read-only deployment consistency checks.</p><hr><h2>Security Philosophy</h2><p>AegisProof-mini follows a simple principle:</p><blockquote><p><strong>Keep trust boundaries explicit.</strong></p></blockquote><p>The project distinguishes between:</p><ol><li><p>circuit correctness</p></li><li><p>proving-key / verification-key binding</p></li><li><p>artifact integrity</p></li><li><p>artifact authenticity</p></li><li><p>local proof verification</p></li><li><p>on-chain proof verification</p></li><li><p>deployment identity</p></li></ol><p>A successful check at one layer does not automatically imply that the other layers are trustworthy.</p><p>For example:</p><blockquote><p>A valid on-chain Groth16 proof does not by itself establish the authenticity of the local artifact distribution.</p></blockquote><p>Likewise:</p><blockquote><p>An authentic artifact manifest does not by itself prove that a submitted proof is valid.</p></blockquote><p>This separation is intentional.</p><hr><h2>Testing</h2><p>The main validation commands are:</p><pre><code class="language-bash">npm test
npm run sepolia:test
npm run keys:check
npm run integrity
</code></pre><p>The project also uses GitHub Actions for continuous validation and security analysis.</p><p>Current security-related automation includes:</p><ul><li><p>standard CI</p></li><li><p>CodeQL analysis</p></li><li><p>cryptographic/security checks</p></li><li><p>artifact integrity validation</p></li></ul><hr><h2>Trusted Setup</h2><p>The current Groth16 proving setup is a <strong>single-contributor development ceremony</strong>.</p><p>This is an explicit project limitation.</p><p>It should not be interpreted as a production-grade multi-party trusted setup or a trustless ceremony.</p><p>The project documents this limitation rather than treating the current setup as stronger than it is.</p><hr><h2>Repository Structure</h2><pre><code class="language-text">AegisProof-mini/
├── circuits/
├── src/
│   ├── prover/
│   ├── verifier/
│   ├── integrity/
│   ├── authenticity/
│   └── cli/
├── artifacts/
├── experimental/
│   └── sepolia/
├── scripts/
├── docs/
├── tests/
└── .github/
    └── workflows/
</code></pre><p>The <code inline="">experimental/sepolia/</code> area contains the Solidity and Ethereum integration layer.</p><p>The core proving and verification implementation remains independent from the Sepolia integration.</p><hr><h2>Important Limitations</h2><p>AegisProof-mini is intentionally minimal.</p><p>Known limitations include:</p><ul><li><p>single-contributor Groth16 ceremony</p></li><li><p>no production MPC ceremony</p></li><li><p>no on-chain SHA-256 artifact verification</p></li><li><p>no on-chain ML-DSA-87 verification</p></li><li><p>no replay nonce in the current <code inline="">verifyAndRecord</code> semantics</p></li><li><p>Sepolia integration depends on external RPC infrastructure</p></li><li><p><code inline="">--secret</code> CLI usage may expose the secret through process arguments depending on the execution environment</p></li></ul><p>These limitations are documented rather than hidden.</p><hr><h2>Where to Go Next</h2><p>For deeper information, see:</p><ul><li><p><strong>Architecture</strong> — component responsibilities and data flow</p></li><li><p><strong>ZKP Pipeline</strong> — proving and verification lifecycle</p></li><li><p><strong>Circuit Specification</strong> — circuit constraints and public/private inputs</p></li><li><p><strong>Groth16 &amp; Key Management</strong> — proving keys, verification keys, and ceremony assumptions</p></li><li><p><strong>Artifact Integrity</strong> — SHA-256 binding and integrity checks</p></li><li><p><strong>Solidity Verifier</strong> — on-chain verification boundary</p></li><li><p><strong>Sepolia Deployment</strong> — deployment and read-only validation</p></li><li><p><strong>Testing &amp; CI</strong> — automated validation</p></li><li><p><strong>Security Model</strong> — threats, guarantees, and non-goals</p></li><li><p><strong>Reproducibility</strong> — how the cryptographic artifacts are reproduced</p></li></ul><hr><h2>Project Principle</h2><p>AegisProof-mini is intentionally small.</p><p>The goal is not to hide complexity behind a large framework, but to make the important parts of a ZKP system visible:</p><pre><code class="language-text">Circuit
  ↓
Witness
  ↓
Proof
  ↓
Artifact binding
  ↓
Local verification
  ↓
On-chain verification
</code></pre><p>Each boundary should be independently understandable, testable, and auditable.</p></body></html><!--EndFragment-->
</body>
</html>