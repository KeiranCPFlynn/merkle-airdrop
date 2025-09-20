# Merkle Airdrop (Cyfrin Course Project)

This repository contains a demo **Merkle Airdrop** system built during the [Cyfrin Solidity Developer course](https://updraft.cyfrin.io/). It implements a simple ERC20 token ("BagelToken") and a Merkle-based airdrop contract that allows eligible addresses to claim tokens.

## ✨ Features
- **ERC20 BagelToken** using OpenZeppelin
- **Merkle Airdrop contract** with:
  - Merkle proof verification
  - EIP-712 typed-data signature check (`v,r,s`)
  - Claim tracking to prevent double-claims
- **Foundry scripts** for deploying to **Base Sepolia** testnet
- Example JSON proofs for claimants

## 🛠 Tech Stack
- Solidity `^0.8.24`  
- [Foundry](https://book.getfoundry.sh/) (forge / cast / anvil)  
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts)

## 📦 Deployed Contracts (Base Sepolia)
- **MerkleAirdrop:** `0xC045E4b558674E7B9cD544af3018Fbe9c3da2cE0`  
- **BagelToken:** `0xd00867224E4d766cbEF750325f6a3FA273592eC6`

## 🚀 Quickstart

### Deploy
```bash
forge script script/DeployMerkleAirdrop.s.sol:DeployMerkleAirdrop \
  --rpc-url baseSepolia \
  --account <your-keystore-account> \
  --broadcast
```

### Check Token Balance (example: airdrop contract’s balance)
```bash
cast call <BagelTokenAddress> "balanceOf(address)" <MerkleAirdropAddress> \
  --rpc-url baseSepolia
```

### Example Claim (this contract requires signature + proof)
1) Get the EIP-712 message hash **from the airdrop contract**:
```bash
cast call <MerkleAirdropAddress> \
  "getMessageHash(address,uint256)" \
  <claimantAddress> <amount> \
  --rpc-url baseSepolia
```

2) **Sign** that hash with the **claimant’s** wallet (must be imported in Foundry):
```bash
cast wallet sign --no-hash <MESSAGE_HASH_FROM_STEP_1> --account <claimantKeystoreAlias>
```

3) **Submit the claim** (supply `v r s` from the signature + the Merkle proof array):
```bash
cast send <MerkleAirdropAddress> \
  "claim(address,uint256,bytes32[],uint8,bytes32,bytes32)" \
  <claimantAddress> \
  <amount> \
  '["<proofHash1>","<proofHash2>", ...]' \
  <v> <r> <s> \
  --account <tx-sender-keystore-alias> \
  --rpc-url baseSepolia
```

> Note: This implementation uses both a Merkle proof and an EIP-712 signature for extra assurance. Many production airdrops use **Merkle-only** (no `v,r,s`), but this version demonstrates the fuller pattern.

## 🧪 Files of Interest
- `src/BagelToken.sol` — ERC20 token
- `src/MerkleAirdrop.sol` — airdrop contract (Merkle + EIP-712)
- `script/DeployMerkleAirdrop.s.sol` — Foundry deploy script
- `output.json` — example Merkle tree outputs (addresses, amounts, proofs)

## 📖 Acknowledgements
Built while following the excellent **Cyfrin Solidity Developer course** (Patrick Collins & team). This repo is intended for learning and demonstration purposes.
