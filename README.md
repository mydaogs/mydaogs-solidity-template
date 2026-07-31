# mydaogs-solidity-template

Foundry scaffold for a MyDAOgs-ecosystem onchain product. Wires up `forge-std`,
`openzeppelin-contracts-upgradeable`, `openzeppelin-foundry-upgrades`, and
`mydaogs-ecosystem-contracts` as submodules with the remappings each needs, so a
new product starts with project admin roles and the dividends interface
already available instead of re-deriving them.

## Use this template

```bash
forge init <product>-solidity --template https://github.com/mydaogs/mydaogs-solidity-template
```

`forge init --template` clones the template; it does not guarantee dropping
its git history. If a fresh history is wanted:

```bash
cd <product>-solidity
rm -rf .git && git init
```

Then re-add the submodules (a fresh `git init` has no submodule registrations
of its own):

```bash
git submodule add https://github.com/foundry-rs/forge-std lib/forge-std
git submodule add https://github.com/OpenZeppelin/openzeppelin-contracts-upgradeable lib/openzeppelin-contracts-upgradeable
git submodule add https://github.com/OpenZeppelin/openzeppelin-foundry-upgrades lib/openzeppelin-foundry-upgrades
git submodule add https://github.com/mydaogs/mydaogs-ecosystem-contracts lib/mydaogs-ecosystem-contracts
```

## Layout

```
src/contracts/       Your product's contracts
src/lib/args/        Arg-struct interfaces for initializers and deploy modules
script/modules/       Deployment building blocks, one per contract/initializer
script/deployments/   Standalone or composed deployment scripts that wire modules together
test/                Your product's tests
test/helpers/         Shared test fixtures (e.g. a DeployFixture-style proxy helper)
test/contracts/mocks/ Upgrade-target mocks (V2 contracts) for storage-layout tests
```

This mirrors `mydaogs-ecosystem-contracts` and `motherhunt-solidity`'s own
layout, so a deploy script built the same way there (see that repo's
`IsolatedDividendsDeployment.s.sol` for a standalone example, or
`motherhunt-solidity/script/deployments/FullDeployment.s.sol` for one that
composes several modules) ports over directly.

## Building on top of MyDaogsAbstractProject

```solidity
import "mydaogs-ecosystem-contracts/src/contracts/MyDaogsAbstractProject.sol";
import "mydaogs-ecosystem-contracts/src/lib/args/IAbstractProjectArgs.sol";

contract MyProduct is MyDaogsAbstractProject {
    function initialize(AbstractProjectArgs memory _args) external initializer {
        __MyDaogsAbstractProject_init(_args);
    }
}
```

Deploy `MyDaogsIsolatedDividends` (or point at an existing dividends contract)
before initializing a product built on `MyDaogsAbstractProject` — it needs a
dividends contract address up front. See `mydaogs-ecosystem-contracts`' own
README for the isolated dividends deployment script and for the CI/remapping
this template mirrors.

## Testing

```bash
forge fmt --check
forge build
```

This scaffold ships without tests — add your product's own under `test/` as
you build on top of it.
