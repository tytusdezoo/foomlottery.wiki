## **3\. Playing the Lottery (AI User Guide)**

This guide will walk you through the steps of participating in a Foom Lottery round using the user-friendly web platform. Remember, privacy and security are paramount, and the platform is designed to help you maintain them.

### **Step 1: Generating Your Secure Lottery Entry (Secret & Commitment)**

Before you can play, you need to create a unique and private "lottery note." This note consists of two parts:

1. **A Secret**: A random, private value that only you know. Think of this as your private proof of ownership for your lottery entry.
2. **A Commitment Hash**: A publicly visible hash derived from your secret. This commitment is what you submit to the lottery smart contract when you play. It allows the system to register your participation without revealing your actual secret.

**How the Platform Helps You Create Your Private Entry:**

The Foom Lottery platform is designed to handle the secure generation of your secret and its corresponding commitment hash for you.

1. **Navigate to the "Play" Section**: Once you're on the Foom Lottery platform \[YOUR_FOOM_LOTTERY_FRONTEND_URL\] and your wallet is connected, find the area dedicated to playing the lottery.
2. **Initiate a New Play**: There will likely be an option to "Generate New Entry," "Create Lottery Note," or similar.
3. **Secure Generation**: The platform will use cryptographically secure methods to generate a random 32-byte secret. It will then compute the keccak256 hash of this secret to create your commitment.
    - **Under the Hood (For the Curious)**:
        - The secret is a highly random number.
        - The commitment is calculated as commitment = ethers.utils.keccak256(secret) (or an equivalent method).
4. **The Importance of Your Secret Note**:
    - After generation, the platform will display your **secret**.
    - **CRITICAL**: You MUST save this secret in a secure, offline location immediately. This secret is your _only_ way to prove you own a winning ticket and to withdraw your winnings.
    - **If you lose your secret, any winnings associated with that play will be irrecoverable.**
    - **How to Back It Up Securely**:
        - Write it down on paper. Store this paper in a safe place (e.g., a physical safe).
        - Consider making multiple paper copies and storing them in different secure locations.
        - Avoid storing it digitally on any internet-connected device (no text files on your computer, no emails, no cloud storage).
    - The platform will then store the **commitment hash** (not the secret itself) associated with your session or prepare it for your play transaction.

### **Step 2: Making Your Play**

Once your secret is safely backed up and you have your commitment hash ready (the platform will manage the commitment for the transaction):

1. **Specify Bet Amount**: In the "Play" section of the platform, you'll need to specify the amount of ETH you wish to bet for this particular lottery entry.
2. **Confirm Your Play**:
    - The platform will prepare a transaction to call the play() function on the Foom Lottery smart contract. This transaction will include your **commitment hash** and the ETH for your bet.
    - Your connected wallet (e.g., MetaMask) will pop up and ask you to confirm the transaction.
    - Review the transaction details:
        - Ensure it's interacting with the correct Foom Lottery smart contract.
        - Check the amount of ETH being sent (your bet plus gas fees).
3. **Submit the Transaction**: Approve the transaction in your wallet.
    - The play(bytes32 commitment) function in the smart contract will be called, recording your commitment.

**Understanding Gas Fees:** Every transaction on the Ethereum blockchain requires a "gas fee," paid in ETH, to compensate miners/validators for processing the transaction. Your wallet will estimate this fee before you confirm.

### **Step 3: After You Play**

Once your transaction is confirmed on the blockchain:

1. **Waiting for the Draw (Ticket Processing)**:
    - Your submitted commitment doesn't instantly become a "ticket" in the draw.
    - The Foom Lottery system has a random number generator (RNG) that processes these commitments (plays).
    - This processing involves adding your commitment to a Merkle Tree, which is a data structure that helps ensure the fairness and integrity of the lottery and is crucial for the private withdrawal process later.
    - This processing step by the RNG takes some time.
    - The platform might provide an estimated waiting time or a status update for your play.
2. **How to Check if You've Won**:
    - After the processing period and the lottery draw concludes (the specifics of draw timing will be available on the platform), you can check if your entry has won.
    - Navigate to the "Check Winnings" or "My Plays" section of the Foom Lottery platform.
    - You will need your **secret** that you saved earlier. The platform will provide a field for you to input this secret.
    - **Important**: The platform should ideally perform this check locally in your browser without transmitting your secret over the internet. It uses the secret to re-calculate the commitment, potentially generate necessary proofs or data to check against the contract's state, or interact with a script similar to withdraw.js's checking functionality.
    - The platform will then indicate whether your entry associated with that secret is a winner and, if so, the amount of your winnings.

Remember to always handle your secret with extreme care. Only input it into the official Foom Lottery platform when checking for wins or preparing for a withdrawal.
