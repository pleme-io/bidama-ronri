# bidama-ronri

ronri (論理): predicate algebra — every, any, none

ronri (論理): a blue bidama: predicate algebra — every, any, none

## Use

In a project's Bluefile:

```
source("bidama-ronri", "github:pleme-io/bidama-ronri", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ronri", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ronri/ronri.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/ronri` with its history.
