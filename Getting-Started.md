## System Requirements

- **Java Development Kit (JDK) 25** or newer
- **Gradle 9.2.1** (included in the repository via the Gradle Wrapper, no separate install needed)
- A modern web browser (Chrome, Firefox, Edge, or Safari) for the web interface
- Sufficient RAM and CPU for processing large submission sets (varies with dataset size and detector choice)

## Building from Source

1. Open a terminal in the root of the Sherlock project directory.
2. Run the build command:

   **Linux / macOS:**
   ```bash
   ./gradlew build
   ```

   **Windows:**
   ```cmd
   gradlew.bat build
   ```

3. When the build completes, three output files are produced in the `build/out/` directory:

   | File | Purpose |
   |------|---------|
   | `Sherlock-release.jar` | Standalone executable JAR for desktop use |
   | `Sherlock-release-dev.jar` | API library for external module development |
   | `Sherlock-release.war` | WAR file for deployment to a servlet container (e.g. Tomcat) |

## Running Sherlock

Desktop mode is the simplest way to use Sherlock. It runs a local web server and opens
a browser window automatically. 

**Option A — Double-click the JAR:**
Navigate to `build/out/` and double-click `Sherlock-release.jar`. A splash screen will appear, and your default browser will open to `http://localhost:2218`.

**Option B — Run from the command line:**
```bash
java -jar build/out/Sherlock-release.jar
```

**Option C — Run directly with Gradle (no build required):**
```bash
./gradlew bootRun
```
Ideal for development, enables live template reloading and detailed console logging.

In desktop mode:
- Sherlock runs on **port 2218** by default.
- A local H2 database is created automatically at `~/sherlock-web`.
- You are **logged in automatically** (no username or password is needed).
- All data is stored locally on your machine.

## Running Sherlock (CLI Mode)

To use Sherlock entirely from the command line (no browser), pass the `--cli` flag:

```bash
java -jar build/out/Sherlock-release.jar --cli
```

This starts an interactive command-line session.

## Running Sherlock (Server Mode)

Server mode allows multiple users to access a shared Sherlock instance over a network.

**Deploying the WAR file:**
Deploy `Sherlock-release.war` to a Java servlet container such as Apache Tomcat.

**First-time setup:**
When the server starts for the first time, a default administrator account is created:

| Property | Default Value |
|----------|---------------|
| Email | `admin@dcs-sherlock.github.io` |
| Password | `please_change` |

> **Important:** Change the default admin password immediately after your first login. Navigate to **Account Settings -> Password**.

**Server configuration** is controlled via `application-server.properties`. Key settings you should review:

| Setting | Description | Default |
|---------|-------------|---------|
| `server.port` | HTTP port | `2218` |
| `sherlock.security.key` | Session encryption secret - **must be changed** to a unique random string | `PleaseChangeThisToAUniqueAndSecretKey` |
| `sherlock.setup.email` | Default admin email | `admin@dcs-sherlock.github.io` |
| `sherlock.setup.password` | Default admin password | `please_change` |
| `sherlock.webmaster.institution` | Your institution name (shown on homepage) | `Warwick University` |
| `sherlock.webmaster.contact` | Contact label (shown on homepage) | `the webmaster` |
| `sherlock.webmaster.link` | Contact URL | `#` |
| `spring.datasource.url` | Database connection URL | `jdbc:h2:file:~/sherlock-web` |