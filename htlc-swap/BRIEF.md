# Cross-chain swap with HTLC

## The real one

A hash time-locked contract (HTLC) lets two people swap coins on two different chains without trusting each other and without a bridge. It uses two locks you know from the course: a hash lock, opened by a secret, and a time lock, which gives the money back if nobody opens it in time. Bitcoin's Lightning Network uses the same idea for its payments.

- Our lessons: Lesson 2 (commit and reveal) and Lesson 11, Bridges and cross-chain swaps.

## Your job

Build an HTLC and use it for real swaps between two test networks: Sepolia and Base Sepolia.

## Must have

- One HTLC contract, deployed and verified on both networks: on Etherscan for Sepolia, on Basescan for Base Sepolia.
- A test token on each network.
- Three actions: lock tokens for a receiver with a hash and a time limit; claim them with the secret; take them back after the time limit if nobody claimed them.
- The page works on both networks (switch the network in MetaMask). It makes the secret and its hash, and shows the status of each lock.
- One full swap done for real: both locks and both claims, with links in README.
- One swap that ends with both sides taking their money back, with links in README.

## Extra for a team of 4

An offer board: one user posts "I give X tokens on Sepolia for Y tokens on Base Sepolia", another user accepts it, and the page guides both of them through the swap step by step.

## Questions you must be able to answer

These are only examples. On 15 January you will also get other questions, about any part of your project, the code included.

- Why must the first lock wait longer than the second one?
- How does the second person learn the secret?
- What does an HTLC swap give you that a bridge does not, and what can a bridge do that an HTLC cannot?
- Both people must stay online during the swap. Why is that a problem?
