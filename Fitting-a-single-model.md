## Prerequisites
This guide assumes that you already have obtained counts of segregating sites

## DivergenceModel (from scratch)
The primary interface to fit a single model is the `DivergenceModel` class within the `divergencemodel` module. 

Instantiating a model is straightforward:
```python
from dismal.divergencemodel import DivergenceModel
mod = DivergenceModel(model_ref="test")
```

`model_ref` is an optional string identifier to allow users to distinguish between fitted models.

### Epochs
The model is made up of `Epoch`s, each corresponding to a time period. `DISMaL` currently only supports three-epoch models. Adding epochs is simple:
```python
mod.add_epoch(deme_ids=("pop1", "pop2"), 
              migration=True,
              asymmetric_migration=True,
              migration_direction=None)
```
`deme_ids` is a tuple of population identifiers; `migration` and `asymmetric_migration` are boolean arguments that allows the user to specify whether migration and asymmetric migration are allowed, respectively. If asymmetric migration is disallowed, the epoch has a single, symmetric migration rate.

`migration_direction` specifies the direction of migration **backwards in time** using the (source, target) notation. For instance, ("pop1", "pop2") means that **forwards-in-time**, lineages move from population 2 to population 1. 

Currently, three epochs need to be specified. Epochs are specified backwards in time, starting from time zero. The third and final epoch must contain a single deme:

```python
mod.add_epoch(deme_ids=("ancestral",),  # NOTE: this must be a tuple even if there is only one population
              migration=False)
```

### Fitting parameters
Once epochs have been added to the model, estimates are obtained using the `mod.fit()` method. `.fit()` takes the three arrays of segregating sites (one per sampling state) as the three first arguments. Either a block length or initial values need to be specified; if no initial values are given, initial values are estimated from the block length and the data.

```python
# with block length
mod.fit(s1, s2, s3,
        blocklen=500)

# alternative: using specified initial values instead
mod.fit(s1, s3, s3,
        initial_values = np.array([1,1,1,1,1,1,1,0,0,0,0]))
```

### Accessing model output

Model output is available both as attributes of the model object, and in a dictionary `mod.res`:
```python
mod.res = {"model_ref": self.model_ref, # user-defined model reference
           "n_epochs": len(self.epochs), # number of epochs in model
           "demes": [[i for i in epoch.deme_ids] for epoch in self.epochs], # deme IDs
           "thetas": self.inferred_thetas, # population sizes (theta = 4 * Ne * mutation rate)
           "ts": self.inferred_ts, # durations of epochs
           "mig_rates": self.inferred_ms, # migration rates
           "n_params": self.n_params, # number of parameters in model
           "neg_log_likelihood": self.negll} # negative log-likelihood of model
```

## DivergenceModel from dictionary
A more concise way of specifying a model, without the need to manually add epochs, is to specify the desired model in a dictionary format. 

```python
mod_spec = {"model_ref": "gim_asymmetric",
            "deme_ids": (("pop1", "pop2"), ("pop1", "pop2"), ("ancestral", )),
            "epochs": 3,
            "migration": (True, True, False),
            "asym_migration": (True, True, False)}

mod = DivergenceModel.from_dict_spec(mod_spec)
```

The following keys are allowed in dictionary specifications:
* `model_ref`: a string ID for the model to allow user to distinguish between fitted models
* `deme_ids`: tuple of tuples specifying deme IDs - if gene flow direction is specified (below), it is essential that the strings match
* `epochs`: number of epochs in model
* `migration`: tuple of booleans where each entry allows or disallows migration during that epoch (backwards in time)
* `asym_migration`: tuple of booleans where each entry determines whether migration should be asymmetric (True) or symmetric (False)
* `migration_direction`: tuple of tuples where each entry follows format (source, destination) (see above)


