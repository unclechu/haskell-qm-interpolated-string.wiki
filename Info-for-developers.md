## How to upload new version to the Hackage

We're going to use Cabal for this and do everything inside cabal-sandbox.

1. Make sure you have successful build of your branch on
   [Travis CI](https://travis-ci.org/unclechu/haskell-qm-interpolated-string);

2. It's better to start with clean state to make sure everything goes right, so, remove old cabal-sandbox first:

   ```bash
   cabal sandbox delete
   ```

3. Create new sandbox and install dependencies (for tests too):

   ```bash
   cabal sandbox init
   cabal install --enable-tests
   ```

4. Build the library:

   ```bash
   cabal build
   ```

5. Run tests:

   ```bash
   cabal test
   ```

6. Build documentation using [Haddock](http://hackage.haskell.org/package/haddock):

   ```bash
   cabal haddock --builddir=docs --for-hackage
   ```