# Random

### Constructors:

```
rnd = Random.new$()
rnd = Random.new$(seed)
```  

If `seed` is not specified, a random one will be used (provided by `std::random_device`).

### Methods:

#### RNG Seeding

* `rnd.get_seed$()` -- returns **Integer Value** of seed used by this rng.

* `rnd.reseed$(new_seed)` -- re-seeds the rng with specified seed,

#### Random Integer

* `rnd.next_int$()` -- returns next pseudo-random **Integer Value** in 64-bit range.

* `rnd.next_int$(n)` -- returns next pseudo-random **Integer Value** in range **[0; n - 1]**.

* `rnd.next_int$(a, b)` -- returns next pseudo-random **Integer Value** in range **[a; b]**.

#### Random Double

* `rnd.next_double$()` -- returns next pseudo-random **Double Value** in range **[0; 1]**.

* `rnd.next_double$(n)` -- returns next pseudo-random **Double Value** in range **[0; n - 1]**.

* `rnd.next_double$(a, b)` -- returns next pseudo-random **Double Value** in range **[a; b - 1]**.

### Random Boolean

* `rnd.next_boolean$()`	-- returns `true` with  **~50%** probability.

* `rnd.next_boolean$(probability)`	-- returns `true` with  probability `probability` in range **[0; 1]**.