# DevOps Practical - Set P (Q1)

## Aim
Install Maven and run the Maven build lifecycle from clean to package.

## Software required
JDK (Java 17 or newer), Apache Maven, PowerShell or Command Prompt, internet (Maven downloads plugins the first time).

## Download links
- JDK: **https://adoptium.net/**
- Maven: **https://maven.apache.org/download.cgi** (download the **Binary zip archive**)
- Install guide: **https://maven.apache.org/install.html**

## Practical information
- **Maven** is a build tool for Java projects. It uses a file called `pom.xml` to know the project details and dependencies.
- The main lifecycle phases run in this order: `validate -> compile -> test -> package -> verify -> install -> deploy`. When you run one phase, all earlier phases run first.
- `clean` is a separate lifecycle that deletes the `target` folder.
- **Archetype** = a project template. `maven-archetype-quickstart` creates a simple Java project with a "Hello World" program and a test.

## Step by step

### Step 1: Install JDK and Maven
1. Install the JDK (next, next, finish).
2. Unzip Maven to `C:\apache-maven`.
3. Set environment variables: **Start -> "Edit the system environment variables" -> Environment Variables**
   - New `JAVA_HOME` = your JDK folder (e.g. `C:\Program Files\Eclipse Adoptium\jdk-17...`)
   - Edit `Path` -> add `C:\apache-maven\bin`
4. Close and reopen PowerShell.

### Step 2: Verify installation
```powershell
java -version
mvn -version
```
Expected: `Apache Maven 3.9.x` and the Java version.

### Step 3: Create a Maven project
Run it as one line. The quotes around `-D...` are needed in PowerShell:
```powershell
mvn archetype:generate "-DgroupId=com.example" "-DartifactId=demo" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DinteractiveMode=false"
cd demo
dir
```
Expected: `BUILD SUCCESS`. You will see `pom.xml` and a `src` folder.

### Step 4: Run the lifecycle one by one
```powershell
mvn clean
mvn compile
mvn test
mvn package
```
- `clean`: deletes `target/`
- `compile`: compiles code into `target/classes`
- `test`: runs unit tests, expected `Tests run: 1, Failures: 0`
- `package`: creates `target/demo-1.0-SNAPSHOT.jar`

Each ends with `BUILD SUCCESS`.

### Step 5: Run the jar
```powershell
java -cp target/demo-1.0-SNAPSHOT.jar com.example.App
```
Expected output: `Hello World!`

## All commands in sequence
```powershell
java -version
mvn -version
mvn archetype:generate "-DgroupId=com.example" "-DartifactId=demo" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DinteractiveMode=false"
cd demo
mvn clean
mvn compile
mvn test
mvn package
java -cp target/demo-1.0-SNAPSHOT.jar com.example.App
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `mvn -version` | Check Maven and Java |
| `mvn archetype:generate` | Create a project from a template |
| `mvn clean` | Delete the `target` folder |
| `mvn compile` | Compile the source code |
| `mvn test` | Run unit tests |
| `mvn package` | Build the jar file |
| `java -cp` | Run a class from the jar |

## Important viva questions
**Q1. What is Maven?**
A build and dependency management tool for Java projects.

**Q2. What is `pom.xml`?**
Project Object Model file. It holds project details, dependencies and plugins.

**Q3. Name the Maven lifecycle phases.**
validate, compile, test, package, verify, install, deploy.

**Q4. Phase vs goal?**
A phase is a step of the lifecycle. A goal is a specific task of a plugin (e.g. `compiler:compile`).

**Q5. What is a SNAPSHOT version?**
A version that is still in development.

**Q6. Where does Maven store downloaded dependencies?**
In the local repository: `C:\Users\<name>\.m2\repository`.

**Q7. What does `mvn clean` do?**
Deletes the `target` directory.

**Q8. `mvn install` vs `mvn package`?**
`package` makes the jar in `target`. `install` also copies it to the local repository.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `'mvn' is not recognized` | Path not set. Add Maven `bin` to Path and reopen PowerShell |
| `JAVA_HOME is not defined correctly` | Set `JAVA_HOME` to the JDK folder (not the `bin` folder) |
| `Unknown lifecycle phase ".example"` | You forgot the quotes around `-D...` in PowerShell |
| Download errors / `NoPluginFoundForPrefix` | No internet. Connect and run again |

## Conclusion
Thus, Maven was installed and the build lifecycle from clean to package was executed successfully.

## Practical difficulty / time / requirement
- **Difficulty:** Easy to medium
- **Execution time:** About 10 minutes (the first run downloads plugins)
- **Requirement:** JDK, Maven, internet

## Output
(paste your screenshot here)
