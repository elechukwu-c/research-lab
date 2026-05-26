7 Invariants
What defines correctness
What must remian true for the protocol to be correct?

      ASK:
        - What must always hold?
        - What must never happen?
        - What condition defines correctness?

     Example: -- Lending
        Invariant
                |_ collateral >= debt requirement
          if false:
                    protocol broken.