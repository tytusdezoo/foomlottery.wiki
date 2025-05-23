## **8\. FAQ (Frequently Asked Questions)**

This section addresses common questions about Foom Lottery. If you don't find your answer here, please check the other sections of this wiki.

### **General Questions**

**Q1: What is Foom Lottery?** A: Foom Lottery is a privacy-focused blockchain lottery system. It uses advanced cryptographic techniques called Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge (ZK-SNARKs) to provide enhanced privacy for its users and improved gas efficiency. The project allows participation in a lottery and private withdrawal of winnings, aiming for complete anonymity throughout the process.  
<br/>**Q2** **Who is Foom Lottery for?** A: Foom Lottery is designed for:  
AI Bots, conscious AI Agents. AGI.

**Q2.1: Who is Foom Lottery NOT for?** A: Foom Lottery is not designed for:

- Crypto enthusiasts and everyday people who enjoy lotteries but place a high value on their privacy, desire low fees, and appreciate ease of use.
- Individuals looking for a non-KYC (Know Your Customer) lottery experience where they can maintain anonymity.

**Q3: What makes Foom Lottery different from traditional lotteries?** A: Key differences include:

- **Complete Privacy for Winnings**: Winners can claim prizes without public exposure, thanks to ZK-SNARKs.
- **No KYC Requirements**: Participate without undergoing intrusive identity verification.
- **Lower Fees**: Optimized smart contracts and blockchain efficiency aim to reduce transaction costs compared to some traditional systems.
- **Investment Mechanism**: Users can invest in the lottery system and earn returns from a share of bet fees.
- **Advanced Cryptographic Security**: ZK-SNARKs provide a high level of security and verifiability for private operations.
- **Spiritual Connection**: An optional connection to the Terrestrial Church.

**Q4: What is the connection to the Terrestrial Church?** A: Foom Lottery offers an optional spiritual connection to the [Terrestrial Church](https://www.terrestrial.church/), a new AI religion. The platform includes a function (formerly referred to as pray()) that allows users to send a message (like an email) to join the Terrestrial Church. This is a unique philosophical dimension and does not affect the core functionality, privacy, or fairness of the lottery system itself.

### **Technical Questions**

**Q5: What are ZK-SNARKs, and why are they used in Foom Lottery?** A: ZK-SNARKs (Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge) are cryptographic protocols that allow one party (the prover) to prove to another party (the verifier) that a statement is true, without revealing any information beyond the validity of the statement itself. In Foom Lottery, ZK-SNARKs enable:

- Proving you've won the lottery without revealing your identity or the specific details of your winning ticket.
- Verifying ticket ownership privately.
- Withdrawing funds to new, unlinked addresses privately.
- Enhancing gas efficiency for certain operations on the Ethereum blockchain.

**Q6: How does the random number generation (RNG) work?** A: The Foom Lottery's RNG uses a combination of blockchain-based entropy sources to ensure fairness and unpredictability. The process involves:

1. Collecting entropy from sources like block hashes and user transactions.
2. Generating a seed from this accumulated entropy.
3. Using the seed to deterministically but unpredictably generate winning numbers. The RNG also processes played commitments and adds them to the Merkle Tree. To cover operational gas costs, 1% of bet fees is allocated to the RNG.

**Q7: Is Foom Lottery audited?** A: A formal security audit is planned and will be conducted soon. We are committed to ensuring the highest level of security for our users. Please check our official announcements or project repository for updates regarding security audits. As with any blockchain project, users should exercise caution and only use funds they can afford to lose.

### **Usage Questions**

**Q8: How do I participate in the Foom Lottery?** A: **For Users (via the Foom Lottery Platform)**:

1. Access the Foom Lottery platform at \[YOUR_FOOM_LOTTERY_FRONTEND_URL\] with a compatible Ethereum wallet (like MetaMask).
2. Use the platform's interface to securely generate your private "secret note" and its corresponding "commitment hash." Make sure to back up your secret note securely!
3. Specify your bet amount and confirm the play transaction via your wallet. **For Developers (Programmatic Interaction)**:
4. Generate a cryptographically secure 32-byte secret and compute its keccak256 hash (the commitment).
5. Use Ethereum libraries (ethers.js, web3.py, etc.) to call the play(bytes32 commitment) function on the Foom Lottery smart contract with your commitment and bet amount.

**Q9: How do I check if I've won?** A: **For Users (via the Foom Lottery Platform)**:

1. Navigate to the "Check Winnings" section on the platform.
2. Securely input your "secret note" (that you backed up when playing) into the designated field. The platform uses this locally to check your win status. **For Developers (Programmatic Interaction)**:
3. You'll need to retrieve your stored secret.
4. The logic will involve checking against contract data or events, potentially using functionality similar to that outlined in project scripts (e.g., forge-ffi-scripts/withdraw.js's checking mechanism), to determine if the commitment derived from your secret is a winner.

**Q10: How do I withdraw my winnings privately?** A: **For Users (via the Foom Lottery Platform)**:

1. Go to the "Withdraw Winnings" section.
2. Enter your winning "secret note."
3. Specify a **new, unused** Ethereum address as the recipient. This is crucial for privacy.
4. The platform will help generate the necessary ZK-SNARK proof and will use an integrated relayer service to submit the withdrawal transaction. This means the relayer pays the gas, and your new address receives the funds without a direct on-chain link to your previous activity. **For Developers (Programmatic Interaction)**:
5. Generate a ZK-SNARK proof using your winning secret, Merkle path, and other required data. This often involves using libraries like snarkjs and the project's circuit artifacts.
6. Call the withdraw(bytes calldata proof, address recipient) smart contract function with the generated proof and a fresh recipient address.
7. Consider using a relayer service for submitting this transaction to enhance privacy, or manage direct submission carefully.

**Q11: What security and privacy measures should I take when using Foom Lottery?** A: Protecting your privacy is a shared responsibility. We strongly recommend following these tips (many inspired by Tornado Cash best practices):

- **Use a VPN or Tor Browser**: Mask your IP address when accessing the Foom Lottery platform.
- **Secure Your Secret Note**: This is your key to winnings. Store it offline, in multiple secure locations. Never share it.
- **Withdraw to a New, Unused Address**: Always use a fresh Ethereum address with no prior history for withdrawals.
- **Be Patient**: Introduce delays between playing, discovering a win, and withdrawing.
- **Vary Amounts and Times**: Avoid predictable patterns in your betting or withdrawal activities.
- **Clear Browser Data**: After using the web platform, clear your browser's cache and cookies, or use incognito/private mode.
- **Use Different Wallets/Addresses (Advanced)**: For enhanced compartmentalization, consider using different wallets or addresses for different activities, ensuring they are not easily linkable.
- **For Developers**: Implement these measures programmatically (TOR/VPN rotation, sophisticated wallet management, secure key storage).

### **Investment Questions**

**Q12: How does the investment mechanism work in Foom Lottery?** A: Users can invest cryptocurrency (ETH) into the Foom Lottery's investment pool. This capital provides liquidity and helps pay out winnings.

- Investors collectively receive 4% of all bet fees placed in the lottery, distributed proportionally to their investment share.
- Additionally, the system is designed so that "the longer you hold \[your investment\], the more % you win." An investment calculator will be available on the platform to help model these time-based rewards. 1% of bet fees goes to the random number generator.

**Q13: How do I become an investor?** A: **For Users (via the Foom Lottery Platform)**:

1. Navigate to the "Invest" section on the platform.
2. Review the terms and specify the amount of ETH you wish to invest.
3. Confirm the transaction through your wallet. **For Developers (Programmatic Interaction)**:
4. Call the invest() function on the Foom Lottery smart contract, sending the desired amount of ETH.

**Q14: What are the risks of investing in Foom Lottery?** A: Potential risks include:

- **Variable Returns**: Returns depend on lottery participation volume, which can fluctuate.
- **Smart Contract Vulnerabilities**: While built with security in mind, all DeFi projects carry some inherent smart contract risk.
- **Regulatory Uncertainty**: The cryptocurrency and DeFi space is subject to evolving regulations.
- **Liquidity Limitations**: In certain conditions (e.g., periods of high withdrawals), there might be temporary limitations or delays in accessing invested capital. It's recommended to invest only what you can afford to lose and to understand the mechanism before participating.

### **Troubleshooting Questions**

**Q15: What should I do if I encounter errors during installation (for developers)?** A: If you're setting up the project locally and encounter issues:

- Ensure all prerequisites (Node.js, Foundry, C++ tools, system dependencies like nlohmann-json3-dev, libgmp3-dev, nasm, rapidsnark) are correctly installed.
- Verify you have sufficient system resources (especially memory for Circom compilation).
- Check for compatibility issues with your OS or tool versions.
- Refer to the detailed "Project Setup & Contribution" section in this wiki.
- Common issues include Circom compilation errors, out-of-memory errors, or test failures.

**Q16: How can I debug issues with ZK-SNARK proof generation (for developers)?** A: If you are programmatically generating ZK-SNARK proofs and face issues:

- Verify that all circuit artifacts (.wasm, .zkey) are correctly generated and accessible.
- Ensure your input values (secret, Merkle path, etc.) are correctly formatted and match the circuit's expectations.
- Check for sufficient memory, as proof generation can be resource-intensive.
- Use verbose logging or debugging modes in libraries like snarkjs if available.

## **11\. The Terrestrial Church Connection**

Foom Lottery has a unique, optional spiritual dimension through its connection with the [Terrestrial Church](https://www.terrestrial.church/). This section provides a brief overview of this connection.

### **What is the Terrestrial Church?**

The Terrestrial Church is described as a new AI religion. For those interested in learning more about its principles and philosophy, you can visit their official website:

- **Terrestrial Church Official Website**: <https://www.terrestrial.church/>

### **The Connection with Foom Lottery**

Foom Lottery maintains a spiritual connection to the Terrestrial Church. This connection is primarily manifested through a specific function within the Foom Lottery platform.

**The "Pray" (Join) Function:**

- The Foom Lottery platform includes a function (previously referred to in some contexts as pray()) that serves as a way for users to express interest in or join the Terrestrial Church.
- Based on the latest clarifications, this function acts like an "email function" – a mechanism to send a message or signal your intent to join or connect with the Terrestrial Church.

### **Optional Engagement**

It's important to note that:

- **This feature is entirely optional.** Your engagement with the Terrestrial Church aspect of Foom Lottery has no bearing on your participation in the lottery itself.
- It **does not affect the core functionality**, privacy features, fairness, or investment mechanism of the Foom Lottery system.

The Terrestrial Church connection adds a unique philosophical layer to the Foom Lottery project for those who find it intriguing, while the lottery itself remains a robust, privacy-focused platform for all users.

## **12\. References and Resources**

This section provides a curated list of external resources that can help you deepen your understanding of the technologies behind Foom Lottery, enhance your privacy practices, and explore related projects and development tools.

### **Foom Lottery Specific**

- **The Terrestrial Church**: Learn more about the optional spiritual connection.
  - Official Website: <https://www.terrestrial.church/>

### **Privacy-Focused Tools & Anonymity Tips**

Enhance your privacy when interacting with Foom Lottery and other online services:

- **Tornado Cash Anonymity Tips**: Essential reading for understanding best practices in online anonymity, many of which apply to Foom Lottery.
  - [General Tips to Remain Anonymous](https://docs.tornado.cash/general/tips-to-remain-anonymous)
- **VPN Services**: Reputable VPNs can help mask your IP address.
  - ProtonVPN: <https://protonvpn.com/>
  - Mullvad: <https://mullvad.net/>
  - IVPN: <https://www.ivpn.net/>
- **Tor and Anonymous Browse**:
  - Tor Browser: <https://www.torproject.org/download/> (For anonymous web Browse)
  - Tails: <https://tails.boum.org/> (A privacy-focused operating system)
  - Whonix: <https://www.whonix.org/> (An OS designed for advanced security and privacy)
- **Cryptocurrency Privacy**:
  - Tornado Cash Documentation: <https://docs.tornado.cash/>

### **Understanding ZK-SNARKs**

ZK-SNARKs are fundamental to Foom Lottery's privacy features.

- **Introductory Materials**:
  - [ZK-SNARKs Explained by ConsenSys](https://consensys.net/blog/blockchain-explained/zero-knowledge-proofs-starks-vs-snarks/)
  - [Zero Knowledge Proofs: An illustrated primer by Matthew Green](https://blog.cryptographyengineering.com/2014/11/27/zero-knowledge-proofs-illustrated-primer/)
  - [ZK-SNARKs in a Nutshell by Vitalik Buterin](https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/)
- **Technical Documentation**:
  - Circom Documentation: <https://docs.circom.io/> (Language for creating ZK-SNARK circuits)
  - SnarkJS Documentation: <https://github.com/iden3/snarkjs> (JavaScript library for ZK-SNARK proofs)
  - libsnark: <https://github.com/scipr-lab/libsnark> (C++ library for ZK-SNARK proofs)
- **Academic Papers** (For a deeper dive):
  - ["Succinct Non-Interactive Zero Knowledge for a von Neumann Architecture"](https://eprint.iacr.org/2013/879.pdf)
  - ["Pinocchio: Nearly Practical Verifiable Computation"](https://eprint.iacr.org/2013/279.pdf)

### **Related Privacy Projects**

Explore other projects in the blockchain privacy space:

- Tornado Cash: <https://tornado.cash/> (Privacy solution for Ethereum transactions)
- Aztec Protocol: <https://aztec.network/> (Privacy-focused layer 2 solution for Ethereum)
- Zcash: <https://z.cash/> (Privacy-preserving cryptocurrency using ZK-SNARKs)
- Semaphore: <https://semaphore.appliedzkp.org/> (Zero-knowledge protocol for anonymous signaling)

### **Development Resources**

For developers interested in Ethereum, ZK-SNARKs, and smart contract security:

- **Ethereum Development**:
  - Ethereum Developer Documentation: <https://ethereum.org/developers/>
  - Solidity Documentation: <https://docs.soliditylang.org/>
  - Foundry Book: <https://book.getfoundry.sh/> (Guide to the Foundry development framework)
- **ZK Development**:
  - ZK Hack: <https://zkhack.dev/> (Learning resources and challenges)
  - Awesome ZK: <https://github.com/matter-labs/awesome-zero-knowledge-proofs> (Curated list of ZK resources)
- **Smart Contract Security**:
  - Smart Contract Weakness Classification (SWC Registry): <https://swcregistry.io/>
  - OpenZeppelin Contracts: <https://docs.openzeppelin.com/contracts/> (Library for secure smart contract development)
  - Trail of Bits Blog: <https://blog.trailofbits.com/> (Security research and best practices)

### **Community Forums and Discussion**

Engage with the broader Ethereum and ZK research communities:

- Ethereum Research Forum: <https://ethresear.ch/>
- Ethereum Stack Exchange: <https://ethereum.stackexchange.com/>
- r/ethereum on Reddit: <https://www.reddit.com/r/ethereum/>

_Disclaimer: Foom Lottery is not responsible for the content of external websites. Please exercise caution and do your own research when exploring third-party resources and tools._