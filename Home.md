# ScalaDays 2023 - TicTacToe

For a better experience, use the following link to [join to the Slack's workspace](https://join.slack.com/t/scaladaysmadr-swl6470/shared_invite/zt-22s4t5aee-ijZ~U4yTfXTOXoFr4~TDIA)

This workshop will guide you in building a 2-player real-time strategy game entirely using Scala 3. By the end of this workshop, you will gain knowledge about:

- Scala 3
- Scala.js
- Functional Domain Modeling
- Functional Reactive Programming with a style similar to [Elm](https://elm-lang.org/) using [Tyrian](https://github.com/purplekingdomgames/tyrian)
- Kafka consumers and producers
- Docker
- docker-compose
- sbt-native-packager
- sbt tasks
- Tagless Final
- http4s with websockets

# Prerequisites

To participate in this workshop, you will need:

1. A computer with a keyboard, monitor, and a wireless internet connection.
2. A desktop version of Docker, such as [Docker Desktop](https://www.docker.com/products/docker-desktop/) (which is free for open source projects) or [Rancher Desktop](https://rancherdesktop.io/) running the Docker daemon.
3. [Git](https://git-scm.com/).
4. For Windows users only: [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).
5. [Node.js](https://nodejs.org/en).
6. [Scala base installation](https://docs.scala-lang.org/getting-started/index.html).
7. Java 11+ (likely installed with [SDKMAN!](https://sdkman.io/)).
8. [Intellij IDEA with the Scala plugin](https://docs.scala-lang.org/getting-started/intellij-track/getting-started-with-scala-in-intellij.html), [VSCode with metals](https://scalameta.org/metals/docs/editors/vscode/), or any other [metals-compatible editor](https://scalameta.org/metals/docs/).

# How to Launch Docker Desktop 

## For macOS Users

1. Open the Finder.
2. Navigate to the "Applications" folder.
3. Double-click on "Docker.app" to start Docker Desktop.

> | ℹ️ **Note** |
> | :-- |
> |A whale 🐳 icon in the top status bar signifies Docker Desktop is running and can be accessed from a terminal.|

## For Windows Users

1. Click on the Windows start menu.
2. Begin typing "Docker Desktop".
3. When Docker Desktop appears in the search results, click on it to launch.

> | ℹ️ **Note** |
> | :-- |
> |A Docker icon in the Windows system tray signifies Docker Desktop is running and can be accessed from a terminal.|

## For Linux Users (Using Ubuntu as an Example)

1. Click on the Ubuntu 'Show Applications' button located at the bottom of the sidebar, or press "Super+A".
2. Begin typing "Docker Desktop".
3. When Docker Desktop appears in the search results, click on it to launch.

> | ℹ️ **Note** |
> | :-- |
> |A Docker icon in the status bar signifies Docker Desktop is running and can be accessed from a terminal.|

# How to Run the Project

To run the project, follow the steps below:

```bash
# Launch sbt
sbt

# Inside the sbt shell, enter the following command. This will incrementally compile the project and execute the `dockerComposeUp` task whenever a source file changes.
~scaladays-workshop-2023/dockerComposeUp
```