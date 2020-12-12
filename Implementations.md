# Basic must have
- [x] spatial pooler [1](https://numenta.com/resources/biological-and-machine-intelligence/spatial-pooling-algorithm/), [2](https://numenta.com/assets/pdf/spatial-pooling-algorithm/Spatial-Pooling-Algorithm-Details.pdf) and also for the [boosting](https://arxiv.org/pdf/1601.06116.pdf)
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

# Future extensions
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
- [ ] perhaps use a rotational representation of the encoder instead of clipping? When getting neighbours.
## REPL
- [ ] Allow saving and loading the model.
- [ ] read data from file
- [ ] save region to file
## Model
- Correctness
     - [ ] change initConnectionStrength to be defined by a distribution function with a center.
     - [ ] break ties randomly when choosing the least used cell or best matching.
- Semantic
     - [ ] Convert FeedForwardSynapse to ProximalSynapse and Synapses to DistalSynapse
     - [ ] Change _connectionStrength and _conStr to PermenanceValue. Maybe not.
- Performance
     - [ ] Improve performance of getting random cell in HTM.Region.Utils
- Implementation choices
     - [ ] The columns depend on the moving average when being initialised. This should something the HTM algorithm should deside.
     - [ ] Convert explicit numbers in module to constant values
     - [ ] Combine newSynapse in HTM.hs with initSynapse in Region.hs
     - [ ] Convert MovingAverage to a bit, use Data.Bits
     - [ ] Make the temporal pooler pure. Find a way to use random generators without using IO monad.
     - [ ] Create a lighter Region. We dont want to pass large data around. Also, I want to parallelise the algorithm.
          - [ ] add a step value in cell ID (Why?)
          - [ ] See if there is an abstraction that does not need a duplication of the a whole region for each step
               - [ ] The dendrites are the same for currentStep and previous step.