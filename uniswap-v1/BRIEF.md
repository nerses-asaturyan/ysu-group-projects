# Uniswap V1

## The real one

Uniswap V1 went live on Ethereum on 2 November 2018. Each V1 pool trades one token against ETH, and a formula sets the price, so nobody needs an order book. Traders pay a 0.3% fee, which stays in the pool for the people who supplied the money. The real V1 was written in Vyper.

- The real V1 factory on Etherscan: https://etherscan.io/address/0xc0a47dFe034B400B47bDaD5FecDa2621de6c4d95
- Our lesson: Lesson 8, Exchanges and AMMs.

## Your job

Rebuild one V1 pool in Solidity, for ETH and your own test token.

## Must have

- Your own test token (ERC-20).
- A pool contract for ETH and your token with four actions: add liquidity, remove liquidity, swap ETH for tokens, swap tokens for ETH.
- The price rule x · y = k, with a 0.3% fee that stays in the pool.
- Liquidity tokens: whoever adds money gets pool shares. When they leave, they get their part of both reserves back, fees included.
- Protection for traders: the trader sets the smallest amount they accept and a deadline. If either fails, the swap fails.
- The page: add and remove liquidity, swap both ways with a preview of the amount out, show the two reserves and the current price.

The real V1 also had a factory and token-to-token swaps through ETH. You do not need them.

## The attack part

Show a sandwich attack on your own pool, as three transactions in this order:

1. The attacker buys tokens.
2. The victim buys tokens, with no smallest amount set, so they get a worse price.
3. The attacker sells the tokens and makes a profit.

Give the numbers for each step. Then repeat step 2 with a smallest amount set, and show that the victim's swap now fails instead of losing money.

## Extra for a team of 4

A factory contract that creates one pool for any token, as the real V1 did.

## Questions you must be able to answer

- Why does the price move when someone trades?
- Where does the 0.3% fee go, and how does a liquidity provider get it?
- What happens to a liquidity provider when the price of the token doubles?
- What did Uniswap V2 change compared with V1, and why?
