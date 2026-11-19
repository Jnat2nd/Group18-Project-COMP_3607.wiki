Welcome to the Group18-Project-COMP_3607 wiki!

Team Members:  Student ID  Role
David La Borde- 816040965- Code Development, Documentation
Kristan Martinez: 816042720- Code Development, Test
Jonathan Jeremiah: 816045960- Refactoring, Documentation, Code Development

Scope/Purpose:

Telemetry Data Collection Boundaries
Our plugin captures four kinds of activity in BlueJ. Lifecycle events cover opening and closing projects and the creation, modification and deletion of classes, detected by comparing the class list between snapshots. Editor interactions (edit frequency, typing cadence and idle intervals) are inferred by sampling the source text every 5 seconds, and a student is idle after 60 seconds without edits. Compilation events record success or failure with the error message, line number and file, and we keep raw error counts alongside these details. Execution events record method and constructor runs with their exit status. Time between compiles is calculated from event timestamps. Console output is out of scope.
Deliverables and Report Specifications

The JSON file contains session metadata (student ID placeholder, start and end time, total session duration, total compilation attempts, compile success rate) and an ordered, time-stamped list of events. The PDF report is limited to one page. It has a summary table (compile success rate, compile-to-run ratio, active versus idle time) and one bar chart showing error frequency, grouped by error message type. Reports are generated automatically when the session ends and can also be exported manually from the Tools menu.
Technical Integration and Performance

BlueJ listeners only place events on a thread-safe queue and return immediately. A single background worker thread processes the queue, so the interface never waits on the plugin. While the student works, data is held in memory and each event is also appended to a temporary backup file, so a BlueJ crash does not lose the session. When BlueJ closes, the worker flushes the queue, writes the JSON and PDF, and removes the backup. All outputs are written strictly to the local file system; remote transmission, cloud hosting and external database storage are out of scope.

Purpose: 
The purpose is that the plugin should work seamlessly with BlueJ to collect telemetry data as a user creates a Java project, interacts with the GUI, types, compiles and runs their program. The plugin should produce a PDF report and JSON file with the telemetry data collected.

Comprehensive Scope:

What the plugin does

Project and class lifecycle (creation, modification, deletion) - Logs projects being created, opened, closed or deleted, and classes being created, modified or deleted. To catch methods and constructors being added or removed, it compares source snapshots every 10 seconds.

Editor interactions (typing cadence, idle time, edit frequency) - Picks up each edit in BlueJ's editor, whether it's a keystroke, a deletion or a paste. 

From those it works out typing cadence (characters per active minute), edit frequency (edits per active minute), active time, idle time and idle periods.
Compilation events with error codes, messages and line numbers - Counts only compiles the student asked for, so BlueJ's background checks don't show up. Each error carries its javac diagnostic code, message, file and line.

Execution events (runs, runtime exceptions, console output summaries) - Records each method or constructor run from BlueJ: the outcome, and for exceptions the type, message and where in the stack trace it happened. A short console output summary goes with it.

Time-stamped JSON with session metadata - Events carry ISO-8601 time stamps. The metadata has a student ID placeholder, the session duration and the total number of compile attempts.

PDF report at session end or on manual export - Generated when the project closes and when BlueJ exits. Students can also trigger it from Tools > Export Telemetry Report (JSON + PDF).

Active versus idle time, error frequency, class and method progression - The report includes overview tiles, an active/idle bar with an activity strip, an error frequency table with share bars, a progression chart and a timeline table.
JUnit 5 tests that run without the BlueJ GUI, 75%+ coverage - 241 tests cover the BlueJ-independent telemetry-core module, at about 98% line coverage. The build (mvn verify) fails below 75%.

What the plugin does not do
- Stride edits aren't captured keystroke by keystroke, though Stride classes are still covered by the source snapshots.
- BlueJ's automatic background compilations are ignored. Only compiles the student requests are recorded.
- Nothing is sent anywhere. Files stay in the project folder, and the student decides what to submit.
- Run duration isn't measured, because BlueJ reports when a call finishes but not when it started.
- Console output comes from BlueJ's terminal window. If the student never opened it, runs are still recorded but without an output summary.
How it works
1.  Collect. BlueJ notifies the plugin when packages open and close, when compilations happen and when method calls finish. Every 10 seconds the plugin also reads each class's source, and each open editor reports its edits as they happen.
2.  Record. Each notification becomes a command on a queue. One background thread turns those commands into time-stamped events and stores them in the session for the right project.
3.  Report. When a session ends or the student asks for an export, the events are aggregated into a report and written as JSON and PDF to <project folder>/telemetry/.

So Essentially:
The plugin runs inside BlueJ and records what a student does while they build a Java project: opening and closing it, creating, changing and deleting classes, editing code, compiling and running. It spots class changes by comparing the class list between snapshots, and it tracks typing by sampling the source text every 5 seconds. If 60 seconds pass with no edits, the student counts as idle. Every compile is logged with its result, plus the error message, line number and file when it fails, and the plugin keeps raw error counts and the time between compiles. Every method or constructor run is logged with its exit status. Console output isn’t recorded. When a session ends, or when the student exports from the Tools menu, the plugin writes two local files. The JSON has the session metadata (student ID placeholder, start and end times, total duration, compile attempts, compile success rate) and a time-ordered list of events. The PDF fits on one page: a summary table with compile success rate, compile-to-run ratio and active versus idle time, and one bar chart of errors by message type. To keep BlueJ responsive, its listeners only put events on a thread-safe queue and return, and a single background thread handles the rest. Events stay in memory and are also appended to a temporary backup file, so a crash doesn’t lose the session. On close, the worker flushes the queue, writes the JSON and PDF, and deletes the backup. All output stays on the local file system; remote transmission, cloud hosting and external databases are out of scope.




