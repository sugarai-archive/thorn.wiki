TODO:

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

* Investigate the following:

 1) Dashboards Accessing one's own dashboard should allow user to manage his own dashboard:
     TypeError: Cannot read property 'access_token' of undefined
      at UserAgent._updateAuthState (node_modules/@sugarcrm/thorn/dist/index.js:609:51)
      at _fulfilled (node_modules/q/q.js:834:54)
      at self.promiseDispatch.done (node_modules/q/q.js:863:30)
      at Promise.promise.promiseDispatch (node_modules/q/q.js:796:13)
      at node_modules/q/q.js:604:44
      at runSingle (node_modules/q/q.js:137:13)
      at flush (node_modules/q/q.js:125:13)
      at _combinedTickCallback (internal/process/next_tick.js:67:7)
      at process._tickCallback (internal/process/next_tick.js:98:9)

This is related:

response blew up. response: {"error":{"code":"ECONNRESET"},"jar":{"_jar":{"version":"tough-cookie@2.2.2","storeType":"MemoryCookieStore","rejectPublicSuffixes":true,"cookies":[]}},"url":"http://localhost/ent/sugarcrm/rest/v10/oauth2/token","responseTime":1188.219061}

May be related:

[Wed Feb 01 11:45:45.062920 2017] [core:notice] [pid 85] AH00052: child pid 305 exit signal Bus error (10)

* Review all unit tests and check if it makes sense to convert them to yield style.
* Review all unit tests and clean environment related variables in order to start setting them inside the before statement and cleaning them out inside the after statement.


