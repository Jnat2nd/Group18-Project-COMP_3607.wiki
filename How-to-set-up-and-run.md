HOW TO SET UP AND RUN 
Sources: https://bluej.org/extensions/extensions2.html   https://bluej.org/doc/extensionsAPI2/bluej/extensions2/Extension.html  https://www.baeldung.com/maven-junit-fail-build-coverage-threshold  https://bluej.org/extensions/writingextensions2.html


1. Prerequisites

JDK - 17 or newer - check with java -version

Apache Maven - 3.6.3 or newer - check with mvn -version

BlueJ - 5.0.3 or newer (5.4+ recommended) - check with Help > About BlueJ

You would need an internet connection the first time Maven runs, to download the libraries (Jackson, OpenPDF, JUnit 5) and plugins from Maven Central.

2. Get the code

git clone  https://github.com/Jnat2nd/Group18-Project-COMP_3607 

3. Build and test
mvn clean verify

This compiles the code, runs the JUnit 5 test suites and checks that at least 75% of lines are covered. The output ends with BUILD SUCCESS.

• Test results: telemetry-core/target/surefire-reports/
• Coverage report: open telemetry-core/target/site/jacoco/index.html in a browser

To run one test class:

mvn -pl telemetry-core test -Dtest=TelemetryAggregatorTest

4. Build the BlueJ plugin

The plugin module compiles against BlueJ's own bluej.jar.


1.  Copy bluej.jar from your BlueJ installation into group18-project-comp_3607/lib/:
    ◦ Windows: C:\Program Files\BlueJ\lib\bluej.jar
    ◦ macOS: right-click BlueJ.app, choose Show Package Contents, then Contents/Resources/Java/bluej.jar
    ◦ Linux: the lib folder of the BlueJ installation

2.  Run mvn clean verify again. Maven now also builds the plugin module.

3.  The plugin is bluej-extension/target/group18-bluej-telemetry-1.0.0.jar.

Alternatively, without copying:

mvn clean verify -Pbluej -Dbluej.jar="<path to bluej.jar>"


5. Install the plugin in BlueJ

Copy group18-bluej-telemetry-1.0.0.jar into one of these folders (create extensions2 if it does not exist), then restart BlueJ.

Just you - Windows: %USERPROFILE%\bluej\extensions2 - macOS: ~/Library/Preferences/org.bluej/extensions2 - Linux: ~/.bluej/extensions2

Everyone on the computer - Windows: <BlueJ>\lib\extensions2 - macOS: BlueJ.app/Contents/Resources/Java/extensions2 - Linux: <BlueJ>/lib/extensions2
One project only - Windows: <project>\extensions2 - macOS: <project>/extensions2 - Linux: <project>/extensions2

Check that it loaded: Help > Installed Extensions lists "COMP3607 Group 18 Telemetry" version 1.0.0.


6. Set the student ID

Tools > Preferences > Extensions shows a Student ID field. The ID is written into the reports of sessions started after it is saved. Until then, reports contain STUDENT_ID_PLACEHOLDER and the PDF shows a reminder.

7. Use it

Work in BlueJ as usual. The plugin starts a session when a project is opened and records:
• classes created, edited and removed, and methods added and removed;
• typing, deleting and pasting in the editor;
• every compilation you start with the Compile button;
• every method or constructor you run, with its terminal output.

Reports are written:

• when you close the project (or BlueJ);
• when you choose Tools > Export Telemetry Report (JSON + PDF). A dialog lists the files. The session continues, and a later export of the same session replaces its files with up-to-date ones.

Files are saved in a telemetry folder inside the project folder, named after the project and the time the session started:

MyProject/
├── Calculator.java
├── package.bluej
└── telemetry/
    ├── MyProject_2026-11-09_14-00-00.json
    ├── MyProject_2026-11-09_14-00-00.pdf
    ├── MyProject_2026-11-10_09-30-12.json      <- next session, separate files
    └── MyProject_2026-11-10_09-30-12.pdf


8. Sample reports without BlueJ


The demo package replays three scripted sessions through the real pipeline:
mvn -pl telemetry-core compile exec: java

The reports are written to telemetry-demo/ (Calculator: fully correct, BankAccount: partially correct, StudentGrades: completely incorrect). The same runs from the plugin jar:

java -cp bluej-extension/target/group18-bluej-telemetry-1.0.0.jar group18.Main <output folder>

Troubleshooting

Maven builds only telemetry-core - lib/bluej.jar is missing; see step 4

"Installed Extensions" does not list the plugin - The jar must be in an extensions2 folder (not extensions), and BlueJ must be restarted

Reports contain STUDENT_ID_PLACEHOLDER - Set the ID in Tools > Preferences > Extensions; it applies to new sessions

No console output summary for runs - Open BlueJ's terminal window (View > Show Terminal) at least once mvn verify fails on coverage - A change lowered line coverage below 75%; add tests (see telemetry-core/target/site/jacoco/index.html)

Export dialog says there is no open project - Open a project first; exports cover the current project