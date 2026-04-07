# Yield-Optimizer-Vault
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/token/ERC20/IERC20.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract YieldOptimizerVault is Ownable {
    IERC20 public underlyingToken;
    uint256 public totalAssets;

    mapping(address => uint256) public shares;

    event Deposit(address user, uint256 amount, uint256 sharesMinted);
    event Withdraw(address user, uint256 shares, uint256 amount);

    constructor(address _token) Ownable(msg.sender) {
        underlyingToken = IERC20(_token);
    }

    function deposit(uint256 amount) external {
        uint256 sharesToMint = totalAssets == 0 ? amount : (amount * totalSupply()) / totalAssets;
        underlyingToken.transferFrom(msg.sender, address(this), amount);
        shares[msg.sender] += sharesToMint;
        totalAssets += amount;
        emit Deposit(msg.sender, amount, sharesToMint);
    }

    function withdraw(uint256 shareAmount) external {
        uint256 amountOut = (shareAmount * totalAssets) / totalSupply();
        require(shares[msg.sender] >= shareAmount, "Insufficient shares");
        shares[msg.sender] -= shareAmount;
        totalAssets -= amountOut;
        underlyingToken.transfer(msg.sender, amountOut);
        emit Withdraw(msg.sender, shareAmount, amountOut);
    }

    function totalSupply() public view returns (uint256) {
        uint256 sum = 0;
        // In production, use a better way to track total shares
        return totalAssets; // Simplified
    }

    // Strategy harvest - owner calls to compound rewards (implement real strategy here)
    function harvest() external onlyOwner {
        // Simulate yield increase
        totalAssets = totalAssets * 101 / 100; // +1% example
    }
}
