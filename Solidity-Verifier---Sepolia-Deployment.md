<!-- =========================================================
     Solidity Verifier
     ========================================================= -->

<h1>Solidity Verifier</h1>

<p>
  The <strong>Solidity Verifier</strong> provides on-chain Groth16 proof verification
  for the AegisProof-mini circuit on Ethereum Sepolia.
</p>

<h2>Purpose</h2>

<p>
  The on-chain verifier accepts a Groth16 proof together with the circuit's single
  public input, <code>commitment</code>, and checks the proof against the deployed
  verification key.
</p>

<h2>Verification Parameters</h2>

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
      <td>snarkjs curve identifier</td>
      <td><code>bn128</code></td>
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
      <td>Circuit constraints</td>
      <td>415</td>
    </tr>
    <tr>
      <td>Circuit wires</td>
      <td>417</td>
    </tr>
  </tbody>
</table>

<h2>Public Input Binding</h2>

<p>
  The Solidity wrapper intentionally exposes exactly one public input:
  <code>commitment</code>.
</p>

<p>
  The verifier therefore does not accept arbitrary-length public-input arrays.
  Incorrect input arity is rejected rather than silently accepted.
</p>

<h2>Verification Properties</h2>

<ul>
  <li>Valid Groth16 proofs verify successfully.</li>
  <li>Tampered proofs fail verification.</li>
  <li>Incorrect commitments fail verification.</li>
  <li>Out-of-field public inputs are rejected.</li>
  <li>Incorrect public-input arity reverts.</li>
</ul>

<h2>Recording Verification Results</h2>

<p>
  The Sepolia wrapper also exposes a verification-and-recording path that stores
  the result of verification together with the last commitment.
</p>

<p>
  The recorded result is not a substitute for proof verification. It is an
  observable state value reflecting the result of the most recent verification
  call.
</p>

<h2>Security Boundary</h2>

<table>
  <thead>
    <tr>
      <th>Layer</th>
      <th>Responsibility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circom circuit</td>
      <td>Defines the statement being proven.</td>
    </tr>
    <tr>
      <td>Groth16 verification key</td>
      <td>Binds verification to the compiled circuit and setup.</td>
    </tr>
    <tr>
      <td>Solidity verifier</td>
      <td>Performs on-chain cryptographic proof verification.</td>
    </tr>
    <tr>
      <td>Sepolia network</td>
      <td>Provides public, independently inspectable execution.</td>
    </tr>
  </tbody>
</table>

<h2>Important Limitation</h2>

<p>
  The on-chain verifier verifies the Groth16 proof and public input only.
  It does <strong>not</strong> reproduce the complete off-chain artifact-integrity
  or ML-DSA authenticity pipeline.
</p>

<p>
  The Solidity verifier therefore establishes proof validity under its deployed
  verification key, while artifact provenance and authenticity remain separate
  trust layers.
</p>

<h2>Design Principle</h2>

<blockquote>
  Verify exactly the statement and public inputs the circuit defines.
</blockquote>

<!-- =========================================================
     Sepolia Deployment
     ========================================================= -->

<h1>Sepolia Deployment</h1>

<p>
  AegisProof-mini includes an experimental Solidity deployment on
  <strong>Ethereum Sepolia</strong> for public on-chain Groth16 verification.
</p>

<h2>Network</h2>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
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
      <td><code>11155111</code></td>
    </tr>
    <tr>
      <td>Verifier</td>
      <td><code>0x6a8Ae56aDd6ba2ea0CDCD9Fe64203C610621b790</code></td>
    </tr>
    <tr>
      <td>Deploy transaction</td>
      <td><code>0x48d7fc208986bcec01b28ca0806613969600584196c74b773440439d80f1bd4c</code></td>
    </tr>
    <tr>
      <td>Deployment block</td>
      <td><code>11866912</code></td>
    </tr>
    <tr>
      <td>Verification transaction</td>
      <td><code>0xee001b0be2d475973fc5292e3b2dab5df82d361eefc9875ea906a02eaae4749f</code></td>
    </tr>
    <tr>
      <td>Verification block</td>
      <td><code>11866927</code></td>
    </tr>
  </tbody>
</table>

<h2>Deployment Safety</h2>

<p>
  The deployment tooling is deliberately restricted to Sepolia. The scripts
  validate the expected chain ID before performing deployment or other
  state-changing operations.
</p>

<ul>
  <li>Expected chain ID: <code>11155111</code></li>
  <li>Unexpected chain IDs are rejected.</li>
  <li><code>SEPOLIA_VERIFIER_ADDRESS</code> must match the recorded deployment when configured.</li>
  <li>RPC URLs and private keys are kept outside committed metadata.</li>
  <li>Deployment records reject secret and RPC fields.</li>
</ul>

<h2>Deployment Record</h2>

<p>
  The deployment record captures public deployment evidence including the
  contract address, transaction hashes, block numbers, network identifier,
  verification result, and public proof commitment.
</p>

<p>
  The record can also validate the deployed bytecode and transaction receipts
  when an RPC connection is available.
</p>

<h2>Verification Evidence</h2>

<p>
  The deployed verifier successfully verified the reference proof on Sepolia.
  A tampered commitment was rejected.
</p>

<p>
  The recorded successful verification commitment is:
</p>

<pre><code>6572332521346552969132897450536910588528541939757210093019227709593248338264</code></pre>

<h2>Read-Only Validation</h2>

<p>
  Sepolia integration tests include read-only checks for the deployment,
  contract bytecode, transaction receipts, chain identity, and verification
  behavior.
</p>

<p>
  The hardened test suite does not require a new deployment for ordinary
  verification checks.
</p>

<h2>Operational Limitation</h2>

<p>
  This deployment is an experimental/reference deployment. It does not provide
  an upgrade mechanism, production ceremony, or production-grade operational
  key management.
</p>

<h2>Design Principle</h2>

<blockquote>
  Never assume the connected chain is the intended chain. Validate the network before acting.
</blockquote>
