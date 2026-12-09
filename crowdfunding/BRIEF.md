# Crowdfunding with refunds

## The real one

In November 2021 a group called ConstitutionDAO tried to buy an original copy of the US Constitution at an auction. They raised about $47 million in ETH from more than 17,000 wallets, through a crowdfunding platform called Juicebox. They lost the auction. Then everyone had to claim their refund themselves and pay gas for it. For some small donors, the gas cost more than the money they had given.

- Our lesson: Lesson 5, Smart contracts up close.

## Your job

Build a crowdfunding contract that protects the people who give money.

## Must have

- Anyone can start a campaign with a goal, a deadline and an owner. One contract holds many campaigns.
- Anyone can back a campaign with ETH and see how much they gave.
- If the goal is not reached by the deadline, every backer can take their money back.
- If the goal is reached, the owner gets the first half of the money.
- The owner gets the second half only after a vote. Backers vote with weight equal to the money they gave. If more than half of the money votes "stop", the second half goes back to the backers, each in proportion to what they gave.
- Refunds are claimed by each backer. The contract never sends refunds to everyone in a loop.
- The page: a list of campaigns with progress bars, and buttons to back, vote, and claim a refund.

## The attack part

Show why refunds must be claimed one by one, and not sent in a loop:

1. Write a small backer contract that refuses to receive ETH.
2. Deploy a loop version of the refund, back it from your bad contract, and show that nobody gets a refund.
3. Show that in your real contract the same bad backer blocks nobody.

Then explain what ConstitutionDAO's donors paid to get their money back.

## Extra for a team of 4

A supporter badge: every backer who gives at least a set amount gets an NFT for that campaign.

## Questions you must be able to answer

- What stops an owner from taking the money and running?
- Why do backers claim refunds themselves?
- A backer with most of the money can decide the vote alone. Is that fair, and what could you change?
- What did ConstitutionDAO's donors lose, even with refunds?
