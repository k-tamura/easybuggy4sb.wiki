# EasyBuggy Boot — How to build and run

> ⚠️ **Security warning**
> EasyBuggy Boot intentionally contains vulnerabilities, including ones that allow
> arbitrary command execution. Only open its ports on a trusted network such as your
> home LAN. Never expose it on public Wi-Fi, a corporate LAN, or any network that
> third parties can reach. On a cloud host (e.g. AWS), restrict the source address to
> your own IP with a security group. When you are done, stop the containers with
> `docker compose down`.

## Requirements

Install one of the following, depending on how you start it. Running on **Docker Compose**
is recommended, because it is the only way to exercise **all** of the vulnerabilities.

| Method | Needs |
| :--- | :--- |
| `docker compose up` (recommended) | Docker Compose, Git |
| `java -jar ROOT.war` (standalone) | Java 8 |
| `mvn spring-boot:run` (development) | Java 8, Maven, Git |

Verified versions:

* OpenJDK 1.8.0_462 (Java 8 — i.e. Java 1.8)
* Maven 3.6.3
* Docker Compose 2.26.0

Other Java versions (7, 11, 21, …) are **not** recommended — some features will not work.

Open these host-firewall ports: `80`, `443`, `8443`, `9080`, `9443` (and `11434` as well
if you drive Ollama from ZAP).

## Start with Docker Compose (recommended — all vulnerabilities)

Starts EasyBuggy Boot together with Keycloak, MySQL, the attacker app, the mail server, etc.

```bash
git clone https://github.com/k-tamura/easybuggy4sb.git
cd easybuggy4sb
git checkout 2.0.0                 # or the latest 2.0.x patch
echo HOST=192.168.1.35 > .env      # <-- set this to the IP of the host running EasyBuggy Boot
echo TZ=America/New_York >> .env   # keeps container clocks in sync

docker compose up -d               # starts everything except the Ollama LLM
```

* Creating `.env` is only needed the first time. If `HOST` is not set, `docker compose up`
  fails with `required variable HOST is missing a value`.
* Then open `https://<HOST>` (e.g. `https://192.168.1.35`). A self-signed-certificate
  warning is expected — proceed past it to reach the top page.

Stop:

```bash
docker compose down
```

Rebuild and restart just the EasyBuggy Boot container after changing its code (e.g. while
working through the countermeasures):

```bash
docker compose up -d --build easybuggy   # rebuild + restart
docker compose restart easybuggy         # restart without rebuilding
```

## Start standalone with `java` (quickest, single process)

Only EasyBuggy Boot itself runs (no Keycloak/MySQL/etc.), so some vulnerabilities that need
those services are unavailable. Requires Java 8:

```bash
java -version    # expect: openjdk version "1.8.0_462"
```

Download the pre-built runnable WAR from the release and run it:

```bash
wget https://github.com/k-tamura/easybuggy4sb/releases/download/2.0.0/ROOT.war
java -jar ROOT.war
```

Startup is complete once you see `Started Easybuggy4sbApplication ...` on stdout. Open
`https://<HOST>`. Stop with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Start from source with Maven (development)

Make sure Maven uses Java 8:

```bash
mvn -version                                         # check the Java version Maven uses
export JAVA_HOME=/usr/lib/jvm/java-8-zulu-openjdk-jdk # switch to Java 8 if needed
```

```bash
git clone https://github.com/k-tamura/easybuggy4sb.git
cd easybuggy4sb
git checkout 2.0.0
mvn spring-boot:run
```

Open `https://<HOST>`. Stop with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Build the runnable/deployable WAR

```bash
mvn clean package
```

## Mini-CTF (flag collecting)

Each vulnerability hides a `FLAG(...)` string that you can only obtain by successfully
attacking it. Paste collected flags into the scoreboard at `https://<HOST>/flags`. Turn on
**Hard Mode** on that page to hide the in-app attack hints for a tougher challenge. Flags are
stored server-side and survive restarts (including `docker compose up -d --build easybuggy`);
use the scoreboard's reset button to start over.

## Advanced (standalone `java -jar` only)

Override Spring Boot properties, e.g. the SMTP host/port:

```bash
java -jar -Dspring.mail.host=192.168.1.2 -Dspring.mail.port=9925 ROOT.war
```

JVM options useful for the memory-leak / GC / deadlock demos and heap-dump capture:

```
-Xmx256m -XX:MaxMetaspaceSize=64m -XX:MaxDirectMemorySize=90m -XX:+UseSerialGC -Xloggc:logs/gc.log -Xloggc:logs/gc_%p_%t.log -XX:+PrintHeapAtGC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=10M -XX:GCTimeLimit=15 -XX:GCHeapFreeLimit=50 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/ -XX:ErrorFile=logs/hs_err_pid%p.log -XX:NativeMemoryTracking=summary -agentlib:jdwp=transport=dt_socket,server=y,address=9009,suspend=n -Dderby.stream.error.file=logs/derby.log -Dderby.infolog.append=true -Dderby.language.logStatementText=true -Dderby.locks.deadlockTrace=true -Dderby.locks.monitor=true -Dderby.storage.rowLocking=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=7900 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -ea
```

## Attach a remote debugger

EasyBuggy Boot exposes debug port **9009** (both under Docker Compose and with the JVM
`-agentlib:jdwp=...,address=9009` option above):

* Connection type: Standard (Socket Listen)
* Host: localhost
* Port: 9009

## Translate EasyBuggy into your language

Please create messages_**.properties for your language or use [crowdin.com](https://crowdin.com/project/easybuggy4sb). It is very easy!
