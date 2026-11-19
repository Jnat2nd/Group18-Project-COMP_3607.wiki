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

The plugin runs inside BlueJ and records what a student does while they build a Java project: opening and closing it, creating, changing and deleting classes, editing code, compiling and running. It spots class changes by comparing the class list between snapshots, and it tracks typing by sampling the source text every 5 seconds. If 60 seconds pass with no edits, the student counts as idle. Every compile is logged with its result, plus the error message, line number and file when it fails, and the plugin keeps raw error counts and the time between compiles. Every method or constructor run is logged with its exit status. Console output isn’t recorded. When a session ends, or when the student exports from the Tools menu, the plugin writes two local files. The JSON has the session metadata (student ID placeholder, start and end times, total duration, compile attempts, compile success rate) and a time-ordered list of events. The PDF fits on one page: a summary table with compile success rate, compile-to-run ratio and active versus idle time, and one bar chart of errors by message type. To keep BlueJ responsive, its listeners only put events on a thread-safe queue and return, and a single background thread handles the rest. Events stay in memory and are also appended to a temporary backup file, so a crash doesn’t lose the session. On close, the worker flushes the queue, writes the JSON and PDF, and deletes the backup. All output stays on the local file system; remote transmission, cloud hosting and external databases are out of scope.




