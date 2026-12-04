> **Роль:** вёл проект токена целиком (2019): спецификация контракта,
> запуск и листинг IEO на бирже Exrates.me. Контракт ERC-20 с вестингом
> и сжиганием токенов.

Below is a polished English version suitable for a **GitHub README**.

---

# Diamond Open Market (DOM) Smart Contract Overview

This repository contains the source code of an **Ethereum smart contract** written in **Solidity 0.5.7**. It implements an **ERC-20** token with additional features such as token locking (vesting), token burning, and owner-controlled administrative functions.

## Token Information

The contract defines the following token:

* **Name:** Diamond Open Market
* **Symbol:** DOM
* **Decimals:** 18
* **Initial Supply:** 6,000,000,000 DOM

---

# Features

## 1. Standard ERC-20 Token

The contract fully implements the ERC-20 standard and includes all common functions:

* `transfer()`
* `approve()`
* `transferFrom()`
* `balanceOf()`
* `allowance()`
* `totalSupply()`

This makes the token compatible with standard Ethereum wallets, exchanges, and DeFi applications.

---

## 2. Ownership

The contract uses the **Ownable** pattern.

The owner can:

* transfer ownership to another address;
* renounce ownership;
* execute administrative functions restricted by the `onlyOwner` modifier.

---

## 3. Token Burning

The owner can permanently burn their own tokens using:

```solidity
burn(uint256 value)
```

Burning tokens reduces the total token supply.

---

## 4. Token Locking (Vesting)

One of the main features of this contract is the ability to lock tokens for specific addresses until predefined unlock dates.

Example:

```
Address A
Balance: 100,000 DOM

Locked:
80,000 DOM
for 365 days
```

In this case, the holder can transfer only **20,000 DOM** until the lock expires.

The contract also supports **multiple vesting stages**.

For example:

* 70% unlocked after 1 year
* 20% unlocked after 2 years
* 10% unlocked after 3 years

The vesting schedule is implemented using an array of `Batch` structures.

---

## 5. `approveAndCall`

The contract includes the additional function:

```solidity
approveAndCall(...)
```

This allows a user to approve token spending and immediately notify another smart contract.

This functionality is commonly used for:

* ICOs
* staking contracts
* decentralized exchanges
* DeFi protocols

---

## 6. Recovery of ERC-20 Tokens

If another ERC-20 token is accidentally sent to this contract, the owner can recover it using:

```solidity
withdrawERC20(...)
```

This is a common administrative function found in many token contracts.

---

# Token Creation

During deployment, the constructor executes:

```solidity
_mint(recipient, INITIAL_SUPPLY);
```

As a result, **the entire supply of 6 billion DOM tokens is minted once and transferred to the specified recipient address**.

---

# Can More Tokens Be Minted?

**No.**

The contract does **not** expose any public or owner-accessible `mint()` function.

The internal `_mint()` function is called **only once** during deployment inside the constructor.

Therefore, **no additional tokens can ever be minted after the contract is deployed**.

---

# Security Review

No obvious malicious functionality was identified during the review.

The contract does **not** include:

* ❌ hidden token minting after deployment;
* ❌ arbitrary balance modification;
* ❌ hidden confiscation of user funds;
* ❌ global transfer freezing;
* ❌ owner-controlled inflation.

Administrative capabilities are limited to:

* ✅ creating a one-time token vesting (locking) schedule;
* ✅ burning the owner's own tokens;
* ✅ recovering ERC-20 tokens accidentally sent to the contract.

---

# Summary

This is a fairly typical ERC-20 token contract developed in **2019** for the **Diamond Open Market (DOM)** project.

Its architecture includes:

* Standard ERC-20 implementation
* Fixed supply of **6,000,000,000 DOM**
* No possibility of additional minting after deployment
* Built-in vesting (token locking) mechanism
* Owner-controlled token burning
* Smart contract interoperability through `approveAndCall()`

Overall, the contract appears to be a conventional fixed-supply ERC-20 implementation with a vesting mechanism intended for distributing tokens to the team, investors, or partners. No obvious backdoors or hidden malicious functionality are present in the source code.
