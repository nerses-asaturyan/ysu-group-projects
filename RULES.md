# Group project 2026–2027: rules

## In short

- You work in teams of 3. One team has 4 people. You choose your own team.
- Each team builds a small version of a famous protocol on a test network, uses it for real, and explains it.
- The presentations are on **Friday 15 January 2027**, in class.
- This project is your final mark: **9 points**.
- All teams work in this one repository. Each team has its own folder.

## How to start

1. Form your team. One member posts in the class chat the full name of every member, and the GitHub username of each member who will write code. Every team needs at least one.
2. All teams decide together, at random, which team takes which topic, and post the result in the class chat. If you cannot agree, the lecturer shuffles the topics in class.
3. Members with a GitHub username get an invitation to this repository by email and accept it. They share the brief and these rules with the rest of the team.
4. Read the `BRIEF.md` in your topic's folder, then read this file to the end.

## Working in one repository

- Work **only in your own team's folder**. Do not change anything outside it.
- Every change is saved in the history with the name of the person who made it. Changes outside your folder are seen and undone.
- Pull before you push, so you have your team's latest work.

## What every team hands in

Everything goes in your team's folder.

### 1. A working contract

- Written in Solidity and deployed on Sepolia. The HTLC team deploys on Sepolia and on Base Sepolia.
- Verified on Etherscan (Basescan for Base Sepolia), so anyone can read the code.
- Everything under "Must have" in your brief works.
- The code is in the `contracts` folder.

### 2. A simple web page

- One page that connects to MetaMask and does the main actions of your topic.
- It does not need to be beautiful. It needs to work.
- The code is in the `web` folder. README says how to start it with one command, for example `npx serve web`.
- MetaMask does not work on a file opened straight from your disk, so you need a small local server like the one above.

### 3. Real use

- At least **10 successful transactions** with your contract, from at least **3 different wallets**.
- The Etherscan links go in README.

### 4. The README

Fill in every part of the `README.md` in your folder:

- what your system does, in plain words, with one diagram;
- how it differs from the real protocol named in your brief;
- who did what;
- what AI did for you, and what you checked yourselves.

### 5. The presentation on 15 January

- 10 minutes, then about 5 minutes of questions.
- Your slides go in your team's folder as one PDF file named `slides.pdf`, by the same deadline as the code.
- A live demo on the test network. Keep some test ETH for it.
- Every member presents a part.
- The lecturer may ask any member about any part of the project, the code included. The questions at the end of your brief are only examples: expect other questions too.

## Marking: 9 points

| Part | Points | For whom | What we look at |
|---|---|---|---|
| Working product | 3 | the whole team | contract verified (1), every "Must have" works in the live demo (1), the page works (1) |
| Explanation | 2 | the whole team | README explains how it works, with a diagram (1), and compares it with the real protocol (1) |
| Your answers | 3 | each student | your answers on 15 January to questions about any part of the project, not only the ones in your brief |
| Your own work | 1 | each student | your line in "Who did what", and your own commits in your team's folder if you write code |

- The team of 4 also builds the "Extra for a team of 4" in its brief. Without it, the working product gets at most 2 points.
- Each project is marked against the list in its own brief, not against the other topics.

## Rules

- **Test networks only.** Never use real money.
- **Use a new wallet** for this project. Never share a seed phrase or a private key, not even with your team.
- **Never put a key in the repository.** Keep keys in a `.env` file. `.env` is in `.gitignore`, so git ignores it.
- **AI is allowed and expected** (Claude, Copilot or others). You must understand and be able to explain everything you hand in. "The AI wrote it" is not an answer on 15 January.
- **Members who write code commit their own work** from their own GitHub account.
- **We mark the repository as it is at 23:59 on Thursday 14 January 2027.**
- Copying another team's work is not allowed.

## A suggested plan

This plan is not marked. It is only a pace that works.

1. Read your brief. Study the real protocol on Etherscan. Draw how your system works.
2. Make the contract work in Remix. Then deploy it on Sepolia and verify it.
3. Build the page.
4. Make the 10 transactions and write README.
5. Make the slides, put them in your folder as `slides.pdf`, and practise the demo, start to end, at least once.

## Tools

- MetaMask, with test ETH on Sepolia from a faucet. The HTLC team also needs Base Sepolia.
- Remix for the contract, Etherscan to verify it and read it.
- For the page: plain HTML and JavaScript with ethers.js version 6.
- Git, GitHub and an editor such as VS Code.
