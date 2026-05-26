22 Actor Model
Who interacts

|_ Who interacts with the system?
        - actors are: entities that initiate or receieve behavior.

         |_ Example:
            - Users
            - Contracts
            - Governance
            - Bridges 
            - Oracles
            - Bots
            - Muiltisigs 

    What to extract:
        |_ Ask
            - Who calls functions?
            - Who receives outputs?
            - Who depends on whom?

        Example: -- AMM
            - User
            - Router
            - Pool
            - Lp
            - Oracle

        Interaction:
            - User
                  -> Router
                          -> Pool        