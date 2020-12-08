# Basic must have
- [x] [spatial pooler](https://numenta.com/resources/biological-and-machine-intelligence/spatial-pooling-algorithm/), [and also for the boosting](https://arxiv.org/pdf/1601.06116.pdf)
    - [x] Compute overlap
    - [x] Inhibition
    - [x] Learning
- [x] [temporal pooler](https://numenta.com/assets/pdf/temporal-memory-algorithm/Temporal-Memory-Algorithm-Details.pdf)
    - [x] Add context
        - [x] activatePredictedColumn
            - [x] select winner cells
            - [x] learn
        - [x] burst Column
            - [x] select winner cell 
                - [x] best matching
                - [x] least used
            - [x] learn
        - [x] punishPredictedColumn
    - [x] maintain sparsity 
        - [x] grow new segments
        - [x] add new synapses
        - [x] remove dead synapses
        - [x] punishing synapses
    - [x] Predict
        - [x] activate predicted synapses

# Future extension
- [ ] Encoders
    - [ ] add other types of Encoders.
        {- Numeric Range
        | Numeric Log -- These are types of encodings.
        | Delta
        | Category Cyclic Order
        | Geospatial Range Speed
        | Text

        data Range = Bounded | UnBounded
        data InputValue = Number | Vector
        data Number = Continues Range | Discrete Range
        -}