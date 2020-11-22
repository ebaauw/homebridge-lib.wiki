# Log Messages
This page describes how Homebridge Lib deals with log messages.

## Severity
Homebridge Lib supports log messages of several severities:

Severity        | Description
--------------- | -----------
_fatal_         | Indicates an unrecoverable problem, causing the programme to exit.
_error_         | Indicates a problem that needs to be resolved.  The programme can still continue, but with limited functionality.
_warning_       | Indicates a problem that might be ignored.  The programme continues normally.
_information_   | Provides information, used for understanding what the programme is doing.
_debug_         | Provides technical information, used for analysing issues.
_verbose debug_ | Provides very detailed technical information, used for analysing issues.

End users need to see _fatal_, _error_, and _warning_ messages.
Novice end users might want to monitor _information_ messages, to learn how the plugin works,
but experienced end users tend to get annoyed by these.
_Debug_ and _verbose debug_ messages are vital for analysing issues, but tend to fill up log files rather quickly.
Basically these should be issued only when experiencing issues.

## Log Level
To address the different needs for log messages, Homebridge Lib supports the notion of a log level, which indicates whether to issue or to suppress log messages of a certain severity:

Level | Description
----- | -----------
0 | Issue fatal, error, and warning messages.<br>Suppress information, debug, and verbose debug message.
1 | Issue fatal, error, warning, and information messages.<br>Suppress debug and verbose debug messages.
2 | Issue fatal, error, warning, information, and debug messages.<br>Suppress verbose debug messages.
3 | Issue messages for all severities.

## Dynamic Log Level
When running Homebridge with multiple plugins, or when exposing multiple devices from a single plugin,
you might want to see _debug_ log messages for one troublesome plugin or device,
while not filling the log with _debug_ message from other devices or plugins.
Also, you want to be able to change the log level dynamically, without having to restart Homebridge.

To address this, Homebridge Hue supports a log level per plugin, or even per accessory.
The default log level is 2, but once change, the new value is persisted across Homebridge restarts.
The log level can be maintained through the `logLevel` property of `AccessoryDelegate` and `Platform`.
The accessory can also be setup to inherit the log level from the associated plugin.
`MyHomeKitTypes` defines a `LogLevel` characteristic, which can be used to change the log level from within HomeKit.

## `Delegate` and Subclasses
`Platform`, `AccessoryDelegate`, `ServiceDelegate`, and `CharacteristicDelegate` provide the following methods for log messages:

Method | Level | Output   | Colour | Description
------ | ----- | -------- | ------ | -----------
`fatal()`  | 0 | `stderr` | red    | Writes an error message (in red) to the standard error output, and exits the programme.
`error()`  | 0 | `stderr` | red    | Writes an error message (in red) to the standard error output.
`warn()`   | 0 | `stderr` | yellow | Writes a warning message (in red) to the standard error output.
`info()`   | 1 | `stdout` | _none_ | Writes an information message to the standard output, when `logLevel` is at least 1.
`debug()`  | 2 | `stdout` | grey   | Writes a debug message (in grey) to the standard output, when `logLevel` is at least 2, and Homebridge debug mode has been enabled.
`vdebug()` | 3 | `stdout` | grey   | Writes a verbose debug message (in grey) to the standard output. when `logLevel` is at least 3, and Homebridge debug mode has been enabled.

For `ServiceDelegate` and `CharacteristicDelegate`, the log level of the associated `AccessoryDelegate` is used.
For `AccessoryDelegate`, the log level of the associated `Platform` is used, when it inherits the log level from the plugin.

For `ServiceDelegate` and `CharacteristicDelegate`, Homebridge Lib prepends the message with the service name.
For `AccessoryDelegate`, Homebridge Lib prepends the message with the accessory name.
Homebridge Lib uses Homebridge's standard `log()` function to issue the messages.
Homebridge prepends the message with a timestamp, and the plugin name.

## `CommandLineTool`

An instance of `CommandLineTool` is regular programme, that might be invoked from the command line, or run in the background as a service.
 
By default, a `CommandLineTool` instance runs at log level 0.
This might be changed on startup, typically by passing a command-line parameter `-v` or `--verbose` for log level 1,
`-D` or `--debug` for log level 2, or
`-DD` or `--debug --debug` for log level 3.

`CommandLineTool` provides the following methods for log messages:

Method | Level | Output   | Colour | Description
------ | ----- | -------- | ------ | -----------
`print()`  | 0 | `stdout` | _none_ | Writes an output message to the standard output.
`fatal()`  | 0 | `stderr` | red    | Writes an error message (in red) to the standard error output, and exits the programme.
`error()`  | 0 | `stderr` | red    | Writes an error message (in red) to the standard error output.
`warn()`   | 0 | `stderr` | yellow | Writes a warning message (in red) to the standard error output.
`info()`   | 1 | `stderr` | _none_ | Writes an information message to the standard error output, when `logLevel` is at least 1.
`debug()`  | 2 | `stderr` | grey   | Writes a debug message (in grey) to the standard error output, when `logLevel` is at least 2.
`vdebug()` | 3 | `stderr` | grey   | Writes a verbose debug message (in grey) to the standard error output. when `logLevel` is at least 3.

For regular output of the programme, use `print()`.
This method writes the message to the standard output, which might be piped to another programme.
All other methods write to the standard error output, so their messages might be separated from the standard output.

Note that the colours are used only when `mode` is `daemon` or `service`.
Depending on the `mode`, messages to the standard error output might be preceded by a timestamp and by the programme name.

Mode      | Colours | Programme | Timestamp | Intended Usage
--------- | ------- | --------- | --------- | --------------
`command` | No      | Yes       | No        | When run from the command line.
`daemon`  | Yes     | No        | Yes       | When run in the background, with output re-directed to a dedicated log file.
`service` | Yes     | No        | No        | When run as a service, with output re-directed to `syslog`.


