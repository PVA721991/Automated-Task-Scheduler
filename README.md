# Automated-Task-Scheduler
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract TaskScheduler {
    struct Task {
        address executor;
        uint256 executeTime;
        bool executed;
    }

    mapping(uint256 => Task) public tasks;
    uint256 public taskCount;

    event TaskScheduled(uint256 taskId, uint256 executeTime);
    event TaskExecuted(uint256 taskId);

    function scheduleTask(uint256 delaySeconds) public returns (uint256) {
        uint256 taskId = taskCount++;
        tasks[taskId] = Task(msg.sender, block.timestamp + delaySeconds, false);
        emit TaskScheduled(taskId, tasks[taskId].executeTime);
        return taskId;
    }

    function executeTask(uint256 taskId) public {
        Task storage t = tasks[taskId];
        require(!t.executed, "Already executed");
        require(block.timestamp >= t.executeTime, "Too early");

        t.executed = true;
        // Perform task logic here
        emit TaskExecuted(taskId);
    }
}
