# BooleanToggle.sol
BooleanToggle.sol
pragma solidity ^0.8.20;

contract BooleanToggle {
    bool public status;

    function toggle() public {
        status = !status;
    }
}
