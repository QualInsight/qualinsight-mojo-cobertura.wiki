The following two instrumentation goals are available.

| Goal          | Default Phase        | Description                                                                                             |
|---------------|----------------------|---------------------------------------------------------------------------------------------------------|
| instrument-ut | PROCESS_TEST_CLASSES | Instruments project classes in order to enable coverage calculation during unit tests execution.        |
| instrument-it | PRE_INTEGRATION_TEST | Instruments project classes in order to enable coverage calculation during integration tests execution. |

These two instrumentation goals have the following configuration options.

|Option                      | Default value                                   | required ? | Description                                                  |
|----------------------------|-------------------------------------------------|------------|--------------------------------------------------------------|
|classesPath                 |``${project.build.directory}/classes/``          | false      | Path where compiled classes are located.                     |
|backupPath                  |``${project.build.directory}/cobertura/backup/`` | false      | Path where compiled classes will be backuped.                |
|instrumentationPath         |``${project.build.directory}/classes/``          | false      | Path where instrumented classes will be generated.           |
|ignoreTrivial               |``true``                                         | false      | Excludes constructors/methods that contain one line of code. |
|failOnError                 |``false``                                        | false      | Should the build fail on error ?                             |
|threadsafeRigorous          |``false``                                        | false      | Make Cobertura use a threadsafe code instrumentation ?       |
|encoding                    |``UTF-8``                                        | false      | File encoding used for classes compilation.                  |
|ignoreMethodAnnotation      |                                                 | false      | Excludes [annotated methods from instrumentation] (https://github.com/cobertura/cobertura/wiki/Coverage-Annotations). |
|ignoreClassAnnotation       |                                                 | false      | Excludes [annotated classes from instrumentation] (https://github.com/cobertura/cobertura/wiki/Coverage-Annotations). |
