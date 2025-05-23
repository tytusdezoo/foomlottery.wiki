## **7\. Technical Deep Dive**

This section provides a more in-depth look at the underlying technologies and architecture that power Foom Lottery, intended for those with a technical interest or developers looking to understand the system's mechanics more thoroughly.

### **Project Architecture**

The Foom Lottery system is a sophisticated assembly of smart contracts, cryptographic circuits, and off-chain components designed for privacy, security, and efficiency.

- **Smart Contracts (Solidity)**:
  - The core logic resides in Ethereum smart contracts written in Solidity.
  - These contracts manage key functions such as:
    - play(): Allowing users to submit their commitment hashes and place bets.
    - withdraw(): Enabling users to claim winnings privately using a ZK-SNARK proof.
    - invest(): Facilitating user investments into the lottery's liquidity pool.
    - Random Number Generation (RNG) logic.
    - Merkle tree updates and management.
    - Investment tracking and fee distribution.
  - The contracts are developed and tested using the Foundry framework.
- **ZK-SNARK Circuits (Circom)**:
  - The privacy-preserving withdrawal mechanism is built upon ZK-SNARKs.
  - The circuits, which define the rules for these zero-knowledge proofs, are written in Circom. These circuits are essential for proving ownership of a winning ticket without revealing the secret note itself.
  - The /circuits directory in the project contains these Circom circuit definitions.
- **Merkle Tree**:
  - To efficiently and privately manage lottery entries, Foom Lottery utilizes a Merkle tree.
  - When a user plays, their commitment hash is eventually processed and added as a leaf to this Merkle tree.
  - The Merkle proof (or Merkle path) derived from this tree is a crucial input when generating the ZK-SNARK proof for withdrawal, as it proves the inclusion of a specific commitment in the set of all plays without revealing the entire set.
- **Random Number Generator (RNG)**:
  - Fair and unpredictable random number generation is critical for any lottery.
  - Foom Lottery's RNG combines on-chain entropy sources (e.g., block hashes) to generate randomness.
  - The RNG processes submitted commitments and is responsible for adding them to the Merkle tree.
  - A portion of the bet fees (1% from a total 5% fee) is allocated to the RNG to cover the gas costs associated with its operations.
- **Proving System (Groth16)**:
  - Foom Lottery employs the Groth16 proving system for its ZK-SNARKs. Groth16 is known for producing small proof sizes and fast verification times, making it efficient for blockchain applications.
  - The /groth16 directory contains programs and artifacts related to Groth16 testing and proof generation.
- **Off-Chain Components/Scripts**:
  - **Secret/Commitment Generation**: Users (or their bots) need to generate a secret and its corresponding keccak256 hash (commitment) before playing. The forge-ffi-scripts/getHash.js script provides a reference for this.
  - **Proof Generation & Withdrawal Initiation**: To withdraw, a ZK-SNARK proof must be generated off-chain. This involves using the user's secret, the Merkle proof, and other inputs with tools like snarkjs or rapidsnark (for optimized C++ proof generation). The forge-ffi-scripts/withdraw.js script is a reference for checking rewards and generating these withdrawal proofs.
  - **Relayers**: For enhanced privacy, users can submit their withdrawal proofs to relayers. The forge-ffi-scripts/submitToRelayer.js script provides an example of how this interaction might occur. Relayers then submit the withdraw transaction to the blockchain, paying the gas fee and helping to break the link between the withdrawal initiator and the recipient address.

### **Random Number Generation (RNG)**

The integrity of Foom Lottery relies heavily on a secure and unpredictable Random Number Generator.

- **Entropy Sources**: The RNG gathers entropy (randomness) from blockchain-based sources. This often includes data from recent block hashes and potentially other transaction data that is difficult for any single party to predict or manipulate.
- **Seed Generation**: This collected entropy is used to generate a seed.
- **Deterministic but Unpredictable Outcome**: The seed is then used to deterministically generate the winning numbers or outcomes for the lottery round. While deterministic from the seed, the outcome remains unpredictable beforehand due to the unpredictability of the entropy sources.
- **Ticket Processing**: The RNG is also responsible for processing the commitment hashes submitted by players and adding them to the Merkle Tree. This step is crucial for enabling the private withdrawal process.
- **Gas Cost Coverage**: Operating the RNG on-chain incurs gas costs. To sustain this, 1% of the bet fees collected by the lottery is allocated to the RNG.

### **ZK-SNARKs in Foom Lottery (Groth16)**

ZK-SNARKs are the cryptographic core of Foom Lottery's privacy features.

- **Purpose**: They allow a user to prove they possess a winning "secret note" that corresponds to a commitment in the Merkle tree, and thus have the right to withdraw funds, without revealing the secret note itself or the original transaction used to play.
- **Circom for Circuit Definition**: The rules and computations for what needs to be proven are defined in circuits written in the Circom language. For example, a circuit would verify that:
  - The user knows a secret which hashes to a specific commitment.
  - This commitment exists as a leaf in the Foom Lottery's Merkle tree (proven with a valid Merkle path).
  - The secret has not been used before to claim a win (nullifier check).
- **Groth16 Proving System**: Foom Lottery uses Groth16, a widely adopted ZK-SNARK scheme.
  - **Setup Ceremony (Powers of Tau)**: Groth16 requires a one-time trusted setup ceremony (often called the "powers of tau" ceremony) to generate common reference parameters (CRS) needed for proof generation and verification. The makefile in the project includes commands like make ptau23 related to this setup phase.
  - **Proof Generation (Off-Chain)**: Using the Circom circuit (.wasm code), the trusted setup parameters (.zkey proving key), and the user's private inputs (secret, Merkle path, etc.), a ZK-SNARK proof is generated. This is computationally intensive and is done off-chain by the user's device or a helper service. Libraries like snarkjs (JavaScript) or rapidsnark (C++ for speed) are used for this.
  - **Verification (On-Chain)**: The generated proof, along with public inputs (e.g., commitment, nullifier hash, recipient address), is submitted to the withdraw function of the smart contract. The smart contract contains a Groth16 verifier (derived from the trusted setup) which can efficiently check the validity of the proof. If the proof is valid, the withdrawal is processed.
- **Key Artifacts**:
  - Compiled circuits (.r1cs, .wasm).
  - Proving key (.zkey).
  - Verification key (which is converted into a Solidity verifier contract).

This combination of technologies ensures that Foom Lottery can offer a verifiably fair and highly private lottery experience.
