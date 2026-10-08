<h1>Artifact Integrity</h1>

<p>
  AegisProof-mini treats cryptographic and proof-system artifacts as
  security-sensitive build outputs. Artifact integrity checks are used to
  detect unexpected modification before proof generation or verification.
</p>

<h2>Purpose</h2>

<p>
  The proof system depends on several generated artifacts, including the
  compiled circuit, R1CS constraint system, proving key, and verification key.
  A change to any of these files can change the behavior or identity of the
  proof system.
</p>

<p>
  The integrity layer therefore provides a deterministic SHA-256 manifest for
  the expected artifacts.
</p>

<h2>Protected Artifacts</h2>

<table>
  <thead>
    <tr>
      <th>Artifact</th>
      <th>Purpose</th>
      <th>Integrity checked</th>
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
      <td>R1CS constraint system</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>mini.zkey</code></td>
      <td>Groth16 proving key</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>Groth16 proof verification</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>manifest.sha256</code></td>
      <td>Manifest integrity record</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>

<h2>SHA-256 Manifest</h2>

<p>
  The expected artifact hashes are recorded in the project manifest.
  SHA-256 is used to provide deterministic content-addressed integrity
  checks for the files covered by the proof pipeline.
</p>

<p>
  The current manifest includes the following stable artifact hashes:
</p>

<table>
  <thead>
    <tr>
      <th>Artifact</th>
      <th>SHA-256</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>main.wasm</code></td>
      <td><code>16fdc8b9caed938299b530a6ebc9885dfdf49abe3c2d73d5cbb9ed1531fb79ea</code></td>
    </tr>
    <tr>
      <td><code>main.r1cs</code></td>
      <td><code>29027acc31b3440d5a8b42df2be4e7db2ef86b543b69823b2bd5c9b896d1516e</code></td>
    </tr>
    <tr>
      <td><code>mini.zkey</code></td>
      <td><code>5b6a568c2ff858df76d6b09c4dd3eb8779a2ebf121f02d42ffc400ed9e207ac9</code></td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td><code>cad6c28700b34d60159ee1ab40c91878d0436aa677d6a97741dacea5803b0485</code></td>
    </tr>
    <tr>
      <td><code>manifest.sha256</code></td>
      <td><code>538900e955f6eda641fa0dc801b2559b8edb9b5bab106c8ff62a7f166e3438e5</code></td>
    </tr>
  </tbody>
</table>

<h2>Verification Flow</h2>

<pre>
Artifact files
      │
      ▼
SHA-256 calculation
      │
      ▼
Expected manifest
      │
      ├── Match ───────► Continue
      │
      └── Mismatch ────► Fail closed
</pre>

<p>
  Integrity verification is performed before sensitive proof-system operations
  continue. An unexpected artifact modification is therefore treated as a
  security failure rather than silently accepted.
</p>

<h2>Fail-Closed Behavior</h2>

<p>
  AegisProof-mini follows a fail-closed model for artifact integrity.
  If an expected hash does not match the current file contents, the affected
  operation stops.
</p>

<ul>
  <li>Unexpected artifact changes are detected.</li>
  <li>Proof generation does not continue with an untrusted artifact set.</li>
  <li>Verification does not silently accept a modified verification key.</li>
  <li>The integrity result is deterministic for the same artifact set.</li>
</ul>

<h2>Integrity and Key Binding</h2>

<p>
  Artifact integrity complements the Groth16 key-binding checks documented in
  <strong>Groth16 &amp; Key Management</strong>.
</p>

<p>
  The key-binding layer checks expected cryptographic properties such as:
</p>

<ul>
  <li>Groth16 proof system</li>
  <li>BN254 curve</li>
  <li><code>bn128</code> snarkjs curve identifier</li>
  <li>415 circuit constraints</li>
  <li>417 wires</li>
  <li>one public input</li>
</ul>

<p>
  Integrity checks answer a different question:
  whether the actual artifact bytes match the expected artifact bytes.
</p>

<h2>Manifest Authenticity</h2>

<p>
  AegisProof-mini also provides an optional ML-DSA-87 authenticity layer.
  This layer signs the normalized artifact-hash metadata rather than the
  private witness or proof itself.
</p>

<p>
  The signing context is:
</p>

<pre>
aegisproof-mini/manifest-authenticity/v1
</pre>

<p>
  This provides an additional authenticity mechanism for environments that
  require a cryptographic signature over the artifact manifest.
</p>

<h2>What Integrity Does Not Prove</h2>

<p>
  A matching SHA-256 manifest does not by itself prove that the artifacts are
  mathematically correct, secure, or produced by a trusted ceremony.
</p>

<p>
  Artifact integrity establishes that the observed bytes match the expected
  bytes. It should therefore be considered one layer of the overall security
  model.
</p>

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Mechanism</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Artifact byte integrity</td>
      <td>SHA-256 manifest</td>
    </tr>
    <tr>
      <td>Manifest authenticity</td>
      <td>Optional ML-DSA-87 signature</td>
    </tr>
    <tr>
      <td>Groth16 configuration</td>
      <td>Key and parameter checks</td>
    </tr>
    <tr>
      <td>Proof validity</td>
      <td>Groth16 verification</td>
    </tr>
    <tr>
      <td>Trusted setup security</td>
      <td>Trusted ceremony assumptions</td>
    </tr>
  </tbody>
</table>

<h2>Validation</h2>

<p>
  The integrity checks can be executed with:
</p>

<pre>
npm run integrity
</pre>

<p>
  Key configuration checks can be executed with:
</p>

<pre>
npm run keys:check
</pre>

<p>
  Both checks are useful when validating that the local proof-system artifacts
  still match the expected project configuration.
</p>

<h2>Reproducibility</h2>

<p>
  A reproducible artifact set should produce the same expected hashes for the
  same source, toolchain, circuit, and trusted-setup inputs.
</p>

<p>
  When artifacts intentionally change, the manifest must be regenerated and
  reviewed as part of the proof-system update.
</p>

<h2>Security Considerations</h2>

<ul>
  <li>
    The manifest should be treated as security-sensitive metadata.
  </li>
  <li>
    Hash verification should occur before using affected cryptographic
    artifacts.
  </li>
  <li>
    A changed artifact must not be silently accepted as equivalent.
  </li>
  <li>
    Updating an artifact normally requires reviewing its corresponding
    cryptographic and reproducibility implications.
  </li>
  <li>
    SHA-256 integrity does not replace cryptographic proof verification or
    trusted-setup security assumptions.
  </li>
</ul>

<hr>

<p>
  <strong>Design principle:</strong>
  Never silently trust cryptographic artifacts whose bytes have changed.
  Detect, verify, and fail closed.
</p>

<p>
  GPL-3.0-or-later
</p>
