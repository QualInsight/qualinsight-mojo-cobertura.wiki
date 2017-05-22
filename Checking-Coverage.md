The following three check goals are available.

| Goal          | Default Phase        | Description                                                                                             |
|---------------|----------------------|---------------------------------------------------------------------------------------------------------|
| check-it-coverage | PROCESS_TEST_CLASSES | Checks that integration tests coverage is above a given threshold.        |
| check-ut-coverage | PRE_INTEGRATION_TEST | Checks that unit tests coverage is above a given threshold |
| check-overall-coverage | VERIFY | Checks that overall tests coverage is above a given threshold |

These three goals share following configuration options.

|Option                          | Default value                   | required ? | Description |
|--------------------------------|---------------------------------|------------|-------------|
|projectPath                     |``${project.build.directory}/``  | false      | Path where the project is located.|
|classBranchCoverageThreshold    |``0``                            | false      | Branch coverage threshold at class level|
|classLineCoverageThreshold      |``0``                            | false      | Line coverage threshold at class level|
|packageBranchCoverageThreshold  |``0``                            | false      | Branch coverage threshold at package level|
|packageLineCoverageThreshold    |``0``                            | false      | Line coverage threshold at package level|
|projectBranchCoverageThreshold  |``0``                            | false      | Branch coverage threshold at project level|
|projectLineCoverageThreshold    |``0``                            | false      | Line coverage threshold at project level|
|failOnError                     |``false``                        | false      | Should the build fail on error ?|

Further, you can specify a different cobertura coverage data file location (``*.ser`` file) using the following options.

For unit tests:

|Option                     | Default value                   | required ? | Description |
|---------------------------|---------------------------------|------------|-------------|
|utCoverageDataFileLocation |``${project.build.directory}/cobertura/ut/cobertura.ser``  | false      | Path where the unit tests coverage data file is located.|

For integration tests coverage:

|Option                     | Default value                   | required ? | Description |
|---------------------------|---------------------------------|------------|-------------|
|itCoverageDataFileLocation |``${project.build.directory}/cobertura/it/cobertura.ser``  | false      | Path where the integration tests coverage data file is located.|

For overall tests coverage:

|Option                     | Default value                   | required ? | Description |
|---------------------------|---------------------------------|------------|-------------|
|overallCoverageDataFileLocation |``${project.build.directory}/cobertura/overall/cobertura.ser``  | false      | Path where the overall tests coverage data file is located.|
