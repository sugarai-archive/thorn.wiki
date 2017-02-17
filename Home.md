# TODO

* Start using templates for variable usage within strings, see [here](https://github.com/sugarcrm/thorn/pull/113#discussion_r99701779).

* Review all unit tests and do memory related improvements like: stop using arrow functions and replace variable declaration by class properties where it makes sense / is possible, see [here](https://mochajs.org/#arrow-functions), [here](https://github.com/mochajs/mocha/issues/1991) and [here](https://github.com/mochajs/mocha/pull/2037/files#diff-4a656b66bad3c16dbd55461360e30356R22) for related documentation.

* Investigate the following:

  1) Metadata Handler generateFieldValue decimals should return a number with the proper number of digits:
     AssertionError: expected 4 to be at most 3
      at Context.it (tests/metadata-handler.js:120:49)
      at Test.Runnable.run (node_modules/co-mocha/lib/co-mocha.js:43:16)

* Investigate the following:

  1) Metadata Handler generateFieldValue decimals should only return a number with at most 3 digits before and 2 after the decimal:
     TypeError: Cannot read property 'length' of undefined
      at Context.it (tests/metadata-handler.js:129:35)
      at Test.Runnable.run (node_modules/co-mocha/lib/co-mocha.js:43:16)

* Investigate the following:

 3) Dashboards Accessing someone else's dashboard should not let a user delete another user's dashboard:
     ```
     TypeError: Cannot read property 'statusCode' of undefined
      at .<anonymous> (node_modules/chakram/lib/assertions/statuscode.js:15:44)
      at ctx.(anonymous function) (node_modules/chai/lib/chai/utils/addMethod.js:41:25)
      at doAsserterAsyncAndAddThen (node_modules/chai-as-promised/lib/chai-as-promised.js:296:33)
      at .<anonymous> (node_modules/chai-as-promised/lib/chai-as-promised.js:255:21)
      at ctx.(anonymous function) [as status] (node_modules/chai/lib/chai/utils/overwriteMethod.js:49:33)
      at Context.<anonymous> (modules/Dashboards/tests/rest/Dashboards.js:95:42)
      at throw (native)
      at onRejected (node_modules/co/index.js:81:24)
      at _rejected (node_modules/q/q.js:844:24)
      at node_modules/q/q.js:870:30
      at Promise.when (node_modules/q/q.js:1122:31)
      at Promise.promise.promiseDispatch (node_modules/q/q.js:788:41)
      at node_modules/q/q.js:604:44
      at runSingle (node_modules/q/q.js:137:13)
      at flush (node_modules/q/q.js:125:13)
      at _combinedTickCallback (internal/process/next_tick.js:67:7)
      at process._tickCallback (internal/process/next_tick.js:98:9)
      ```

* Investigate using `expect(new Promise).to.be.a('promise')` instead of `isPromise(new Promise)` in tests/index.js.

  1) The error that comes up when switching it out is: "Error: Some expectation promises were not fulfilled before the test finished. Ensure you are waiting for all the expectations to run"

* Develop safeguards against re-using usernames. For example, if a customer instance already has a user "Jane", we're in trouble. In some early versions of the notes, we used namespaces for our created records. So, the "Jane" for the Dashboards tests would have a username like "DashboardsJane".

  1) This might be solved through documentation and our recommendation that test writers properly namespace their usernames.

  2) See https://github.com/sugarcrm/Mango/pull/33422 for more information.

  3) Alternatively, see https://github.com/sugarcrm/thorn/pull/122
* Cache the metadata, especially for development. Maybe we should have a way to tell the metadata-fetcher to write the metadata out to a file, and another way to tell it to read from that file.

* Split the index.js tests, as that file is becoming very large.