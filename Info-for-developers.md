## How to upload new version to the Hackage

We're going to use Cabal for this and do everything inside cabal-sandbox.

1. It's better to start with clean state to make sure everything goes right, so, remove old cabal-sandbox first:

   ```bash
   cabal sandbox delete
   ```

2. Create new sandbox and install dependencies (for tests too):

   ```bash
   cabal sandbox init
   cabal install --enable-tests
   ```

3. Build the library:

   ```bash
   cabal build
   ```

4. Run tests:

   ```bash
   cabal test
   ```

5. **TODO**