# Sealed-bid auction

## The real one

On 4 May 2017 the Ethereum Name Service (ENS) started selling names such as alice.eth through sealed-bid auctions. A bidder sent only a hash of the bid, together with some ETH, so nobody could see how much they offered. The ETH could be more than the bid, to hide it. Bidding lasted 3 days, then bidders had 2 days to reveal. The highest bidder won the name but paid only the second-highest bid, and at least 0.01 ETH. Losing bidders got 99.5% of their bid back. A bid revealed after the end got back only 0.5%, and the rest was burned.

- The real ENS auction contract on Etherscan: https://etherscan.io/address/0x6090A6e47849629b7245Dfa1Ca21D94cd15878Ef
- Our lessons: Lesson 2 (commit and reveal for a sealed-bid auction) and Lesson 5, Smart contracts up close (lock 4 of the lab).

## Your job

Build a sealed-bid auction that sells your own NFT. The winner pays the second-highest bid.

## Must have

- Your own test NFT (ERC-721).
- A seller starts an auction for one of their NFTs, with a minimum price, an end time for bidding and an end time for reveals. One contract holds many auctions.
- A sealed bid: the bidder sends only a hash of the amount, a secret salt and their own address, together with a deposit in ETH. The deposit may be bigger than the bid, so it does not show the bid.
- A reveal: after bidding ends, each bidder sends the amount and the salt. The contract checks that they match the hash and that the deposit covers the amount.
- A bid that is not revealed in time does not count, and its deposit goes to the seller.
- The second-price rule: bids under the minimum price do not count. The highest bid wins and pays the second-highest bid, or the minimum price if there is no second bid.
- After the reveals end, the winner gets the NFT and the seller gets the price. Every bidder takes back the rest of their deposit themselves. If there is no valid bid, the seller gets the NFT back.
- The page: start an auction, place a sealed bid (the page makes the salt and the hash, and tells the bidder to save the salt), reveal, and take back a deposit. For each auction it shows the NFT, the phase, the time left, the number of bids, and after the end the winner and the price.

The real ENS auction also made a bidder open an auction for a name first, and kept each bid in its own small contract. You do not need them.

## Questions you must be able to answer

These are only examples. On 15 January you will also get other questions, about any part of your project, the code included.

- Why can a bidder not just send the amount in the clear?
- Why does the hash include the bidder's address? What could someone do without it?
- Why does the winner pay the second-highest bid and not their own?
- A bidder sends three sealed bids and reveals only the one they like. What stops this?
