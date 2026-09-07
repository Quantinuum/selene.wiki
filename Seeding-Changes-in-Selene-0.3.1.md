Before Selene 0.3.1, random seeds provided to `run_shots` by users were incremented on each successive shot.

The intent was to make it easy to isolate an interesting shot later on: if you run 100 shots with seed `N`, you could just run a single shot by invoking `run` with seed `100 + N`.

However, as Selene is increasing in usage, there have emerged examples which highlight a usability flaw in this approach: when comparing batches of shot results, one had to ensure that random seeds did not overlap.
- `run_shots(..., n_shots=N, random_seed=R)` to produce dataset A
- `run_shots(..., n_shots=N, random_seed=R+P)` to produce dataset B
- Perform some statistical analysis between the datasets

If `P < N`, this will result in an overlap of `N-P` elements in the datasets, which could lead to misleading outcomes.

We have decided that this problem is serious enough to change the seeding strategy. The new strategy is to provide the user-specified seeds as a seed for a Pcg64Mcg random number generator, and use this as a source of seeds for each shot. As such, the `random_seed` provided to `run_shots` only needs to be unique on a batch level, with negligible probability of any overlap in the resulting shots.

This does unfortunately mean that results from previous selene versions will not reproduce by default. As this may be a painpoint for those continuing existing experiments, or those using snapshot tests for repositories using selene, we have provided the ability to retain the legacy mode. To do this, pass `seed_mode="legacy"` to `run_shots` and `run` - but only use this if you have strong justification for doing so.