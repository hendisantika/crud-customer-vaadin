# crud-customer-vaadin

[![Java CI with Gradle](https://github.com/hendisantika/crud-customer-vaadin/actions/workflows/gradle.yml/badge.svg)](https://github.com/hendisantika/crud-customer-vaadin/actions/workflows/gradle.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?logo=springboot)
![Vaadin](https://img.shields.io/badge/Vaadin-25-00B4F0?logo=vaadin)
![Gradle](https://img.shields.io/badge/Gradle-9.9-02303A?logo=gradle)

Vaadin is a Java framework that simplifies front-end development by providing a rich set of reusable UI components and
layouts. In this Spring Boot and Vaadin tutorial, we will explore the process of developing a basic CRUD application.

### Basic Layouts

The Vaadin UI components are created inside a Layout. Layouts decide how components are positioned in the browser
window.

![Vaadin Layout](img/layout.png "Vaadin Layout")

Vaadin provides several layout components and each has its own purpose and usage.

* AppLayout: includes a header, a sidebar or menu, and a content area where the main content of the application is
  displayed.
* VerticalLayout: displays components vertically in a top-down order or to stack components vertically.
* HorizontalLayout: displays components horizontally in a left-to-right order or to align components horizontally.
* GridLayout: divides the available space into a grid of cells for creating more complex grid-based layouts.
* FormLayout: organizes components in a single column with their captions for creating forms or vertical layouts with
  captions.
* SplitLayout: divides the available space into two or more resizable areas.
* Tabs: organizes components into separate tabs for creating multi-tab views.
  In this tutorial, we are using the VerticalLayout implementation.

### Tech Stack

| Component       | Version                          |
|-----------------|----------------------------------|
| Java (JDK)      | 25 (Gradle toolchain)            |
| Spring Boot     | 4.2.x                            |
| Vaadin Flow     | 25.3.x                           |
| Spring Data JPA | via Spring Boot                  |
| Database        | H2 (in-memory)                   |
| Build tool      | Gradle 9.9 (Kotlin DSL, wrapper) |
| Lombok          | via Spring Boot                  |

Dependency versions (Spring Boot, Vaadin plugin & BOM) are managed in
[`gradle/libs.versions.toml`](gradle/libs.versions.toml), so the Vaadin Gradle plugin and the Vaadin BOM always share the
same version.

### Prerequisites

* JDK 25
* Node.js is **not** required — the Vaadin Gradle plugin downloads it automatically when building the frontend.

### Things todo list

1. Clone this repository: `git clone https://github.com/hendisantika/crud-customer-vaadin.git`
2. Navigate to the folder: `cd crud-customer-vaadin`
3. Run the application: `./gradlew bootRun`
4. Open your favorite browser: http://localhost:8080

### Build & Test

```shell
# compile, build the Vaadin frontend bundle and run all tests
./gradlew build

# run tests only
./gradlew test

# build an executable jar and run it
./gradlew clean build
java -jar build/libs/crud-customer-vaadin-0.0.1-SNAPSHOT.jar
```

### Continuous Integration & Dependency Updates

* **GitHub Actions** ([`.github/workflows/gradle.yml`](.github/workflows/gradle.yml)) builds and tests the project with
  JDK 25 (Temurin) on every push and pull request to `main`, and submits the dependency graph for Dependabot alerts.
* **Dependabot** ([`.github/dependabot.yml`](.github/dependabot.yml)) checks Gradle dependencies daily and GitHub
  Actions weekly. Related updates are grouped (Spring Boot, Vaadin, Lombok, Gradle wrapper, GitHub Actions), labeled and
  use conventional commit prefixes (`chore(deps)`, `ci(deps)`).

### Image Screen shot

Add New Person

![Add New Person](img/index1.png "Add New Person")

![Add New Person](img/index2.png "Add New Person")
