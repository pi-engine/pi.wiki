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

  Value `true` to enable debugger, or else disabled debugger.

  default as null, whether to use debugger will depend on configuration file.

**Examples**

    # Use config to enable/disable debugger
    Pi::service('log')->active();
    # Enable debugger
    Pi::service('log')->active(true);
    # Disable debugger
    Pi::service('log')->active(false);