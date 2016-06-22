
# Introduction #

The Google Toolbox for Mac Session Fetcher is a set of classes to simplify http
operations in iOS and macOS applications.  It is a wrapper around NSURLSession
to simplify common things.

## When would you use the fetcher? ##

- When you just want a result from one or more requests without writing much networking code
- When you want the "standard" behavior for connections, such as redirection handling
- When you want automatic retry on failures
- When you may be requesting the same resource repeatedly, and want to minimize network traffic
- When you want to make many requests of a host, but avoid overwhelming the host with simultaneous requests
- When you want a convenient log of http requests and responses
- When you need to set a credential for the http operation

# Using the Fetcher #

## Adding the Fetcher to Your Project ##

Only the `GTMSessionFetcher.h/m` source files are required. The Logging class file
is optional but useful for all applications. If your application will make a
series of related fetches, the Service class will likely be useful.

| **Source files** | **Purpose** |
| ---------------- | ----------- |
| GTMSessionFetcher.h/m | required |
| GTMSessionFetcherLogging.h/m | http logging (often helpful) |
| GTMSessionFetcherService.h/m, GTMSessionFetchHistory.h/m | history across fetches |
| GTMMIMEDocument.h/m, GTMGatherInputStream.h/m | multipart MIME uploads |
| GTMSessionUploadFetcher.h/m | [resumable-uploads](https://developers.google.com/gdata/docs/resumable_upload) |

### ARC Compatibility ###

When the fetcher source files are compiled directly into a project that has ARC
enabled.  If the project doesn't have ARC enabled, it will need to be enabled
for these files.

## Usage ##

### Fetching a Request ###

Because the fetcher is implemented as a wrapper on NSURLSession, it is
asynchronous.

The fetcher can be used most simply by adding `GTMSessionFetcher.h/m` to your
project, and fetching a URL like this:

```Objective-C
#import "GTMSessionFetcher.h"

NSURL *url = [NSURL URLWithString:@"http://www.example.com/"];
NSURLRequest *request = [NSURLRequest requestWithURL:url];
GTMHTTPFetcher* myFetcher = [GTMHTTPFetcher fetcherWithRequest:request];
[myFetcher beginFetchWithDelegate:self
                didFinishSelector:@selector(myFetcher:finishedWithData:error:)];
```

Each fetcher object is good for "one shot"; do not reuse an instance for a
second fetch.

The fetcher may be created auto-released (as shown above with
`+fetcherWithRequest:`) so it will release itself after the fetch completion
callback has been invoked.  The fetcher retains itself implicitly as long as a
connection is pending.

But if you may need to cancel the fetcher prior to completion, allocate the
fetcher with `initWithRequest:` and have the delegate release the fetcher in
the callback.

Upload data may be optionally specified with the fetcher's `postData` and
`postStream` properties.

The callback looks like

```Objective-C
- (void)myFetcher:(GTMHTTPFetcher *)fetcher finishedWithData:(NSData *)retrievedData error:(NSError *)error {
  if (error != nil) {
    // failed; either an NSURLConnection error occurred, or the server returned
    // a status value of at least 300
    //
    // the NSError domain string for server status errors is kGTMSessionFetcherStatusDomain
    int status = [error code];
  } else {
    // fetch succeeded
  }
}
```

Typically, your callbacks will have a selector named to indicate what was
fetched, like

```Objective-C
imageFetcher:finishedWithData:error:

settingsFetcher:finishedWithData:error:
```

The delegate is retained by the fetcher until the fetch has completed or has
been canceled.

**Note:** Because the fetcher retains the delegate until the fetch has
completed or has been cancelled, if a selector callback is used, the delegate
will not be deallocated while the fetch is in progress. Invoking the fetcher's
`stopFetching` method in the delegate's `dealloc` is therefore not useful.

### Blocks-style Callback ###

The callback may also be supplied as an Objective-C block:

```Objective-C
  [myFetcher beginFetchWithCompletionHandler:^(NSData *retrievedData, NSError *error) {
    if (error != nil) {
      // status code or network error
    } else {
      // succeeded
    }
  }];
```

Other fetcher delegate methods also have block versions.

### Fetching from Secondary Threads ###

The fetcher, like NSURLSession upon which it is built and like other Cocoa
classes with callbacks, executes its callbacks when the thread's run loop is
running. A fetch typically should be started on a thread with a run loop, which
most often is the main thread.

As an alternative, starting with iOS 6 and Mac OS X 10.7, applications may use
an operation queue for callbacks, avoiding the requirement for a run loop. For
example, the callback may be run on a background queue's thread:

```Objective-C
fetcher.delegateQueue = [[[NSOperationQueue alloc] init] autorelease];
```

The main thread can also be used to run the callback:

```Objective-C
fetcher.delegateQueue = [NSOperationQueue mainQueue];
```

The application may re-dispatch from the callbacks and notifications to the
application's preferred dispatch queue:

```Objective-C
[myFetcher beginFetchWithCompletionHandler:^(NSData *retrievedData, NSError *error) {
  if (error == nil) {
    dispatch_async(myDispatchQueue, ^{
      ...
   });
  }
}];
```

As the fetcher is inherently asynchronous, applications using the fetcher
should not create additional threads in order to get asynchronous http
networking behavior.

### Background Fetches in iOS Applications ###

On iOS 4 and later, the fetch may optionally continue while the app is sent to
the background by the user. The fetch continues until it finishes, or until it
is stopped by OS expiration of background execution.

To enable background fetches, set the `shouldFetchInBackground` property of the
fetcher to `YES`.

Background fetches are always enabled in Mac OS X; the property is ignored.

### Passing Values to Callbacks ###

The fetcher provides the method `setProperty:forKey:` and the property
`userData` for passing values to the callbacks.

The fetch request is available in the `mutableRequest` property.

### Cookies ###

There are three supported mechanisms for remembering cookies between fetches.

By default, GTMSessionFetcher uses a mutable array held statically to track
cookies for all instantiated fetchers. This keeps cookies set by the server
during the fetch from interfering with Safari cookie settings, and vice versa.
The fetcher cookies are forgotten when the application quits.

To rely instead on WebKit's global `NSHTTPCookieStorage`, call
`setCookieStorageMethod:` with `kGTMSessionFetcherCookieStorageMethodSystemDefault`.

If the fetcher is created from a `GTMSessionFetcherService` object then the fetcher
is set to use the cookie storage in the service object rather than the
application static storage. Each fetcher service object instance has its own
"cookie jar".

### Monitoring Received Data ###

An optional received data selector can be set as the `receivedDataSelector`
property. The selector should have the signature

```Objective-C
- (void)myFetcher:(GTMSessionFetcher *)fetcher receivedData:(NSData *)dataReceivedSoFar;
```

The number of bytes received so far during the fetch is available as
`[dataReceivedSoFar length]`. This number may go down if a redirect causes the
download to begin again from a new server.

If supplied by the server, the anticipated total download size is available as
`[[myFetcher response] expectedContentLength]` (though it may be -1 for unknown
download sizes.)

### Notifications for the Network Activity Indicator ###

The fetcher posts notifications `kGTMSessionFetcherStartedNotification` and
`kGTMSessionFetcherStoppedNotification` to indicate when its network activity has
started and stopped. A started notification is always balanced by a single
stopped notification from the same fetcher instance. Your application can
observe those notifications in its code to start and stop the network activity
indicator.

When the fetcher is paused between retry attempts, it posts
`kGTMSessionFetcherRetryDelayStartedNotification` and
`kGTMSessionFetcherRetryDelayStoppedNotification` notifications. The retry delay
periods are between network activity, not during it.

### Proxies ###

Proxy handling is invisible so long as the system has a valid credential in the
keychain, which is normally true (else most NSURL-based apps would encounter
proxy errors.)

But when there is a proxy authetication error, the the fetcher
will invoke the callback method with the NSURLChallenge in the error's
userInfo. The error method can get the challenge info like this:

```Objective-C
NSURLAuthenticationChallenge *challenge = [[error userInfo] objectForKey:kGTMSessionFetcherErrorChallengeKey];
BOOL isProxyChallenge = [[challenge protectionSpace] isProxy];
```

If a proxy error occurs, you can ask the user for the proxy username/password
and call the next fetcher's setProxyCredential: to provide the credentials for
the next attempt to fetch.

### Automatic Retry ###

The fetcher can optionally create a timer and reattempt certain kinds of
fetch failures (status codes 408, request timeout; 503, service unavailable;
504, gateway timeout; networking error NSURLErrorTimedOut.)  The user may set a
retry selector to customize the errors which will be retried.

Retries are done in an exponential-backoff fashion (that is, after 1 second,
2, 4, 8, and so on, with a bit of randomness added to the initial interval.)

Enabling automatic retries looks like this:

```Objective-C
myFetcher.retryEnabled = YES;
```

With retries enabled, the success or failure callbacks are called only
when no more retries will be attempted. Calling the fetcher's stopFetching
method will terminate the retry timer, without the finished or failure
selectors being invoked.

Optionally, the client may set the maximum retry interval:

```Objective-C
myFetcher.maxRetryInterval = 60.0; // in seconds; default is 60 seconds
                                   // for downloads, 600 for uploads
```

Also optionally, the client may provide a callback selector to determine
if a status code or other error should be retried.

```Objective-C
myFetcher.retrySelector = @selector(myFetcher:willRetry:forError:);
```

If set, the retry selector should have the signature:

```Objective-C
  -(BOOL)fetcher:(GTMSessionFetcher *)fetcher willRetry:(BOOL)suggestedWillRetry forError:(NSError *)error
```

and return YES to set the retry timer or NO to fail without additional
fetch attempts.

The retry method may return the `suggestedWillRetry` argument to get the
default retry behavior.  Server status codes are present in the
error argument, and have the domain kGTMSessionFetcherStatusDomain. The
user's method may look something like this:

```Objective-C
-(BOOL)myFetcher:(GTMSessionFetcher *)fetcher willRetry:(BOOL)suggestedWillRetry forError:(NSError *)error {

    // perhaps examine [error domain] and [error code], or [fetcher retryCount]
    //
    // return YES to start the retry timer, NO to proceed to the failure
    // callback, or suggestedWillRetry to get default behavior for the
    // current error domain and code values.
    return suggestedWillRetry;
}
```

### Uploading Multipart MIME Documents ###

The library includes a class for generating multipart MIME documents. The
fetcher's `postStream` property may be used to specify the generated input
stream to upload.

See the header `GTMMIMEDocument.h` for instructions on generating an
`NSInputStream` with the MIME data. There is [an example page](MultipartPostExample)
with code showing how to use the fetcher to post a multipart MIME form document.

## Fetcher Service Objects ##

Applications issuing a series of fetchers will typically want the fetchers to
share a history, for limiting server load, managing cookies set by the server
and avoiding fetching duplicate data.

Fetchers that do not need shared history may be generated independently, as
shown above in "Fetching a Request".

Alternatively, fetchers created by a service class instance share a "memory"
across a sequence of fetcher objects generated by the service.

A sequence of fetchers can be generated by a common instance of
`GTMSessionFetcherService`, like

```Objective-C
GTMSessionFetcherService *myService = [[GTMSessionFetcherService alloc] init];
GTMSessionFetcher* myFirstFetcher = [myService fetcherWithRequest:request1];
GTMSessionFetcher* mySecondFetcher = [myService fetcherWithRequest:request2];
```

### Per-Host Throttling ###

The fetcher service limits the number of running fetchers making requests from
the same host. If more than the limit is reached, additional requests to that
host are deferred until existing fetches complete. By default, the number of
running fetchers is 10, but it may be adjusted by setting the fetcher service's
`maxRunningFetchersPerHost` property. Setting the property to zero allows an
unlimited number of running fetchers per host.

### Shared Cookies ###

The fetcher service tracks cookies, allowing a sequence of fetchers to share a
cookie jar, separate from the WebKit cookie storage.

### Stopping Fetchers ###

All fetchers issues by a fetcher service instance may be stopped immediately
with the service object's `-stopAllFetchers` method.

## HTTP Logging ##

All traffic using GTMSessionFetcher can be easily logged.  Call

```Objective-C
[GTMSessionFetcher setLoggingEnabled:YES];
```

to begin generating log files. The project building the fetcher class must also
include `GTMSessionFetcherLogging.h` and `.m`.

### Finding the Log Files ###

For Mac OS X applications, log files are put into a folder on the desktop
called `GTMHTTPDebugLogs`.

In the iOS simulator, the default logs location is the project derived data
directory in ~/Library/Application Support.  On the device, the
default logs location is the application's documents directory on the device.

**Tip**: Search the Xcode console for the message **GTMSessionFetcher logging to**
followed by the path of the logs folder. Copy the path, including the quote
marks, and open it from the Mac’s terminal window, like

```
open "/Users/username/Library/Application Support/iPhone Simulator/6.1/Applications/C2D1B09D-2BF7-4FC9-B4F6-BDB617DE76D5/GTMSessionDebugLogs"
```

**Tip**: Use the Finder's "Sort By Date" to find the most recent logs.

Each run of an application generates a separate log.  For each run, an html
file is created to simplify browsing the run's http requests and responses.

To view the most recently saved logs, use a web browser to open the symlink
named MyAppName\_log\_newest.html (for whatever your application's name is) in
the logging directory.

**Tip**: Set the fetcher's `comment` property or call `setCommentWithFormat:`
before beginning a fetch to assign a short description for the request's log
entry.

Each request's log is also available via the fetcher `log` property when the
fetcher completes; this makes viewing a fetcher's log convenient during
debugging.

**iOS Tip**: The library includes an iOS view controller,
`GTMSessionFetcherLogViewController`, for browsing the http logs on the device.

**iOS Note**: Logging support is stripped out in non-DEBUG builds by default.
This can be overridden by defining DEBUG=1 for the project, or by explicitly
defining `STRIP_GTM_FETCH_LOGGING=0` for the project.

# Questions and Comments #

Additional documentation is available in the header files.

If you have any questions or comments about the library or this documentation,
please join the [discussion group](http://groups.google.com/group/google-toolbox-for-mac).
