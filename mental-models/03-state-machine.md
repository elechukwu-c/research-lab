3 State Machine
How system changes
|_ What state exist and how can the system transition?

        Examples:
            - paused
            - active
            - expired
            - cooldown
            - locked
            - settled

        What to Extract:
           |_ Ask:
                - What states exist?
                - How do we enter them?  
                - How do we leave them?
                - Who can trigger transition?

        Example: -- Staking
        |_ User
                unstaked
                    | stake
                staked
                    | initiate_unstake / cooldowm
                cooldown
                    | cooldown_complete
                redeemable
                    | redeem
                unstaked  
                 