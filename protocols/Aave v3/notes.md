Rough drafting, first time trying to apply my protocol mental model extraction.

i purposely did not refine this after full first draft, for i want to reflect on them, when i get back.

Aave Recon Notes - Pass 1

Protocol category
  - Lending / Borrowing 

Core users
  - Suppliers 
  - Borrowers

Early mechanism 
  - Liquidity supply
  - Overcollateralized or Undercollateralized 

Important repo regions
  - Techpaper
  - Contracts
  - Test
  - Audits
  

Unknowns
  - how liquidity pooled
  - how debt represented
  - liquidation flow
  - oracle role
      



1 Capital Model
Where value moves
|_ Where is value and how does value move
- Where money enters, sits, transforms and exits.

        |_ ASK:
            - What is the valuable asset?
            - What represents ownership or claim to value?
            - Where does value enter?
            - Where is value stored or accounted for?
            - How does value move or transform?
            - How does value leave?

                        |_ Value movement:

                            Valuable Asset
                            (deposited asset / liquidity assets)
                                |
                            Value Entry
                            (Liquidity supply) 
                                |
                            Storage / Custody / Accounting
                            (pool)
                                |
                            Ownership / Claim Representation
                            (shares / position) though a statement to earn passive income is infered from readme, i translate it to (shares) %60 sure, 
                                |
                            Value Movement / Transformation
                            (borrow / collateral)
                                |
                            Exit / Settlement
                            (repay / liquidate, withdraw) 



 Contract folder scan and architectural classification

 scanned Contracts folder, -> identified Protocol folder, -> narrowed down to Pool folder. here i discovered `pool.sol contract` which i currently believe is the core contract for user interactions and more, and my reason is because of the developer notes and natspec on the contract.

 now Capital Model from Pool.sol

 ASK: where does value enter, sit, transform and exit?

 enter: found 2 functions where i suspect value enters from, first function 
 1: `function mintUnbacked` deals with `onlybridge` 
 2: `function supply`       deals with `executeSupply`
 3: also found a `deposit function` but was depreciated.

 sit: found a function called `mintToTreasure` which i believe it's where assets sit, `treasury`

 transform: inside `liquidation function` i saw `collateral asset and debt asset`, so i infer the assets transform into this 2.

 exit: through `withdraw function`                       



Actor Model
Who interacts

|_ Who interacts with the system?
        - actors are: entities that initiate or receieve behavior.

         |_ Actors:
            - Users ( suppliers, borrowers )
            - Contracts (pool.sol)
            - Governance (unknwon)
            - Bridges  (_onlyBridge())
            - Oracles (getOraclePrice())
            - Bots (unknown)
            - Muiltisigs (unknown)

    What to extract:
        |_ Ask
            - Who calls functions? (unknown)
            - Who receives outputs? (unknown) 
            - Who depends on whom? (unknwon)

        : -- Lending and Borrowing
            - User
            - Pool
            - supplier(possible LP role)

        Interaction: unknown
           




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

        : -- liquidity provision
        |_ User
                idile
                    | 
                supplied
                    | 
                collateralized
                    | 
                 Borrowed   
                    |
                liquidatble
                    | 
                repaid / withdrawn         





 4 Authority Graph
Who controls change
Who can mutate critical state?

    |_ASK:
        - Who has privilage? 
        - What can they change?
        - Who can appoint them?
        - Can privilage cascade?

        Example:
            - Governance 
                    |
            - Timelock
                    |
            - Owner
                    |
            - Pause
                    
            - Mint
                    
            - Upgrade 



There are some functions i came across that i suspect are Authority functions inside `pool.sol`

due to lack of documentation, i can't infer much from all this functions, however like their naes, they have the privilage of making changes to what they are responsible for.

1: `function onlyBridge` privilage, what it can change, as function responsible for bridge approvals, 
2: `function getRivision`
3: `function _onlyPoolAdmin`
4: `function _onlyPoolConfiguration`
               