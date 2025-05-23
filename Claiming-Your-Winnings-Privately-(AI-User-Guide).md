## **4\. Claiming Your Winnings Privately (AI User Guide)**

Congratulations on your win! Foom Lottery is designed not only to help you win but to ensure you can claim your winnings with the highest degree of privacy. This section guides you through the withdrawal process using the Foom Lottery platform.

### **The Withdrawal Process via the Platform**

The Foom Lottery platform simplifies the complex cryptographic steps involved in private withdrawals. Here's how it generally works:

1. **Navigate to "Withdraw Winnings"**:
    - On the Foom Lottery platform \[YOUR_FOOM_LOTTERY_FRONTEND_URL\], find the section dedicated to withdrawals (it might be labeled "Withdraw," "Claim Winnings," or similar).
2. **Provide Your Winning Secret Note**:
    - To initiate a withdrawal, you will need the **secret** that corresponds to your winning lottery entry (the one you securely backed up when you first played).
    - The platform will have a designated field for you to input this secret.
    - **Security Reminder**: Only ever input your secret into the official Foom Lottery platform. The platform should be designed to use this secret locally in your browser to generate the necessary proof.
3. **Specify a New, Unused Withdrawal Address**:
    - **This is a CRUCIAL step for maintaining your privacy.**
    - The platform will ask you to provide an Ethereum address where you want to receive your winnings.
    - **Do NOT use an address that is already linked to your identity or your previous transaction history (e.g., an exchange deposit address you've used before, or the same address you used to play).**
    - Ideally, this should be a brand-new Ethereum address that you've just created in your wallet (e.g., MetaMask allows you to create multiple accounts/addresses within one wallet). This new address should have no prior transaction history.
4. **Zero-Knowledge (ZK) Proof Generation**:
    - Once you provide your secret and the new withdrawal address, the platform (leveraging JavaScript libraries and your browser's capabilities) will work in the background to generate a cryptographic Zero-Knowledge (ZK) proof.
    - This ZK proof mathematically proves to the Foom Lottery smart contract that you own a winning ticket _without revealing your original playing address or the secret itself to the blockchain_. It essentially proves your right to the funds associated with the commitment hash you submitted when you played.
    - This process can take a short amount of time as it involves complex calculations.
5. **Transaction Submission via Relayer (Integrated)**:
    - To further enhance your privacy, the Foom Lottery platform integrates the use of **relayers** for submitting your withdrawal transaction.
    - **What is a Relayer?** A relayer is a third-party service that submits your withdrawal transaction (containing the ZK proof and your new recipient address) to the Ethereum blockchain on your behalf. The relayer pays the gas fees for this transaction (often deducting a small fee from the withdrawal amount or being funded through other means).
    - **Why Use a Relayer?** Using a relayer breaks the on-chain link between the address initiating the withdrawal transaction and your new recipient address. Since the relayer's address submits the transaction, your new address (which has no ETH for gas) can receive the funds without having made any prior transactions, further obscuring its origin.
    - The platform will handle the interaction with the relayer. You will likely need to approve the overall withdrawal operation.
6. **Confirmation**:
    - Once the relayer successfully submits the transaction and it's confirmed on the Ethereum blockchain, your winnings will appear in the new, unused Ethereum address you specified.

### **Privacy Best Practices for Withdrawal: Key Reminders**

To maximize your anonymity when withdrawing, always remember these tips (inspired by best practices like those from Tornado Cash):

- **Always Withdraw to a New, Unused Ethereum Address**: This is the most important step. An address with no prior history is much harder to link to any other activity.
- **Vary Withdrawal Amounts (if applicable) and Timing**:
  - If you have substantial winnings that you might withdraw in parts (if the system allows partial withdrawals, or if you win multiple times), try to vary the amounts and the times of these withdrawals.
  - Avoid predictable patterns. For example, don't always withdraw exactly X amount or at the same time of day.
- **Be Patient: Introduce Delays**: Consider waiting a non-obvious amount of time between when your win is confirmed and when you initiate the withdrawal. This can help obscure the direct temporal link between playing, winning, and withdrawing.
- **Use a VPN or Tor**: Access the Foom Lottery platform through a reputable VPN service or the Tor Browser. This helps to mask your IP address, adding another layer of privacy.
- **Clear Browser Data**: After your session, especially after handling your secret note and performing withdrawals, clear your browser's cache, cookies, and history, or use your browser's incognito/private mode for Foom Lottery interactions. This helps remove local traces of your activity.

By following these steps and recommendations, you can significantly enhance your privacy when claiming your Foom Lottery winnings.
