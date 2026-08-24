---
title: Create a prediction market on Ethereum
description: "Build a working binary prediction market in Solidity: mint fully collateralized YES and NO outcome shares as ERC-20 tokens, resolve the market with an oracle, and redeem winning shares for ETH. You will deploy the contracts locally and interact with every function."
author: "{{TBD: coordinate byline with BuidlGuidl (rin-st built the full challenge)}}"
tags: ["solidity", "smart contracts", "erc-20", "oracles", "defi"]
skill: intermediate
lang: en
published: "{{TBD}}"
breadcrumb: Prediction market
source: SpeedRunEthereum
sourceUrl: https://speedrunethereum.com/challenge/prediction-markets
---

Prediction markets let people trade on the outcome of future events, and the prices of those trades reveal what the market collectively believes. During the 2024 US election, onchain prediction markets settled billions of dollars of positions without a traditional intermediary. In this tutorial you will build the core primitive that powers them: a binary market with two fully collateralized outcome tokens, an oracle that reports the result, and a redemption function that pays winners.

By the end you will be able to:

- Explain how binary outcome shares represent probability
- Write a market contract that mints and redeems paired [ERC-20](/developers/docs/standards/tokens/erc-20/) outcome tokens
- Use a minimal [oracle](/developers/docs/oracles/) pattern to bring a real-world result onchain
- Deploy everything to a local chain and exercise the full lifecycle: mint, trade, resolve, redeem

## Prerequisites {#prerequisites}

You should be comfortable with Solidity basics (functions, mappings, `payable`, modifiers) and have used a development framework before. If you are new to smart contracts, start with the [smart contracts docs](/developers/docs/smart-contracts/) and come back.

You need Node.js (v20+), Git, and Yarn installed.

## How a binary prediction market works {#how-it-works}

A binary market asks a yes-or-no question with a fixed resolution date, for example:

> Will candidate A win the election?

The market issues two tokens: **YES** and **NO**. The core invariant is that one YES plus one NO is always redeemable for a fixed payout, in our case 0.01 ETH. Before resolution, a complete pair is worth exactly its collateral. After resolution, the winning token redeems for the full 0.01 ETH and the losing token is worth zero.

Because a pair is always worth 0.01 ETH, the prices of YES and NO must sum to 0.01 ETH. If traders pay 0.007 ETH for YES on a secondary market, the market is implying a 70% probability of YES. That is the entire trick: prices become probabilities.

This "complete set" model is the primitive underneath production prediction markets. Pricing and liquidity are layered on top by exchanges or automated market makers; we keep those out of scope here and point to a full implementation at the end.

## Project setup {#project-setup}

We use Scaffold-ETH 2 because it gives us a local chain, deployment scripts, and an auto-generated contract UI, so we can exercise the market without writing a frontend. If you prefer plain Foundry or Hardhat, the contracts work unchanged; you will just interact from the console instead.

```bash
npx create-eth@latest prediction-market
# choose: Foundry
cd prediction-market
```

Start the local chain in one terminal:

```bash
yarn chain
```

Keep it running. Contracts we write next go in `packages/foundry/contracts/`.

## The outcome token {#outcome-token}

Create `packages/foundry/contracts/OutcomeToken.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import { ERC20 } from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

/// @notice A minimal ERC-20 whose supply is controlled by the market contract.
contract OutcomeToken is ERC20 {
    error OutcomeToken__OnlyMarket();

    address public immutable market;

    constructor(string memory name, string memory symbol) ERC20(name, symbol) {
        market = msg.sender; // the market deploys both tokens
    }

    modifier onlyMarket() {
        if (msg.sender != market) revert OutcomeToken__OnlyMarket();
        _;
    }

    function mint(address to, uint256 amount) external onlyMarket {
        _mint(to, amount);
    }

    function burn(address from, uint256 amount) external onlyMarket {
        _burn(from, amount);
    }
}
```

Two things to note:

- `market` is set to `msg.sender` in the constructor. The market contract deploys both tokens itself, so only it can ever mint or burn. No extra access-control setup is needed.
- The tokens are otherwise standard ERC-20s: holders can transfer them freely, which is what makes secondary trading (and therefore price discovery) possible.

## The market contract {#market-contract}

Create `packages/foundry/contracts/PredictionMarket.sol`. We will build it in four steps.

### State and construction {#state-and-construction}

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import { OutcomeToken } from "./OutcomeToken.sol";

contract PredictionMarket {
    error PredictionMarket__OnlyOracle();
    error PredictionMarket__TooEarlyToResolve();
    error PredictionMarket__AlreadyResolved();
    error PredictionMarket__NotResolvedYet();
    error PredictionMarket__WrongEthAmount();
    error PredictionMarket__AmountIsZero();
    error PredictionMarket__EthTransferFailed();

    event SetsMinted(address indexed account, uint256 sets);
    event SetsBurned(address indexed account, uint256 sets);
    event MarketResolved(bool yesWon);
    event Redeemed(address indexed account, uint256 shares, uint256 ethPaid);

    uint256 public constant PAYOUT_PER_SHARE = 0.01 ether;

    string public question;
    address public immutable oracle;
    uint256 public immutable resolutionTime;
    OutcomeToken public immutable yesToken;
    OutcomeToken public immutable noToken;

    bool public resolved;
    bool public yesWon;

    constructor(string memory _question, address _oracle, uint256 _resolutionTime) {
        question = _question;
        oracle = _oracle;
        resolutionTime = _resolutionTime;
        yesToken = new OutcomeToken("Yes Share", "YES");
        noToken = new OutcomeToken("No Share", "NO");
    }
}
```

Walking through the state:

- `PAYOUT_PER_SHARE` is the fixed collateral behind each complete set: 0.01 ETH.
- `question` is stored onchain so the market is self-describing.
- `oracle` is the only address allowed to report the outcome. We keep it as a single trusted address here and discuss the trust implications below.
- `resolutionTime` is a Unix timestamp before which the oracle cannot report. This prevents settling the market early.
- `yesToken` and `noToken` are deployed by the constructor, which is what wires up the `onlyMarket` permission in `OutcomeToken`.
- `resolved` and `yesWon` together hold the market state after reporting.

### Minting and burning complete sets {#minting-sets}

```solidity
    /// @notice Deposit ETH, receive an equal number of YES and NO shares.
    function mintSets(uint256 sets) external payable {
        if (sets == 0) revert PredictionMarket__AmountIsZero();
        if (msg.value != sets * PAYOUT_PER_SHARE) revert PredictionMarket__WrongEthAmount();

        yesToken.mint(msg.sender, sets);
        noToken.mint(msg.sender, sets);
        emit SetsMinted(msg.sender, sets);
    }

    /// @notice Burn an equal number of YES and NO shares, get the collateral back.
    function burnSets(uint256 sets) external {
        if (sets == 0) revert PredictionMarket__AmountIsZero();

        yesToken.burn(msg.sender, sets);
        noToken.burn(msg.sender, sets);
        emit SetsBurned(msg.sender, sets);

        (bool ok, ) = msg.sender.call{ value: sets * PAYOUT_PER_SHARE }("");
        if (!ok) revert PredictionMarket__EthTransferFailed();
    }
```

`mintSets` is the only way shares come into existence, and it requires exact collateral: minting 5 sets costs exactly 0.05 ETH. Because every YES/NO pair is backed by 0.01 ETH held in the contract, the market is always fully solvent, no matter who trades what.

`burnSets` is the inverse: anyone holding a complete pair can exit at face value at any time before or after resolution. Note that `burn` reverts inside the token if the caller's balance is insufficient, so we do not need a separate balance check.

To take a directional position, a user mints sets and then sells the side they disbelieve on any secondary venue (or simply transfers it). That separation, solvency in the market contract and price discovery outside it, keeps the core contract small and auditable.

### Resolving with the oracle {#resolving}

```solidity
    function resolve(bool _yesWon) external {
        if (msg.sender != oracle) revert PredictionMarket__OnlyOracle();
        if (block.timestamp < resolutionTime) revert PredictionMarket__TooEarlyToResolve();
        if (resolved) revert PredictionMarket__AlreadyResolved();

        resolved = true;
        yesWon = _yesWon;
        emit MarketResolved(_yesWon);
    }
```

The checks matter more than the assignment: only the oracle, only after `resolutionTime`, and only once. A blockchain cannot observe election results by itself; some external party has to report them, which is the [oracle problem](/developers/docs/oracles/). A single trusted reporter is the simplest possible design and also the weakest: whoever controls that key controls the payout. Production systems replace it with decentralized or optimistic oracle networks; the challenge linked at the end walks through three of those architectures.

### Redeeming winnings {#redeeming}

```solidity
    function redeem(uint256 shares) external {
        if (!resolved) revert PredictionMarket__NotResolvedYet();
        if (shares == 0) revert PredictionMarket__AmountIsZero();

        OutcomeToken winning = yesWon ? yesToken : noToken;
        winning.burn(msg.sender, shares);

        uint256 payout = shares * PAYOUT_PER_SHARE;
        emit Redeemed(msg.sender, shares, payout);

        (bool ok, ) = msg.sender.call{ value: payout }("");
        if (!ok) revert PredictionMarket__EthTransferFailed();
    }
```

After resolution, each winning share redeems for the full 0.01 ETH. Losing shares are simply never redeemable; their collateral is what funds the winners' upside. We burn before sending ETH (checks-effects-interactions), so a reentrant call finds the shares already gone.

## Deploy and interact {#deploy-and-interact}

Create the deploy script `packages/foundry/script/DeployPredictionMarket.s.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import { Script } from "forge-std/Script.sol";
import { PredictionMarket } from "../contracts/PredictionMarket.sol";

contract DeployPredictionMarket is Script {
    function run() external {
        vm.startBroadcast();
        new PredictionMarket(
            "Will the green car win the race?",
            msg.sender,               // you are the oracle on the local chain
            block.timestamp + 60      // resolvable one minute from now
        );
        vm.stopBroadcast();
    }
}
```

Deploy it:

```bash
yarn deploy
```

Then start the app and open the Debug Contracts page:

```bash
yarn start
# open http://localhost:3000/debug
```

The Debug page is generated from your contract's ABI, so every function above appears as a form. Walk the full lifecycle:

1. **Mint.** Call `mintSets` with `sets = 5` and `value = 0.05` ETH. Check `yesToken` and `noToken` balances: both are 5.
2. **Trade.** Transfer your 5 NO shares to a second address (use another burner wallet). You are now long YES; they are long NO.
3. **Resolve.** After a minute, call `resolve(true)`. Calling it again reverts with `PredictionMarket__AlreadyResolved`, and calling from a non-oracle address reverts with `PredictionMarket__OnlyOracle`.
4. **Redeem.** Call `redeem(5)`. Your wallet receives 0.05 ETH. The NO holder's `redeem` call reverts, because `burn` is attempted on the winning token they do not hold.

If each step behaves as described, you have a working, fully collateralized prediction market.

## Security considerations {#security}

Three things separate this teaching contract from production code:

- **Oracle trust.** One key decides the outcome. Decentralized reporting, dispute windows, and economic incentives exist precisely because this is unacceptable at real stakes.
- **No pricing layer.** We deliberately push price discovery offchain. Onchain AMM pricing introduces its own attack surface (manipulation near resolution, sandwiching), which deserves study before you add it.
- **Denial-of-service via receive.** `redeem` and `burnSets` send ETH with `call` and revert on failure, which is correct for the caller's own funds, but think carefully before ever sending ETH to addresses a third party controls in a loop.

## Going further {#going-further}

This tutorial is the companion to the full [prediction markets challenge on Speedrun Ethereum](https://speedrunethereum.com/challenge/prediction-markets), where the same primitive grows into a complete dapp: an onchain pricing mechanism whose token prices track implied probability, a liquidity-provider role with locked collateral, and a trading frontend, with you playing all three roles (LP, oracle, trader). If you want the oracle side treated properly, the [oracles challenge](https://speedrunethereum.com/challenge/oracles) builds whitelist, staking, and optimistic oracle systems.

## Further reading {#further-reading}

- [ERC-20 token standard](/developers/docs/standards/tokens/erc-20/)
- [Oracles](/developers/docs/oracles/)
- [Smart contract security](/developers/docs/smart-contracts/security/)
- [Scaffold-ETH 2 documentation](https://docs.scaffoldeth.io/)
