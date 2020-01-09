as pre-integration-test do not work from command prompt, you must execute following commands to make it testable via Jacoco

mvn clean test

xcopy /S /I target\test-classes  target\classes

mvn jacoco:report
