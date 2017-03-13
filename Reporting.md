The following three reporting goals are available.

| Goal                        | Default Phase         | Description                                                                                                                   |
|-----------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------|
| ``report-ut-coverage``      | PREPARE_PACKAGE       | Reports UT test coverage results, converts report to SonarQube generic coverage format and restores backuped classes. |
| ``report-it-coverage``      | POST_INTEGRATION_TEST | Reports IT coverage results, converts report to SonarQube generic coverage format and restores backuped classes.      |
| ``report-overall-coverage`` | VERIFY                | Merges unit and integration coverage results, then converts report to SonarQube generic coverage format.              |

All three goals share the following configuration options.

| Option                    | Default value                          | required ? | Description                                                |
|---------------------------|----------------------------------------|------------|------------------------------------------------------------|
| calculateMethodComplexity | ``false``                              | false      | Should reports include cyclomatic complexity calculation ? |
| convertToSonarQubeOutput  | ``true``                               | false      | Should the report be converted to SonarQube generic coverage format ? (requires 'xml' format) |
| encoding                  | ``UTF-8``                              | false      | File encoding used for classes compilation.                |
| formats                   | ``xml``                                | false      | Array of output formats (xml\|html).                       |
| sourcesPath               | ``${project.basedir}/src/main/java/``  | false      | Path where source code is located.                         |

The ``report-ut-coverage`` and ``report-it-coverage`` report goals have the following additional configuration option.

| Option                | Default value                                              | required ? | Description                                           |
|-----------------------|------------------------------------------------------------|------------|-------------------------------------------------------|
| dataFilePath          | ``${project.basedir}``                                     | false      | Path where ``cobertura.ser`` file is located          |
| classesPath           | ``${project.build.directory}/classes/``                    | false      | Path where instrumented classes are located.          |
| backupPath            | ``${project.build.directory}/cobertura/backup/``           | false      | Path where original classes will be backuped.         |
| coverageReportPath    | ``${project.build.directory}/cobertura/(ut|it)``           | false      | Path where generated UT/IT reports will be generated. |

The ``report-overall-coverage`` report goal has the following configuration additional options.

| Option                     | Default value                                              | required ? | Description                                           |
|----------------------------|------------------------------------------------------------|------------|-------------------------------------------------------|
| utCoverageDataFileLocation | ``${project.build.directory}/cobertura/ut/cobertura.ser``  | false      | Path where UT coverage data file is located.          |
| itCoverageDataFileLocation | ``${project.build.directory}/cobertura/it/cobertura.ser``  | false      | Path where IT coverage data file is located.          |
| overallCoverageReportPath  | ``${project.build.directory}/cobertura/overall/``          | false      | Path where generated overall report will be generated.|
