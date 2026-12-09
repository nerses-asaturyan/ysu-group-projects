# Tornado Cash without zero-knowledge

## The real one

Tornado Cash pools take deposits of a fixed size. Later, anyone with the right note can withdraw to any address, and nobody can tell which deposit the withdrawal belongs to. A zero-knowledge proof makes this possible: it proves "I own one of the deposits" without showing which one.

- The real 0.1 ETH pool on Etherscan: https://etherscan.io/address/0x12d66f87a04a9e220743712ce6d9bb1b5616b8fc
- Our lesson: Lesson 12, Privacy and zero-knowledge.

## Your job

Build the pool without the zero-knowledge part, to see exactly what zero-knowledge adds.

## Must have

- One pool with a fixed deposit of 0.01 Sepolia ETH.
- The note is made at home, in the page: two random numbers, the nullifier and the secret, saved as one line of text. The deposit sends only their hash, the commitment.
- Withdraw to any address by showing the nullifier and the secret. The contract checks that the commitment was deposited.
- The contract keeps the hash of every used nullifier, so a note works only once.
- A two-step withdrawal. Step 1: send one hash made from the note and the recipient's address. Step 2: at least one block later, show the note and the recipient. The money can go only to the recipient from step 1.
- Events for every deposit and withdrawal.
- The page: make a note and deposit; paste a note and a recipient and withdraw; show the pool's deposits.

## Extra for a team of 4

A relayer: someone else sends the withdrawal for you and takes a small fee, so your new address needs no ETH for gas. The relayer must not be able to change the recipient or the fee.

## Questions you must be able to answer

These are only examples. On 15 January you will also get other questions, about any part of your project, the code included.

- What exactly does zero-knowledge add to your pool?
- Why does every deposit have the same size?
- How does the nullifier hash stop a second withdrawal?
- In the real Tornado Cash, why are the recipient and the fee inside the proof?
