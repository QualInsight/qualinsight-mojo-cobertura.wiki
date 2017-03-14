By default, the ``convertToSonarQubeOutput`` option of the ``report-ut-coverage``, ``report-it-coverage`` and ``report-overall-coverage`` goals is set to ``true``. This results in the conversion of regular Cobertura ``coverage.xml`` reports to a format SonarQube (version 6.2 and above) or the [SonarQube Generic Test Coverage](http://docs.sonarqube.org/display/PLUG/Generic+Test+Coverage) plugin for SonarQube (version <6.2) is able to read. This allows you then to directly use your Cobertura UT and IT coverage reports in SonarQube while keeping UT and IT coverage information separated.

The name of the converted coverage report file is ``converted-coverage.xml`` and is located in the directory specified by the ``destinationPath`` option of the reporting goals, i.e: 

* ``${project.build.directory}/cobertura/ut/converted-coverage.xml`` for UT coverage
* ``${project.build.directory}/cobertura/it/converted-coverage.xml`` for IT coverage 
* ``${project.build.directory}/cobertura/overall/converted-coverage.xml`` for Overall coverage 

These reports can then be imported directly to SonarQube using [SonarQube Generic Test Coverage](http://docs.sonarqube.org/display/PLUG/Generic+Test+Coverage) plugin (SonarQube version < 6.2) or with no additional plugin (with SonarQube version >= 6.2). Here is a screenshot of how SonarQube should be configured:

![SonarQube Generic Test Coverage plugin configuration](https://github.com/QualInsight/qualinsight-mojo-cobertura/blob/master/sonarqube_plugin_configuration.png)

**Important notes** :

* In order to be able to import UT, IT and overall coverage data into SonarQube, you need to use SonarQube Generic Test Coverage plugin version 1.2 or above or SonarQube > 6.2. With version 1.1 you'll only be able to import UT and IT coverage data, not overall.
* When using the SonarQube Generic Test Coverage plugin for SonarQube in order to import Cobertura coverage data, you need to uninstall the [Cobertura Plugin] (http://docs.sonarqube.org/display/PLUG/Cobertura+Plugin) prior to executing an analysis, otherwise you'll encounter collisions (and thus analysis failures) between metrics reported by the two plugins as the same metric cannot be reported twice.
* For the same reason, when using Cobertura in order to report Coverage metrics, you need to forbid the execution of Jacoco coverage reports or other coverage report tool.
