# Governor-Governance-Token
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/governance/Governor.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorVotingSimple.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorSettings.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Votes.sol";

contract BaseGovernanceToken is ERC20Votes {
    constructor() ERC20("BaseGov", "BGOV") {
        _mint(msg.sender, 1_000_000 * 10 ** decimals());
    }
}

contract BaseGovernor is Governor, GovernorVotingSimple, GovernorSettings {
    constructor(IVotes _token)
        Governor("BaseGovernor")
        GovernorSettings(1 days, 7 days, 0)
    {
        // Token is set in constructor of Governor
    }

    function votingDelay() public pure override returns (uint256) {
        return 1 days;
    }

    function votingPeriod() public pure override returns (uint256) {
        return 7 days;
    }

    function quorum(uint256) public pure override returns (uint256) {
        return 100_000 * 10 ** 18; // 100k tokens
    }
}

