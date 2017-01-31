TODO:

* Investigate the following:

  1) Metadata Handler generateFieldValue decimals should return a number with the proper number of digits:
     AssertionError: expected 4 to be at most 3
      at Context.it (tests/metadata-handler.js:120:49)
      at Test.Runnable.run (node_modules/co-mocha/lib/co-mocha.js:43:16)

* Review all unit tests and check if it makes sense to convert them to yield style.
* Review all unit tests and clean environment related variables in order to start setting them inside the before statement and cleaning them out inside the after statement.


