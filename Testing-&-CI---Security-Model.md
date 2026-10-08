<!-- =========================================================
     Testing & CI
     ========================================================= -->

<h1>Testing &amp; CI</h1>

<p>
  AegisProof-mini uses layered tests to validate the circuit, proof generation,
  verification behavior, artifact integrity, authenticity checks, and the
  experimental Sepolia integration.
</p>

<h2>Core Test Categories</h2>

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Positive</td>
      <td>Verify valid inputs and proofs succeed.</td>
    </tr>
    <tr>
      <td>Negative</td>
      <td>Verify invalid inputs and verification failures are rejected.</td>
    </tr>
    <tr>
      <td>Tamper</td>
      <td>Detect modified proof or artifact data.</td>
    </tr>
    <tr>
      <td>Integrity</td>
      <td>Verify SHA-256 artifact manifests and fail-closed behavior.</td>
    </tr>
    <tr>
      <td>Authenticity</td>
      <td>Validate optional ML-DSA manifest authenticity.</td>
    </tr>
    <tr>
      <td>Keys</td>
      <td>Confirm Groth16, curve, public-input, and circuit parameters.</td>
    </tr>
    <tr>
      <td>Sepolia</td>
      <td>Validate deployment and on-chain verification behavior.</td>
    </tr>
  </tbody>
</table>

<h2>Local Validation Commands</h2>

<pre><code>npm test
npm run keys:check
npm run integrity
npm run test:positive
npm run test:negative
npm run test:tamper
npm run test:authenticity
npm run sepolia:test</code></pre>

<h2>CI Layers</h2>

<ul>
  <li>
    <strong>CI workflow</strong> — Build, test, and regression validation.
  </li>
  <li>
    <strong>CodeQL</strong> — Static security analysis for JavaScript/TypeScript
    and GitHub Actions.
  </li>
  <li>
    <strong>Crypto-security workflow</strong> — Cryptographic artifact,
    ZKP, integrity, authenticity, and security checks.
  </li>
</ul>

<h2>Security CI Properties</h2>

<ul>
  <li>Workflows use explicit permissions.</li>
  <li>Security analysis runs on pull requests, main-branch changes, and scheduled scans where configured.</li>
  <li>Crypto-security CI does not deploy contracts or submit state-changing Sepolia transactions.</li>
  <li>CI does not require a private key for cryptographic artifact validation.</li>
  <li>Artifact hashes are checked to detect unexpected changes.</li>
</ul>

<h2>Regression Expectations</h2>

<p>
  A change to the circuit, proving key, verification key, or other protected
  cryptographic artifact may legitimately change hashes and therefore requires
  explicit review.
</p>

<p>
  Unexpected artifact changes should be treated as a security-sensitive
  regression rather than automatically accepted.
</p>

<h2>Design Principle</h2>

<blockquote>
  Test the security boundary, not only the happy path.
</blockquote>

<!-- =========================================================
     Security Model
     ========================================================= -->

<h1>Security Model</h1>

<p>
  AegisProof-mini is designed as a minimal, auditable reference implementation
  whose primary security goal is to prove knowledge of a secret without
  revealing the secret itself.
</p>

<h2>Security Statement</h2>

<p>
  The circuit proves the relationship:
</p>

<pre><code>commitment = Poseidon(secret)</code></pre>

<p>
  The secret is private witness data. The verifier receives only the public
  commitment and the Groth16 proof.
</p>

<h2>Trust Boundaries</h2>

<table>
  <thead>
    <tr>
      <th>Boundary</th>
      <th>Trust Assumption</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circuit</td>
      <td>The reviewed circuit defines the intended statement.</td>
    </tr>
    <tr>
      <td>Proving key</td>
      <td>The key corresponds to the reviewed circuit and setup.</td>
    </tr>
    <tr>
      <td>Verification key</td>
      <td>The verifier uses the intended verification key.</td>
    </tr>
    <tr>
      <td>Artifacts</td>
      <td>Protected cryptographic artifacts have not been modified.</td>
    </tr>
    <tr>
      <td>Proof</td>
      <td>Groth16 verification establishes validity for the supplied public input.</td>
    </tr>
    <tr>
      <td>Sepolia</td>
      <td>The expected chain and deployed verifier are being used.</td>
    </tr>
  </tbody>
</table>

<h2>Security Properties</h2>

<ul>
  <li>The secret is not included in the proof envelope.</li>
  <li>The witness is kept in memory during proving.</li>
  <li>The public signal is exactly <code>commitment</code>.</li>
  <li>Artifact integrity is checked before proof generation and verification.</li>
  <li>Integrity failures are fail-closed.</li>
  <li>Sepolia tooling validates the expected chain ID.</li>
  <li>Secrets and RPC credentials are excluded from deployment metadata.</li>
</ul>

<h2>Threat Assumptions</h2>

<p>
  The implementation assumes that users review or otherwise trust the circuit,
  cryptographic artifacts, and verification key before relying on generated
  proofs.
</p>

<p>
  The single-contributor development ceremony is <strong>not</strong> equivalent
  to a production multi-party trusted setup.
</p>

<h2>Known Limitations</h2>

<ul>
  <li>The trusted setup is a single-contributor development ceremony.</li>
  <li>The circuit proves only the secret-to-Poseidon commitment relationship.</li>
  <li>The on-chain verifier does not reproduce the complete off-chain artifact-integrity pipeline.</li>
  <li>ML-DSA authenticity is an optional off-chain authenticity layer.</li>
  <li>The CLI <code>--secret</code> option may expose the secret through the operating system process list.</li>
  <li>The current on-chain integration does not provide replay protection or application-level nonces.</li>
</ul>

<h2>Out of Scope</h2>

<p>
  AegisProof-mini is not intended to be a complete production identity,
  authentication, credential, or privacy platform. Its purpose is to keep the
  core proof system small enough to inspect and reason about.
</p>

<h2>Design Principle</h2>

<blockquote>
  Keep trust boundaries explicit, narrow, and auditable.
</blockquote>
