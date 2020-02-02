The Base Framework (BASE) comes with its own simple profiler. The profiler outputs the Google Trace format as documented at https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview. This can be visualized easily in your browser.

The profiler supports key metrics like memory allocation/deallocated, IO, timing, and resource acquisition. BASE always uses the Profiler through out the implementation. However, if you use third-party code, you  will need to add the relevant Profiler info yourself.

You can use the provided tasks (automation objects) like Task, WaitTask, IOReadTask, and IOWriteTask to add common profiling info for your own code.

The Profiler records all events in memory, so you should not keep the profiler running for a long time or you could run out of memory. The events are allocated in reasonable sized chunks to keep performance ok and not cause significant timing spikes. You can use the Profiler to gather data for unexpected failures for CI which do not reproduce easily locally.

You can turn/off the Profiler globally as any time with ```Profiler::start()``` and ```Profiler::stop()```. You can also turn off profiling for specific threads at any time using the ```Profiler::SuspendProfiling``` automation object so you only get the relevant code profiled. Note that ```Profiler::SuspendProfiling``` supports nesting so you do not need to care about recursion issues. If you do not want any info for a thread you simple put ```Profiler::SuspendProfiling``` right at the threads entry function. The Profiler is available in both Debug and Release builds. The overhead is not significant in general but you should not be profiling inner loops anyway. The Profiler has support for storing the stack traces (disabled by default) but this can give some undesired overhead. You can enable stack traces with ```Profiler::setUseStackFrames()```.

You can reduce the number of events by setting limits on waiting and memory with ```Profiler::setMinimumWaitTime()``` and ```Profiler::setMinimumHeapSize()```. If you are only interested in stack frames from a specific module you can filter these modules using the pattern given by ```Profiler::setStackPattern()```.

The Profiler also gathers key performance information per thread which you can then extract for your own analysis (see ```Thread::getPerformanceCounters()```).

Using Profiler:
```cpp
Profiler::open("profiler.json");
Profiler::setUseStackFrames(true);
Profiler::start();
// do something
Profiler::close();
```

## Visualization

You can load the profiling result in Google Chrome. Simple open *More Tools* -> *Developer Tools*, activate the *Performance* tab, and pick *Load Profile* from the right-click menu.

![](https://user-images.githubusercontent.com/58829966/73363086-54087200-42a8-11ea-9583-2a0e6e9414a5.png)

Alternatively, you can open the URL "chrome://tracing/" in Google Chrome to get access to the legacy interface for *Chrome Tracing*.

You can also use the online viewer at https://chromedevtools.github.io/timeline-viewer/. Open with example trace: https://chromedevtools.github.io/timeline-viewer/?loadTimelineFromURL=https://gist.githubusercontent.com/rene-fonseca/b77e029b13d3be7f7eb59be97f8bbfa7/raw/86b29ec77153f9d0a99fb038ae48dfb43222af81/profiler.json

Another viewer is *Perfetto* available at https://ui.perfetto.dev/#!/viewer.

## Feature overview

Features        | Description
:---             | :---
Filter events    | You can reduce recording of many irrelevant events using ```Profiler::setMinimumWaitTime()``` and ```Profiler::setMinimumHeapSize()```.
Suppress scopes  | You can turn off profiling for any scope with ```Profiler::SuspendProfiling```.
Stack traces     | You can get the full stack trace for all. Stack traces does add some overhead why it is turned off by default. You can enable stack traces with ```Profiler::getUseStackFrames()```. You can filter the stack frames to modules using ```Profiler::setStackPattern()```.
Exceptions       | When an exception is thrown you will get the exception type tracked an the message associated with it if any.
Named resources  | You can give a resource a name which will be recorded upon creation. A resource is a class that derives from ```Resource```.
IO buffers       | You can enable tracking of IO buffers. You can control the global IO buffer tracking with Profiler::setCaptureIO(). And you can set the IO tracking for a scope with automation class ```Profiler::CaptureIO```. You specify the maximum size of the buffers to record.

## Tasks

The Profiler comes with several predefined tasks. A task is a common which takes time to complete. Hence it is implemented as an automation class which track an entire scope. If you need to record an event you can use either ```Profiler::
pushSignal()``` or ```Profiler::pushInstant()```. You can always add your own. A task has a name and a category so you can use either to filter to tasks of interest during review.

Task               | Description
:---               | :---
Task               | General task to track a scope.
WaitTask           | Task for tracking blocking scopes like waiting for a mutex.
IOTask             | General IO task.
IOReadTask         | Tracks reading of data. Meta info includes bytes read and partial buffer content.
IOWriteTask        | Tracks writing of data. Meta info includes bytes written and partial buffer content.
HTTPSTask          | HTTPS requests.
ResourceCreateTask | Task for tracking creation of resources.
ComputeTask        | Used for general tracking of potentially long computations. Note that you have ```base::ComputeTask``` available to avoid direct dependency on ```<base/Profiler.h>```.
SecurityTask       | Allows tracking of security related scopes. You can specify the security severity with the task.
UITask             | Tracking of user interface tasks.
RenderingTask      | Tracking of rendering tasks.     

## Other considerations

1. Should we allow individual tasks to be turned on/off globally or is it enough to be able to suppress profiling for a thread?
2. Add resource ID for IO events.

## Missing visualization features

1. Would be nice to be able to auto-highlight all events with the same resource/object.
2. Would be nice to see bandwidth without storing it in JSON.
