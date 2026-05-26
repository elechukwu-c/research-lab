6 Trust Boundaries
What is externally trusted
Where does the protocol stop verifing and start trusting?

        ASK: 
            - Where external input exists?
            - Who is trusted?
            - What data is assumed valid?
            - What execusion is assumed honest?

        Example: -- Oracle
            |_ Protocol 
                        - price = oracle.getPrice()
            |_ Boundary:
                        - Oracle -> Protocol 
            |_ Protocol Trust:
                        - Price correctness 