Coordinate configuration changes across minions.
For example getting minions on-boarded quicker


salt-run state.orch orchestration.new-server pillar='{"target-minion":"new-minion-id"}'
