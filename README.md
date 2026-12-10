### Fixed Code (Checks-Effects-Interactions Pattern)

```solidity
// SECURE: State is updated BEFORE the external call
function withdraw() external {
    uint256 balance = balances[msg.sender];
    require(balance > 0, "Insufficient balance");

    // 1. Effects: Update state first
    balances[msg.sender] = 0;

    // 2. Interactions: Send funds after updating state
    (bool success, ) = msg.sender.call{value: balance}("");
    require(success, "Transfer failed");
}
```

## 2. Smart Contract Audit Checklist

- [ ] Follow Checks-Effects-Interactions (CEI) pattern before external calls
- [ ] ### Vulnerable Code (Reentrancy)

```solidity
// VULNERABLE: External call happens BEFORE updating state
function withdraw() external {
    uint256 balance = balances[msg.sender];
    require(balance > 0, "Insufficient balance");

    (bool success, ) = msg.sender.call{value: balance}("");
    require(success, "Transfer failed");

    balances[msg.sender] = 0;
}
```

### Fixed Code (Checks-Effects-Interactions Pattern)

```solidity
// SECURE: State is updated BEFORE the external call
function withdraw() external {
    uint256 balance = balances[msg.sender];
    require(balance > 0, "Insufficient balance");

    // 1. Effects: Update state first
    balances[msg.sender] = 0;

    // 2. Interactions: Send funds after updating state
    (bool success, ) = msg.sender.call{value: balance}("");
    require(success, "Transfer failed");
}
```

## 2. Smart Contract Audit Checklist

- [ ] Follow Checks-Effects-Interactions (CEI) pattern before external calls
