# How Smart Contracts Work — A Deep Dive

> A thorough guide to understanding smart contracts: what they are, how they execute, what Solidity looks like, and how the EVM turns code into trustless agreements.

---

## Table of Contents

1. [What Is a Smart Contract?](#what-is-a-smart-contract)
2. [How Smart Contracts Are Different from Regular Code](#how-smart-contracts-are-different-from-regular-code)
3. [The Ethereum Virtual Machine (EVM)](#the-ethereum-virtual-machine-evm)
4. [Solidity — The Language of Smart Contracts](#solidity--the-language-of-smart-contracts)
5. [Anatomy of a Smart Contract](#anatomy-of-a-smart-contract)
6. [How a Contract Gets Deployed](#how-a-contract-gets-deployed)
7. [How a Contract Gets Called](#how-a-contract-gets-called)
8. [ABI — The Contract's Interface](#abi--the-contracts-interface)
9. [Gas — The Cost of Computation](#gas--the-cost-of-computation)
10. [Events and Logs](#events-and-logs)
11. [Common Vulnerabilities](#common-vulnerabilities)
12. [Real-World Examples](#real-world-examples)
13. [Conclusion](#conclusion)

---

## What Is a Smart Contract?

A **smart contract** is a program stored on a blockchain that runs automatically when predefined conditions are met — with no middleman, no central server, and no possibility of interference once deployed.

The term was coined by computer scientist Nick Szabo in 1994, long before Ethereum existed. His classic analogy: a vending machine.

> *"A vending machine encodes a contract: insert $1.50, receive a soda. No cashier needed. The machine enforces the terms automatically."*

Smart contracts work the same way — but for far more complex agreements:

- **DeFi lending:** "If the collateral value drops below 150% of the loan, automatically liquidate the position."
- **NFT royalties:** "Every time this NFT is resold, send 5% of the sale price to the original creator."
- **DAO voting:** "If a proposal receives more than 50% approval, execute the transfer automatically."

In every case: **code is law**. The contract executes exactly as written, for everyone, every time.

---

## How Smart Contracts Are Different from Regular Code

| Property | Regular Backend Code | Smart Contract |
|---|---|---|
| Where it runs | A company's server | Every node on the blockchain |
| Who controls it | The company | Nobody (after deployment) |
| Can it be changed? | Yes, anytime | No (usually immutable) |
| Transparency | Private (closed source) | Public (anyone can read) |
| Downtime possible? | Yes (server outage) | No (blockchain always running) |
| Trust required? | Yes (trust the company) | No (trust the math) |
| Cost to run | Server fees | Gas fees paid by the caller |

The most important difference is **immutability**. Once a smart contract is deployed to Ethereum mainnet, its code is permanent. Nobody — not even the developer who wrote it — can modify or delete it. This is both the greatest strength and the greatest risk of smart contracts.

---

## The Ethereum Virtual Machine (EVM)

Smart contracts don't run directly on hardware. They run on the **Ethereum Virtual Machine (EVM)** — a sandboxed, deterministic computation engine that every Ethereum node runs identically.

### How the EVM Works

```
Your Solidity Code
       ↓
   Compiler (solc)
       ↓
   Bytecode (low-level machine instructions)
       ↓
   Deployed to the blockchain (stored permanently)
       ↓
   EVM on every node executes it identically
       ↓
   Consensus: all nodes agree on the result
```

The EVM is **stack-based** — it operates on a last-in, first-out data structure — and is **Turing-complete**, meaning it can theoretically compute anything. Gas limits prevent infinite loops from halting the network.

### EVM Compatibility

Because the EVM is a standard, many blockchains implement it too. This means Solidity contracts can run on multiple chains:

| Chain | EVM Compatible? |
|---|---|
| Ethereum | ✅ Native |
| BNB Smart Chain | ✅ Yes |
| Polygon | ✅ Yes |
| Arbitrum | ✅ Yes (L2) |
| Optimism | ✅ Yes (L2) |
| Avalanche C-Chain | ✅ Yes |
| Solana | ❌ No (different VM) |

---

## Solidity — The Language of Smart Contracts

**Solidity** is the most widely used language for writing Ethereum smart contracts. It is:

- **Statically typed** — variable types are declared explicitly
- **Contract-oriented** — built around the `contract` keyword
- **Influenced by** JavaScript, Python, and C++
- **Compiled** — converted to EVM bytecode before deployment

Other smart contract languages exist — **Vyper** (Python-like, more secure by design), **Yul** (low-level assembly), and **Fe** (Rust-like) — but Solidity dominates the ecosystem.

### Basic Solidity Syntax

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract HelloWorld {
    string public message;

    constructor(string memory _message) {
        message = _message;
    }

    function updateMessage(string memory _newMessage) public {
        message = _newMessage;
    }
}
```

Key observations:
- `pragma solidity ^0.8.20` — specifies the compiler version
- `constructor` — runs once at deployment, sets initial state
- `public` — makes the function or variable accessible externally
- `string memory` — `memory` means the variable exists only during the function call (not stored on-chain)

---

## Anatomy of a Smart Contract

Let's build a more complete contract and dissect every part.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @title SimpleBank — A minimal on-chain bank
/// @author Your Name
contract SimpleBank {

    // ─────────────────────────────────────────
    // STATE VARIABLES  (stored permanently on-chain)
    // ─────────────────────────────────────────

    address public owner;                          // The deployer's address
    mapping(address => uint256) private balances;  // Each user's balance

    // ─────────────────────────────────────────
    // EVENTS  (emitted to the transaction log)
    // ─────────────────────────────────────────

    event Deposited(address indexed user, uint256 amount);
    event Withdrawn(address indexed user, uint256 amount);

    // ─────────────────────────────────────────
    // MODIFIERS  (reusable conditions)
    // ─────────────────────────────────────────

    modifier onlyOwner() {
        require(msg.sender == owner, "Not the owner");
        _;   // Continue executing the function body
    }

    modifier hasSufficientBalance(uint256 amount) {
        require(balances[msg.sender] >= amount, "Insufficient balance");
        _;
    }

    // ─────────────────────────────────────────
    // CONSTRUCTOR  (runs once, at deployment)
    // ─────────────────────────────────────────

    constructor() {
        owner = msg.sender;   // The deployer becomes the owner
    }

    // ─────────────────────────────────────────
    // FUNCTIONS
    // ─────────────────────────────────────────

    /// @notice Deposit ETH into your account
    function deposit() public payable {
        require(msg.value > 0, "Send some ETH");
        balances[msg.sender] += msg.value;
        emit Deposited(msg.sender, msg.value);
    }

    /// @notice Withdraw ETH from your account
    function withdraw(uint256 amount) public hasSufficientBalance(amount) {
        balances[msg.sender] -= amount;

        // Transfer ETH back to the caller
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");

        emit Withdrawn(msg.sender, amount);
    }

    /// @notice Check your balance (read-only, free)
    function getBalance() public view returns (uint256) {
        return balances[msg.sender];
    }

    /// @notice Only the owner can see anyone's balance
    function getBalanceOf(address user) public view onlyOwner returns (uint256) {
        return balances[user];
    }
}
```

### Key Components Explained

#### State Variables
```solidity
address public owner;
mapping(address => uint256) private balances;
```
State variables are stored **permanently on the blockchain**. Every change to a state variable costs gas. `mapping` is Solidity's key-value store — here it maps wallet addresses to their ETH balances.

#### `msg.sender` and `msg.value`
These are **global variables** available inside every function:
- `msg.sender` — the address that called this function
- `msg.value` — the amount of ETH sent with the call (in wei; 1 ETH = 10¹⁸ wei)

#### Function Visibility
| Keyword | Who can call it |
|---|---|
| `public` | Anyone, from inside or outside |
| `private` | Only this contract |
| `internal` | This contract and derived contracts |
| `external` | Only from outside the contract |

#### `view` vs `pure` vs State-Changing
| Type | Reads state? | Modifies state? | Costs gas? |
|---|---|---|---|
| State-changing | ✅ | ✅ | Yes |
| `view` | ✅ | ❌ | No (if called externally) |
| `pure` | ❌ | ❌ | No (if called externally) |

#### `require`
```solidity
require(condition, "Error message");
```
If the condition is false, the transaction **reverts** — all changes are undone, and the error message is returned. This is Solidity's primary input validation tool.

#### Modifiers
```solidity
modifier onlyOwner() {
    require(msg.sender == owner, "Not the owner");
    _;
}
```
Modifiers are reusable pre-conditions attached to functions. The `_;` is a placeholder where the function body executes.

---

## How a Contract Gets Deployed

Deployment is a special transaction with no recipient address (`to` = null). The transaction data contains the contract's compiled bytecode.

```
Step 1: Write Solidity code
Step 2: Compile → get bytecode + ABI
Step 3: Send deployment transaction (no "to" address)
Step 4: EVM executes the constructor
Step 5: Bytecode stored at a new address on-chain
Step 6: Contract is now live and permanent
```

The contract's address is deterministically derived from the deployer's address and their current nonce:

```
contract_address = keccak256(deployer_address + nonce)[last 20 bytes]
```

This means you can predict a contract's address before deploying it — a technique used in advanced patterns like CREATE2.

### What the Deployment Transaction Looks Like

```
From    : 0xYourWallet
To      : (empty — no recipient)
Value   : 0 ETH
Data    : 0x608060405234801561001057600080fd...  ← compiled bytecode
Gas     : ~500,000 (varies by contract size)
```

---

## How a Contract Gets Called

After deployment, calling a function is another transaction — but this time `to` is the contract address, and `data` encodes which function to call and with what arguments.

```
From    : 0xCallerWallet
To      : 0xContractAddress
Value   : 1000000000000000000  (1 ETH, if calling deposit())
Data    : 0xd0e30db0             ← function selector for deposit()
Gas     : ~50,000
```

### Function Selectors

Every function has a **4-byte selector** computed as:

```
selector = keccak256("functionName(paramTypes)")[0:4]
```

Example:
```
keccak256("transfer(address,uint256)") → 0xa9059cbb...
First 4 bytes: 0xa9059cbb
```

When you click "transfer" on Etherscan or call it from code, this 4-byte value is prepended to the encoded arguments in the transaction data. The EVM reads these bytes to know which function to execute.

---

## ABI — The Contract's Interface

The **ABI** (Application Binary Interface) is a JSON description of a contract's public functions and events. It tells external applications (like a frontend or Etherscan) how to encode calls and decode responses.

### Example ABI (partial)

```json
[
  {
    "type": "function",
    "name": "deposit",
    "inputs": [],
    "outputs": [],
    "stateMutability": "payable"
  },
  {
    "type": "function",
    "name": "withdraw",
    "inputs": [
      { "name": "amount", "type": "uint256" }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "event",
    "name": "Deposited",
    "inputs": [
      { "name": "user", "type": "address", "indexed": true },
      { "name": "amount", "type": "uint256", "indexed": false }
    ]
  }
]
```

### How a dApp Uses the ABI

```javascript
// Using ethers.js
const provider = new ethers.BrowserProvider(window.ethereum);
const signer   = await provider.getSigner();

const contract = new ethers.Contract(CONTRACT_ADDRESS, ABI, signer);

// Call deposit() and send 1 ETH
await contract.deposit({ value: ethers.parseEther("1.0") });

// Call withdraw(500000000000000000) — 0.5 ETH in wei
await contract.withdraw(ethers.parseEther("0.5"));
```

The ABI + contract address is everything a frontend needs to interact with a deployed contract. This is why verifying and publishing your ABI on Etherscan is standard practice.

---

## Gas — The Cost of Computation

Every EVM operation has a fixed gas cost. Gas serves two purposes:
1. **Compensates validators** for running the computation
2. **Prevents abuse** — infinite loops are halted when gas runs out

### How Gas Fees Are Calculated

```
Total Fee = Gas Used × Gas Price (in Gwei)
```

Since EIP-1559 (August 2021), the fee structure is:

```
Gas Price = Base Fee + Priority Fee (tip)
```

- **Base Fee** — set by the protocol, burned (not given to validators)
- **Priority Fee** — optional tip to incentivize faster inclusion

### Gas Costs for Common Operations

| Operation | Approximate Gas |
|---|---|
| ETH transfer | 21,000 |
| ERC-20 token transfer | ~65,000 |
| Uniswap swap | ~150,000 |
| Deploy a simple contract | ~200,000–500,000 |
| Complex DeFi interaction | ~500,000+ |

### Gas Optimization Tips

```solidity
// ❌ Expensive — reads from storage 3 times
function bad() public view returns (uint256) {
    return balances[msg.sender] + balances[msg.sender] + balances[msg.sender];
}

// ✅ Cheap — reads from storage once, uses memory variable
function good() public view returns (uint256) {
    uint256 bal = balances[msg.sender];  // one SLOAD
    return bal + bal + bal;
}
```

Key rule: **storage reads/writes (SLOAD/SSTORE) are the most expensive EVM operations**. Cache storage values in `memory` variables whenever possible.

---

## Events and Logs

Events are Solidity's logging mechanism. They write data to the **transaction receipt** — not to contract storage — making them cheap and ideal for off-chain indexing.

```solidity
event Transfer(address indexed from, address indexed to, uint256 value);

// Inside a function:
emit Transfer(msg.sender, recipient, amount);
```

### `indexed` Parameters

Marking a parameter `indexed` allows filtering by that value in queries. Up to 3 parameters can be indexed per event.

```javascript
// Query all Transfer events where `from` is a specific address
const filter  = contract.filters.Transfer("0xYourAddress");
const events  = await contract.queryFilter(filter, startBlock, endBlock);
```

### Why Events Matter

- **Much cheaper than storage** — emitting an event costs ~375 gas vs ~20,000 for writing to storage
- **The Graph protocol** indexes events to power DeFi dashboards
- **Etherscan** displays them in the "Logs" tab of every transaction
- **Frontend apps** listen to events in real-time with `contract.on("Transfer", callback)`

---

## Common Vulnerabilities

Smart contracts are immutable once deployed. A bug is permanent. Here are the most important vulnerabilities to understand.

### 1. Reentrancy Attack

The most famous exploit — responsible for the 2016 DAO hack ($60M stolen).

```solidity
// ❌ VULNERABLE — sends ETH before updating balance
function withdraw(uint256 amount) public {
    require(balances[msg.sender] >= amount);

    // Attacker's contract can call withdraw() again HERE
    // before the balance is updated ↓
    (bool success, ) = msg.sender.call{value: amount}("");
    require(success);

    balances[msg.sender] -= amount;  // Too late!
}

// ✅ SAFE — update state BEFORE external call
function withdraw(uint256 amount) public {
    require(balances[msg.sender] >= amount);
    balances[msg.sender] -= amount;  // Update first
    (bool success, ) = msg.sender.call{value: amount}("");
    require(success);
}
```

**Rule:** Always follow the **Checks → Effects → Interactions** pattern. Update all state variables before making external calls.

---

### 2. Integer Overflow / Underflow

Before Solidity 0.8.0, arithmetic could silently wrap around:

```solidity
// In Solidity < 0.8.0:
uint8 x = 255;
x += 1;   // x becomes 0 — silent overflow!
```

Solidity 0.8.0+ reverts automatically on overflow/underflow. Always use a compiler version ≥ 0.8.0.

---

### 3. tx.origin Authentication

```solidity
// ❌ VULNERABLE — phishing attack possible
function transfer(address to, uint256 amount) public {
    require(tx.origin == owner);   // tx.origin is the original EOA
    // ...
}

// ✅ SAFE
function transfer(address to, uint256 amount) public {
    require(msg.sender == owner);  // msg.sender is the direct caller
    // ...
}
```

`tx.origin` is the wallet that originally initiated the transaction chain. An attacker can trick the owner into calling a malicious contract, which then calls your contract — `tx.origin` would still be the owner. Use `msg.sender` for authentication.

---

### 4. Unchecked Return Values

```solidity
// ❌ DANGEROUS — ignores whether the transfer succeeded
someToken.transfer(recipient, amount);

// ✅ SAFE — always check ERC-20 return values
bool success = someToken.transfer(recipient, amount);
require(success, "Transfer failed");

// Or use OpenZeppelin's SafeERC20:
// safeTransfer(recipient, amount);
```

---

## Real-World Examples

### ERC-20 Token Contract

The ERC-20 standard defines a common interface for fungible tokens. Every token on Ethereum (USDC, LINK, UNI) is an ERC-20 contract.

Core functions every ERC-20 must implement:

```solidity
function totalSupply() external view returns (uint256);
function balanceOf(address account) external view returns (uint256);
function transfer(address to, uint256 amount) external returns (bool);
function allowance(address owner, address spender) external view returns (uint256);
function approve(address spender, uint256 amount) external returns (bool);
function transferFrom(address from, address to, uint256 amount) external returns (bool);
```

The `approve` + `transferFrom` pattern enables DeFi protocols to spend tokens on your behalf — this is what happens when you click "Approve" on Uniswap before a swap.

---

### Uniswap V2 — AMM in One Formula

Uniswap's entire pricing logic is one equation:

```
x × y = k
```

Where `x` and `y` are the reserves of two tokens, and `k` is a constant. Every swap changes `x` and `y` but must keep `k` the same. The price you receive is determined entirely by the ratio `x/y` — no order book, no market makers, just math enforced by a smart contract.

---

## Conclusion

Smart contracts are the foundational primitive of the decentralized web. Understanding how they work — from EVM bytecode to Solidity syntax, from ABI encoding to gas optimization — gives you a significant edge whether you're building dApps, auditing protocols, or simply trying to understand what actually happens when you click "Approve" on a DeFi interface.

**Key takeaways from this article:**

- Smart contracts are immutable programs stored on a blockchain, executed by the EVM
- Solidity compiles to EVM bytecode; the ABI describes the contract's interface to the outside world
- State variables are stored permanently; events are cheap logs; `memory` variables are temporary
- Gas measures computational work; every operation has a cost
- The three most critical security patterns: **Checks-Effects-Interactions**, use `msg.sender` not `tx.origin`, always check return values
- ERC-20 and AMMs (like Uniswap) are real-world examples of what smart contracts make possible

The best next step: deploy the `SimpleBank` contract from this article on Sepolia testnet, call its functions, and read the transaction logs on Etherscan. Theory becomes intuition the moment you interact with a contract you wrote yourself.

---

## Further Reading

- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) — audited, reusable contract building blocks
- [Ethereum EVM Opcodes](https://www.evm.codes/) — interactive opcode reference
- [Smart Contract Security by OpenZeppelin](https://blog.openzeppelin.com/reentrancy-after-istanbul)
- [How to Use a Crypto Testnet](../crypto-testnet-guide/README.md) ← Previous article in this series

---

## License

Released under the [MIT License](LICENSE). Free to use, share, and adapt.

---

*Found this useful? Star the repo ⭐ and share it with someone learning Web3.*
