### Building and testing (step by step)

Requirements: JDK 8 or newer (see `maven.compiler.source` in `pom.xml`; tested with JDK 17) and Apache Maven 3.9+.

1. Clone the repository and switch to the refactoring branch:

       git clone https://github.com/<your-username>/commons-text.git
       cd commons-text
       git checkout a2-refactoring

2. Compile and run all unit tests:

       mvn clean test

   The build should finish with `BUILD SUCCESS` and `Failures: 0, Errors: 0`.

3. (Optional) Run the full build with all quality checks:

       mvn