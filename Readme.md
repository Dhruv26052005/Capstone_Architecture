# 🎭 BluffVault Protocol

BluffVault is a 100% decentralized, non-custodial, peer-to-peer psychological bluffing game built natively on the Solana blockchain using the **Anchor Framework**. 

The protocol operates independently of any centralized server-side environments, Web2 middlewares, or off-chain tracking databases. Absolute interaction privacy (hiding actual wagers) is handled deterministically via an on-chain cryptographic **Commit-Reveal Scheme** executing directly between the user's client wallet interface and the Solana runtime.

---

## 🎯 Protocol Purpose & Core Mechanics

* **Trustless Escrow Environment:** Secures entry fees ($5.00 worth of tokens/lamports) and dynamic round wagers safely in an isolated program-derived container.
* **Asymmetric Data Privacy:** Implements client-side commitment hashing to allow players to bluff or declare honesty without leaking raw ledger records to opponents scanning block explorers.
* **Automated Decentralized Arbitration:** Resolves disputes, scores metrics, handles timeout slashing, and distributes final reward pools pro-rata based entirely on verified cryptographic states.

---

## 🛠️ On-Chain Instructions & Workflow Sequences

1. **`initialize_match(ctx, match_id)`**
   Allocates memory and deploys a clean `MatchRoom` state instance on-chain.
2. **`join_match(ctx)`**
   Locks exactly $5.00 safety entry fee from the client wallet into the `EscrowVault` PDA and registers their `Pubkey`.
3. **`commit_stake(ctx, commitment_hash, public_claim)`**
   Saves the 32-byte hash block of the hidden move and shifts the action flag to the target responder.
4. **`respond_stake(ctx, action_flag)`**
   Allows the subsequent player to read the state via an RPC stream and write a `Pass` or `Challenge` flag.
5. **`reveal_stake(ctx, raw_stake, secret_salt)`**
   The bluffer reveals their raw input. The contract computes a runtime hash verification match (`Keccak256(raw_stake + salt) == active_commitment`). Settle points array.
6. **`enforce_timeout(ctx)`**
   Security mechanism: If any player stalls the transaction rotation beyond 15 seconds, any participant can call this function to slash their safety deposit.
7. **`settle_and_claim(ctx)`**
   Executes on Round 5 completion. Reads point arrays and issues pro-rata winnings back to player wallets.

---

# 🔒 BluffVault Protocol Security Specifications & Guardrails

This document outlines the strict validation controls, parameters, and error handling mechanisms enforced at the Solana smart contract instructions boundary for the BluffVault program.

---

## 🛠️ Main Error Paths & Core Security Checks

Every transaction passing through the protocol runtime environment must validate against these explicit guardrails before mutating any on-chain game state:

### 1. Entry Fee Validation
* **Error Token:** `InvalidEntryFee`
* **Security Control:** Evaluates the incoming transaction layer capital. The program automatically rolls back state changes and aborts execution if the deposit amount does not exactly match the initialization configuration.

### 2. Room Capacity Verification
* **Error Token:** `RoomFull`
* **Security Control:** Enforces strict boundary rules on the player array register. The contract automatically rejects connection requests if the registered user keys have already reached the maximum room capacity limit.

### 3. Execution Sequence Control
* **Error Token:** `InvalidTurn`
* **Security Control:** Prevents out-of-turn data injection vulnerabilities. The contract asserts that the transaction signer perfectly maps to the active turn counter pointer before updating any sub-round arrays.

### 4. Double Resolution Protection
* **Error Token:** `BluffAlreadyResolved`
* **Security Control:** Blocks transaction exploitation vectors. Once a challenge or pass state is marked on a specific turn block, any secondary attempt to trigger a duplicate challenge window is instantly rejected.

### 5. Double Withdrawal Prevention
* **Error Token:** `RewardAlreadyClaimed`
* **Security Control:** Hardened financial check guarding the escrow vaults. Validates withdrawal parameters to verify assets have not been extracted previously, preventing multi-payout or pool draining exploits.

### 6. Escrow Invariant Verification
* **Error Token:** `InsufficientVaultBalance`
* **Security Control:** A strict liquidity safety check. Evaluates the Program-Derived Address (PDA) token balance to guarantee the vault has sufficient funds before releasing any pro-rata payout weights to player accounts.

### 7. Signer Authority Enforcement
* **Error Token:** `UnauthorizedSigner`
* **Security Control:** Core wallet authorization guardrail. Validates transaction signatures to ensure that only the verified private key owner of the registered wallet can authorize and sign off on active game transactions.


# 🏗️ Technical Protocol Architecture Spec

This document outlines the visual layout bounds, program boundaries, and persistent memory footprints used by the BluffVault smart contract environment.

---

## 📊 Visual Protocol Flow & Component Matrix

The following architecture chart maps the core interactions between user wallets and the non-custodial Solana runtime layers. 

*(GitHub will automatically render this as a dynamic flowchart diagram on your repository page)*

```mermaid
graph TD
    classDef wallet fill:#ffffff,stroke:#4a5568,stroke-width:2px,border-radius:5px;
    classDef program fill:#ebf8ff,stroke:#2b6cb0,stroke-width:2px,stroke-dasharray: 5 5;
    classDef storage fill:#e6fffa,stroke:#319795,stroke-width:2px;

    W1[Player 1: Bluffer Wallet]:::wallet
    W2[Player 2: Responder Wallet]:::wallet

    subgraph Solana_On_Chain_Layer [Solana BPF Runtime Environment]
        BP[BluffVault Core Anchor Program]:::program
        GS_PDA[PDA Account: MatchRoom State Account]:::storage
        EV_PDA[PDA Account: Secure Escrow Vault]:::storage
    end

    %% Flow Steps
    W1 -- "1. commit_stake [Sends Hash + Claim String]" --> BP
    BP -- "2. Write Hash & Public Claim to Storage" --> GS_PDA
    W2 -- "3. Read Live Context Stream via RPC Node" --> GS_PDA
    W2 -- "4. respond_stake [Flags Challenge or Pass Status]" --> BP
    BP -- "5. Mutate Response State Flag & Freeze Pipeline" --> GS_PDA
    W1 -- "6. reveal_stake [Sends Raw Stake + Secret Salt]" --> BP
    BP -- "7. Execute Runtime Hash Verification Match" --> BP
    BP -- "8. Mutate Vault Point Array Weights" --> GS_PDA
    
    %% Capital Operations
    W1 & W2 -- "Join & Initialization Deposit" --> BP
    BP --> EV_PDA
    GS_PDA -- "Round 5 Complete: Read Allocation Weights" --> BP
    EV_PDA -- "Release Pro-Rata Settlement Tokens" --> W1 & W2


