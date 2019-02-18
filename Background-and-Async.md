# Live Data

`LiveData` from the Database does not contain a value when it is retrieved. It must be observed for changes.

Observing data for changes does not exclude making changes. Simultaneously observing and changing data should be avoided as it can cause a feedback loop (See #45).

It can be forced to execute on the main thread as we see in [3], [4], and [`edu.sc.dbkdrymatic.test.Utils.observe()`'s documentation](https://github.com/SCCapstone/DBK/blob/master/app/src/test/java/edu/sc/dbkdrymatic/test/Utils.java). This should only be done for unit testing, and must be used in conjunction with a `@Rule InstantTaskExecutorRule`.

# Background Tasks

It is not good practice to use a `java.lang.Thread` for background tasks. While it works, it is difficult to unit test. It does not get changed by the `InstantTaskExecutorRule` to run synchronously in a unit testing context. Prefer the following pattern:

```Java
AsyncTask.execute(() -> {
  foo();
});
```

Indeed, `AsyncTask`s can be constructed with a `Runnable` such as a `Thread`. `AsyncTask`s can also be constructed to communicate in real-time with the foreground thread, reporting progress of long-running events [5] [6].

[1]: https://www.reddit.com/r/androiddev/comments/9tux6h/how_to_unit_test_livedata_values_in_our_viewmodels/e8zfdsh/
[2]: https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/room/integration-tests/testapp/src/androidTest/java/androidx/room/integration/testapp/test
[3]: https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/room/integration-tests/testapp/src/androidTest/java/androidx/room/integration/testapp/test/TestUtil.java
[4]: https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/lifecycle/livedata-core/src/test/java/androidx/lifecycle/LiveDataTest.java
[5]: https://developer.android.com/reference/android/os/AsyncTask
[6]: https://androidresearch.wordpress.com/2012/03/17/understanding-asynctask-once-and-forever/