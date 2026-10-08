<!-- =========================================================
     Reproducibility
     ========================================================= -->

<h1>Reproducibility</h1>

<p>
  AegisProof-mini records the cryptographic build inputs and artifact hashes
  required to reproduce and independently validate the reference implementation.
</p>

<h2>Reference Environment</h2>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Version / Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Node.js</td>
      <td>v24.18.0</td>
    </tr>
    <tr>
      <td>Circom</td>
      <td>2.2.3</td>
    </tr>
    <tr>
      <td>snarkjs</td>
      <td>0.7.6</td>
    </tr>
    <tr>
      <td>Proof system</td>
      <td>Groth16</td>
    </tr>
    <tr>
      <td>Curve</td>
      <td>BN254 / <code>bn128</code></td>
    </tr>
  </tbody>
</table>

<h2>Circuit Parameters</h2>

<ul>
  <li>417 wires</li>
  <li>415 constraints</li>
  <li>1 private input</li>
  <li>1 public input</li>
  <li>Public signal: <code>commitment</code></li>
</ul>

<h2>Reference Artifact Hashes</h2>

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

<h2>Validation Procedure</h2>

<ol>
  <li>Install the documented dependencies.</li>
  <li>Validate the Groth16 and circuit parameters.</li>
  <li>Verify the artifact SHA-256 manifest.</li>
  <li>Run positive and negative proof tests.</li>
  <li>Run tamper and authenticity checks.</li>
  <li>Optionally validate the Sepolia deployment using read-only checks.</li>
</ol>

<pre><code>npm ci
npm run keys:check
npm run integrity
npm test</code></pre>

<h2>Reproducibility Boundary</h2>

<p>
  Reproducibility means that the documented source, toolchain, circuit, and
  cryptographic artifacts can be independently checked against the reference
  values.
</p>

<p>
  A reproducible artifact is not automatically a trustworthy artifact.
  Authenticity and provenance remain separate security properties.
</p>

<h2>Design Principle</h2>

<blockquote>
  Make important cryptographic bytes measurable, hashable, and independently verifiable.
</blockquote>

<!-- =========================================================
     Troubleshooting
     ========================================================= -->

<h1>Troubleshooting</h1>

<p>
  This page collects common development, proving, verification, integrity,
  authenticity, and Sepolia integration issues.
</p>

<h2>Integrity Check Fails</h2>

<p>
  If <code>npm run integrity</code> reports a hash mismatch, do not overwrite
  the manifest immediately.
</p>

<ol>
  <li>Check which artifact changed.</li>
  <li>Confirm whether the change was intentional.</li>
  <li>Review the source, build inputs, and dependency changes.</li>
  <li>Regenerate the manifest only after the artifact change is understood and reviewed.</li>
</ol>

<h2>Key Parameter Check Fails</h2>

<p>
  Run:
</p>

<pre><code>npm run keys:check</code></pre>

<p>
  Confirm that the proving and verification artifacts still correspond to:
  Groth16, BN254, <code>bn128</code>, 415 constraints, 417 wires, and one
  public input.
</p>

<h2>Proof Verification Fails</h2>

<ul>
  <li>Confirm the public commitment exactly matches the proof.</li>
  <li>Run the integrity check before retrying.</li>
  <li>Confirm the verification key belongs to the current circuit artifacts.</li>
  <li>Check that the proof was generated using the expected proving key.</li>
  <li>Run the positive and negative test suites.</li>
</ul>

<h2>Tampered Proof Is Accepted</h2>

<p>
  This should never happen under the intended verification path.
  Re-run the tamper tests and inspect the verification-key and public-input
  handling before relying on the result.
</p>

<h2>Authenticity Check Fails</h2>

<p>
  Verify that the manifest content has not changed and that the expected
  ML-DSA authenticity context is being used:
</p>

<pre><code>aegisproof-mini/manifest-authenticity/v1</code></pre>

<p>
  Do not bypass an authenticity failure merely to continue testing.
</p>

<h2>Sepolia Chain ID Error</h2>

<p>
  The deployment tooling expects Ethereum Sepolia:
</p>

<pre><code>11155111</code></pre>

<p>
  An unexpected chain ID causes the operation to stop before deployment or other
  state-changing activity.
</p>

<h2>Sepolia Address Mismatch</h2>

<p>
  If <code>SEPOLIA_VERIFIER_ADDRESS</code> is configured, it must match the
  recorded deployment address:
</p>

<pre><code>0x6a8Ae56aDd6ba2ea0CDCD9Fe64203C610621b790</code></pre>

<h2>Private Key or RPC Configuration</h2>

<p>
  Keep <code>SEPOLIA_PRIVATE_KEY</code> and <code>SEPOLIA_RPC_URL</code> in the
  local environment only. They must not be placed in committed deployment
  records, logs, Wiki pages, or source-controlled configuration.
</p>

<h2>Circom Binary Cannot Execute</h2>

<p>
  The Circom bootstrap/checking path is intentionally fail-closed when the
  downloaded binary cannot be executed or does not match the expected version
  and hash.
</p>

<p>
  Do not disable the integrity check merely to make the build proceed.
</p>

<h2>Useful Commands</h2>

<pre><code>npm test
npm run keys:check
npm run integrity
npm run test:positive
npm run test:negative
npm run test:tamper
npm run test:authenticity
npm run sepolia:test</code></pre>

<h2>When in Doubt</h2>

<p>
  Treat unexpected cryptographic artifact changes, verification behavior,
  network mismatches, and authenticity failures as security issues first and
  debugging issues second.
</p>

<h2>Design Principle</h2>

<blockquote>
  Never bypass a failed security check just to make the build green.
</blockquote>
