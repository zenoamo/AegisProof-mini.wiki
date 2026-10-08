<h1>Circuit Specification</h1>

<p>
  AegisProof-mini uses a minimal Circom circuit to prove knowledge of a secret
  without revealing the secret itself.
</p>

<h2>Overview</h2>

<p>
  The circuit defines a single private input and a single public input.
  The public input is a commitment derived from the private secret using Poseidon.
</p>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circuit language</td>
      <td>Circom 2.2.3</td>
    </tr>
    <tr>
      <td>Private input</td>
      <td><code>secret</code></td>
    </tr>
    <tr>
      <td>Public input</td>
      <td><code>commitment</code></td>
    </tr>
    <tr>
      <td>Hash function</td>
      <td>Poseidon</td>
    </tr>
    <tr>
      <td>Constraint system</td>
      <td>R1CS</td>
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
      <td>Public signals</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

<h2>Statement Being Proved</h2>

<p>
  The prover demonstrates knowledge of a value <code>secret</code> satisfying:
</p>

<p>
  <code>commitment = Poseidon(secret)</code>
</p>

<p>
  The verifier receives only the commitment and the Groth16 proof.
  The private secret is never included in the proof envelope or public signals.
</p>

<h2>Trust Boundary</h2>

<table>
  <thead>
    <tr>
      <th>Data</th>
      <th>Visibility</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>secret</code></td>
      <td>Private</td>
      <td>Witness input used by the prover</td>
    </tr>
    <tr>
      <td><code>commitment</code></td>
      <td>Public</td>
      <td>Statement being verified</td>
    </tr>
    <tr>
      <td>Groth16 proof</td>
      <td>Public</td>
      <td>Cryptographic proof of knowledge</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Public</td>
      <td>Used to verify the proof</td>
    </tr>
  </tbody>
</table>

<h2>Witness Handling</h2>

<p>
  Witness data is generated in memory during proof generation.
  AegisProof-mini does not intentionally write the secret or witness to disk.
</p>

<p>
  The proof envelope contains the public signal and proof data, but does not
  contain the private secret.
</p>

<h2>Public Signal</h2>

<p>
  The circuit exposes exactly one public signal:
  <code>commitment</code>.
</p>

<p>
  The verifier therefore expects exactly one public input. This invariant is
  also checked by the verification and Sepolia integration tests.
</p>

<h2>Constraint Model</h2>

<p>
  The compiled circuit contains 415 R1CS constraints and 417 wires.
  These values are treated as reproducibility and key-binding invariants.
</p>

<p>
  Changes to the circuit can change the R1CS, proving key, verification key,
  artifact hashes, and therefore the complete proof system identity.
</p>

<h2>Reproducibility</h2>

<p>
  The circuit source is compiled into the following artifacts:
</p>

<table>
  <thead>
    <tr>
      <th>Artifact</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>main.wasm</code></td>
      <td>Witness calculation</td>
    </tr>
    <tr>
      <td><code>main.r1cs</code></td>
      <td>Constraint system</td>
    </tr>
    <tr>
      <td><code>mini.zkey</code></td>
      <td>Groth16 proving key</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Groth16 proof verification</td>
    </tr>
  </tbody>
</table>

<p>
  These artifacts are covered by the project's SHA-256 integrity manifest.
  Verification fails closed if an integrity mismatch is detected.
</p>

<h2>Security Properties</h2>

<ul>
  <li>The secret is a private circuit input.</li>
  <li>The commitment is the only public circuit input.</li>
  <li>The proof does not require publishing the secret.</li>
  <li>Witness data is kept memory-only during normal proof generation.</li>
  <li>The expected public-input count is fixed at one.</li>
  <li>Circuit and proving artifacts are integrity-checked.</li>
</ul>

<h2>Limitations</h2>

<p>
  This circuit is intentionally minimal and should be treated as a reference
  implementation rather than a general-purpose ZKP framework.
</p>

<p>
  The current construction proves knowledge of a secret corresponding to a
  Poseidon commitment. It does not provide additional application-specific
  predicates, identity claims, or authorization semantics.
</p>

<hr>

<p>
  <strong>Design principle:</strong>
  Keep the statement minimal, the witness private, and the trust boundary explicit.
</p>
