# Brief

The `log` service is used to record logs in the debug panel, system log or custom log file. It is very useful for developers to trace and debug codes. Its usage is:

    Pi::service('log')

# APIs

active
---------------------

    active($flag = null)

Enable or disable debugger.

**Parameters**

  * flag

  Value `true` to enable debugger, or else disabled debugger. If the value is given, it will also decide whether to register exception handler and error handler.

  default as null, you can set ip white list in configuration file to allow parts of user to view the debugger info. 
  Or else, debugger is always enabled. Please refer to [Log service config]()

**Examples**

    # Use config to enable/disable debugger
    Pi::service('log')->active();
    # Enable debugger
    Pi::service('log')->active(true);
    # Disable debugger
    Pi::service('log')->active(false);


mute
---------------------

    mute($flag = true)

Enable or disable debugger panel.

Debugger panel includes: log, debugger, profiler and dbprofiler.

* Log panel: output info, err, warning etc during script execution.
* Debugger panel: output variables by `d()` method.
* Profiler: output execution time of block, action.
* DBProfiler: output execution time of each sql query.

**Note**

    Both active() and mute() methods can make the debugger panel at bottom of page visible or invisible. The different is that, active() disabled all debug behavior, mute() just hides the debugger panel, and develop can still exports log to system log or file.

**Parameters**

  * flag

  Value `true` to disable debugger panel, or else enable debugger panel. Default as true.


**Examples**

    # Use in action
    public function demoAction()
    {
        Pi::service('log')->mute();
        ...
    }


debugger
---------------------

    debugger(Pi\Log\Writer\Debugger $debugger = null)

Set or get debugger instance. The debugger class is `Pi\Log\Writer\Debugger`.

**Parameters**

  * debugger

  Set the debugger handler if value is not null, or else load debugger handler.

**Returns**

  Return value is `Pi\Log\Writer\Debugger` instance.


**Examples**

    // It is as same as Pi::service('log')->mute()
    Pi::service('log')->debugger()->mute();



profiler
---------------------

    profiler(Pi\Log\Profiler $profiler = null)

Set or get profiler instance. The profiler class is `Pi\Log\Profiler`.

**Parameters**

  * profiler

  Set the profiler handler if value is not null, or else load profiler handler.

**Returns**

  Return value is `Pi\Log\Profiler` instance.



dbProfiler
---------------------

    dbProfiler(Pi\Log\DbProfiler $dbProfiler = null)

Set or get dbProfiler instance. The dbProfiler class is `Pi\Log\DbProfiler`.

**Parameters**

  * dbProfiler

  Set the dbProfiler handler if value is not null, or else load dbProfiler handler.

**Returns**

  Return value is `Pi\Log\DbProfiler` instance.



db
---------------------

    db($info)

Log DB query profiling info.

**Parameters**

  * info

  Array include query info to log.
  
    * message: log message
    * sql: mysql query
    * parameters: query parameters
    * start: query execution start, format is timestamp
    * elapse: execution duration
    * priorityName: priority name, such as ERR, INFO, ..., if it is empty and `status` is false, ERR will be used
    * status: sql execution result
  

**Examples**

    // Log will appear in db panel
    Pi::service('log')->db([
        'message' => '',
        'sql'     => 'select * from test',
        'start'   => time(),
        'elapse'  => 0.00123456,
        'status'  => true,
    ]);



start & end
---------------------

    start($name = 'Pi Engine')
    end($name = 'Pi Engine')

These two methods use together to review the performance of a piece of codes.

**Parameters**

  * name

  To specify which two log are a pair. And it will be posable to calculate execution duration and memory used.
  
**Examples**

    // Recode performance when start
    Pi::service('log')->start('test');
    $result = [];
    for ($i = 0; $i < 1000; $i++) {
        $result[] = $i;
    }
    Pi::service('log')->end('test');

In the db panel, it will export:

    19:55:20.0098
    test - time: 0.0002; realmem: 0; emalloc: 145024



