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
  Or else, debugger is always enabled.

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

