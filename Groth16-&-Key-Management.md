<h1>Groth16 &amp; Key Management</h1>

<p>
  AegisProof-mini uses the Groth16 proving system over the BN254 curve
  (identified as <code>bn128</code> by snarkjs).
  This page documents the proving key, verification key, trusted setup,
  and key-binding invariants used by the project.
</p>

<h2>Groth16 Overview</h2>

<p>
  Groth16 is a succinct non-interactive zero-knowledge proof system.
  A prover generates a proof using a proving key, while a verifier checks
  the proof using a verification key.
</p>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circuit</td>
      <td>Defines the statement being proved.</td>
    </tr>
    <tr>
      <td>Proving key</td>
      <td>Used by the prover to generate Groth16 proofs.</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Used by the verifier to validate Groth16 proofs.</td>
    </tr>
    <tr>
      <td>Proof</td>
      <td>Public cryptographic evidence that the statement was satisfied.</td>
    </tr>
  </tbody>
</table>

<h2>Key Parameters</h2>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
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
      <td>snarkjs identifier</td>
      <td><code>bn128</code></td>
    </tr>
    <tr>
      <td>Public inputs</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Constraints</td>
      <td>415</td>
    </tr>
    <tr>
      <td>Wires</td>
      <td>417</td>
    </tr>
    <tr>
      <td>Proving key</td>
      <td><code>mini.zkey</code></td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Published project artifact</td>
    </tr>
  </tbody>
</table>

<h2>Trusted Setup</h2>

<p>
  Groth16 requires a trusted setup for the circuit.
  AegisProof-mini currently uses a development single-contributor ceremony.
</p>

<p>
  This setup is suitable for a minimal reference implementation and
  reproducibility testing, but it should not be treated as a production
  trustless or multi-party ceremony.
</p>

<p>
  The security assumption is therefore explicitly documented rather than
  hidden behind the generated proving and verification artifacts.
</p>

<h2>Key Generation Flow</h2>

<pre>
Circuit source
      │
      ▼
   Circom
      │
      ▼
    R1CS
      │
      ▼
Groth16 trusted setup
      │
      ├──────────────► Proving key
      │                  │
      │                  ▼
      │               Prover
      │
      └──────────────► Verification key
                         │
                         ▼
                      Verifier
</pre>

<h2>Key Binding</h2>

<p>
  The proving and verification artifacts are bound to the circuit through
  explicit project invariants.
</p>

<ul>
  <li>Groth16 is the expected proof system.</li>
  <li>BN254 is the expected curve.</li>
  <li>snarkjs uses the <code>bn128</code> curve identifier.</li>
  <li>The circuit has exactly 415 constraints.</li>
  <li>The circuit has exactly 417 wires.</li>
  <li>The circuit exposes exactly one public input.</li>
</ul>

<p>
  These properties are checked by the project's key validation tooling.
  A mismatch causes the validation step to fail rather than silently
  accepting incompatible artifacts.
</p>

<h2>Verification Key</h2>

<p>
  The verification key is public and is required to verify Groth16 proofs.
  It does not contain the private witness or the secret used by the prover.
</p>

<p>
  The local verifier loads the expected verification key and checks that the
  proof and public signals match the expected circuit configuration.
</p>

<h2>Proving Key</h2>

<p>
  The proving key is used to generate Groth16 proofs from valid witnesses.
  It is derived from the circuit and trusted setup.
</p>

<p>
  AegisProof-mini treats the proving key as a cryptographic build artifact.
  It is covered by the project's artifact integrity manifest.
</p>

<h2>Artifact Integrity</h2>

<p>
  Key-related artifacts are protected by SHA-256 integrity checks.
  The integrity layer covers the cryptographic artifacts used by the proof
  pipeline.
</p>

<table>
  <thead>
    <tr>
      <th>Artifact</th>
      <th>Role</th>
      <th>Integrity protected</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>main.wasm</code></td>
      <td>Witness calculation</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>main.r1cs</code></td>
      <td>Circuit constraint system</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>mini.zkey</code></td>
      <td>Groth16 proving key</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Groth16 verification</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>

<p>
  If an integrity mismatch is detected, proof generation and verification
  operations fail closed.
</p>

<h2>On-Chain Verification</h2>

<p>
  The project includes a Solidity verifier for Groth16 proofs on Ethereum
  Sepolia.
</p>

<p>
  The deployed verifier uses the corresponding verification key and checks
  the Groth16 proof against the public commitment.
</p>

<p>
  The on-chain verifier does not reproduce the complete off-chain artifact
  integrity or optional ML-DSA authenticity pipeline.
</p>

<h2>Key Rotation and Circuit Changes</h2>

<p>
  Groth16 proving and verification keys are tied to the circuit.
  Changing the circuit can change the R1CS and therefore requires compatible
  proving and verification artifacts.
</p>

<p>
  A circuit change should therefore be treated as a new proof-system build,
  rather than as a simple source-code update.
</p>

<p>
  The following artifacts may need to be regenerated when the circuit changes:
</p>

<ul>
  <li><code>main.wasm</code></li>
  <li><code>main.r1cs</code></li>
  <li><code>mini.zkey</code></li>
  <li>verification key</li>
  <li>artifact manifest and SHA-256 hashes</li>
</ul>

<h2>Security Considerations</h2>

<ul>
  <li>
    The current trusted setup is single-contributor and is not equivalent to
    a production multi-party ceremony.
  </li>
  <li>
    The verification key is public and does not need to be kept secret.
  </li>
  <li>
    The proving key is treated as an integrity-protected cryptographic
    artifact.
  </li>
  <li>
    Circuit, key, and artifact mismatches are intended to fail closed.
  </li>
  <li>
    A valid Groth16 proof does not by itself establish application-level
    identity or authorization.
  </li>
</ul>

<h2>Validation</h2>

<p>
  Key and artifact consistency can be checked using:
</p>

<pre>
npm run keys:check
npm run integrity
</pre>

<p>
  These checks help ensure that the local proof system still matches the
  expected Groth16 configuration and integrity manifest.
</p>

<hr>

<p>
  <strong>Design principle:</strong>
  Treat proving keys, verification keys, and circuit artifacts as one
  cryptographically bound proof-system identity.
</p>

<p>
  GPL-3.0-or-later
</p>
