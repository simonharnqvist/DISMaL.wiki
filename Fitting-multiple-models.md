`DISMaL` provides an interface to fit multiple models using the same data. 

## MultiModel with default models
Using the `MultiModel` class interface with the default model space is even simpler than fitting a single model:

```python
from dismal.multimodel import MultiModel
mod = MultiModel(deme1_id="pop1", deme2_id="pop2", allow_asymmetric_migration=True)
mod.fit_models() # returns list of DivergenceModel objects
```

Currently, `MultiModel` fits up to seven models by default:
1. "Isolation" - divergence without gene flow
2. "IIM_symmetric" - divergence with symmetric gene flow in the second epoch
3. "Secondary_contact_symmetric" - divergence with symmetric gene flow in the first (most recent) epoch
4. "GIM_symmetric" - divergence with symmetric gene flow in the two first (most recent) epochs
5. "IIM_asymmetric" - divergence with asymmetric gene flow in the second epoch
6. "Secondary_contact_asymmetric" - divergence with asymmetric gene flow in the first (most recent) epoch
7. "GIM_asymmetric" - divergence with asymmetric gene flow in the two first (most recent) epochs

Models 4-7 are only fit if `allow_asymmetric_migration` is `True`.

## Adding models
Users can add any valid `DivergenceModel` specification to a `MultiModel`. This is done by adding a dictionary specification (link here). For instance, to add a model with unidirectional gene flow (backwards in time) from population 1 to population 2 in the most recent epoch:

```python
mmod.add_model_spec({"model_ref": "unidir_secondary_contact",
                     "deme_ids": (("pop1", "pop2"), ("pop1", "pop2"), ("ancestral, )), 
                     "epochs": 3, 
                     "migration": (True, False, False),
                     "migration_direction": (("pop1", "pop2"), None, None)
```


