# Multisig wallet

## The real one

Safe (earlier called Gnosis Safe) is a wallet that many companies, exchanges and DAOs use to keep large amounts. Money moves only when enough owners agree, for example 2 out of 3.

On 21 February 2025 the exchange Bybit lost about $1.5 billion from such a wallet. The contract had no bug. Attackers changed the Safe website the owners used to sign. The owners saw a normal transaction, but what they signed changed their wallet's code, and the attackers took control of it.

- Safe's app, where you can make a real Safe on Sepolia for free: https://app.safe.global
- Our lessons: Lesson 5, Smart contracts up close, and Lesson 10, Why crypto gets hacked (the Parity multisig).

## Your job

Build your own multisig wallet and use it next to a real Safe.

## Must have

- A wallet with 3 owners and a threshold of 2, both set when it is created.
- It can receive ETH and a test token.
- Any owner can propose a transaction: to whom, how much ETH, and what call.
- Owners can approve a proposal and take back their approval. When 2 owners have approved, any owner can execute it.
- A proposal can run only once.
- An event for every step, so the page and Etherscan show the full history.
- The page: the list of proposals with their status, buttons to approve, take back and execute, and for each proposal what it will really do, in plain words: who gets what, and which function it calls.

## The attack part

1. Make a real Safe on Sepolia with the same 3 owners. Send one transaction through it. Compare it with your wallet: what the Safe does differently and why.
2. Propose something dangerous on your own wallet, for example sending all the tokens to a stranger, with a harmless-sounding description. Show what your page tells the owners about it before they approve.
3. Explain, step by step, what the Bybit owners saw and what they really signed.

## Extra for a team of 4

Owners can be added or removed and the threshold changed, but only by a proposal that the wallet itself approves and executes.

## Questions you must be able to answer

- Why 2 out of 3, and not 1 out of 1 or 3 out of 3?
- How does a Safe collect approvals, compared with your wallet?
- What did the Bybit owners see, and what did they sign?
- What went wrong with the Parity multisig in 2017?
