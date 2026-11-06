(handson-loganalyzer)=
# Log analyzer

Modern systems continuously generate logs. Different components
(monitoring tools, security modules, dashboards) react to specific
log events.

The object of this hands-on is to design and implement a real-time
log monitoring system where multiple observers react to log entries
based on regex-defined patterns.

## Objective

- Correctly implement the
  [Observer](https://en.wikipedia.org/wiki/Observer_pattern) design
  pattern.
- Use [Regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
  to detect patterns in text streams.
- Decouple event producers from event consumers.
- Design extensible and testable software components.

## Input

Here is an excerpt of the system log file
[2026-01-10-messages.log](media/2026-01-10-messages.log) that we will
use for this exercise:

```text
2026-01-10 09:00:01 INFO System startup complete
2026-01-10 09:00:05 INFO User login: alice
2026-01-10 09:01:12 INFO Scheduled backup started
2026-01-10 09:01:45 WARN Disk space low on /dev/sda1
2026-01-10 09:02:03 INFO User login: bob
2026-01-10 09:02:47 ERROR Database connection failed
```

## Simulating the log messages

In order to simulate a real logging system, the messages will be
passed to the `LogAnalyzer` component by the main function at real
time intervals.

For this we need to parse the timestamp of the log line: `2026-01-10
09:00:01`.
Using a regular expression we parse the date and time and store it.
The first log line is passed immediately to the `LogAnalyzer`
component, but for subsequent log lines we wait the real time
interval between two log lines, computed from the parsed timestamps.

In order to speed up the processing and display, we will use an
accelerating factor passed on command line, and divide the time
interval to wait by this factor.

## Observer pattern

Following the [Observer](https://en.wikipedia.org/wiki/Observer_pattern)
design pattern, we create a `LogAnalyzer` component that takes the
role of the subject, which is observed by observers interested in
different messages:

- `ErrorObserver`: catch the `ERROR` messages.
- `WarningObserver`: catch the `WARN` messages.
- `UserActivityObserver`: catch the messages involving a user (i.e.:
  word `user` or `User`).

Each observer:

- Uses *runtime*
  [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
  to be seen as a `LogObserver` component.
- Implements the `update()` method of the `LogObserver` component.
- Uses [regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
  to recognize the messages in which it is interested
- Uses [regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
  to extract information: timestamp, message level (`INFO`, `WARN`,
  `ERROR`), the text, the user name if available.
- Prints the information on standard output.

The `LogAnalyzer` subject:

- Implements `attach()` and `detach()` methods to register and
  unregister observers.
- Implements a `notify()` method that calls the `update()` method of
  all observers.
- Implements a `analyze_line()` method called by the `main()`
  function each time a log line has arrived.

## Command line arguments

The program must accept the following command line arguments:

- `-i/--input <PATH>`: the input file containing log messages.
- `-n <INTEGER>`: the number of line to process in the file. Default
  is `0`, meaning all lines are processed.
- `--acc <FLOAT>`: The time acceleration factor to apply on the
  simulation. Default is `1.0`.
