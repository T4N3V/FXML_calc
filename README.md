# JavaFX FXML Calculator

A small desktop calculator that demonstrates how to connect a JavaFX user interface defined in FXML to a Java controller.

The application accepts two numbers and supports addition, subtraction, multiplication, and division. The result is displayed in a third text field.

## Technologies

- Java
- JavaFX Controls and FXML 11.0.2
- Maven
- Java Platform Module System (JPMS)

## Project structure

```text
src/main/java/
├── module_calc.java
└── com/calculator/calculator/
    ├── Calculator.java
    └── FXMLDocumentController.java

src/main/resources/com/calculator/calculator/
└── FXMLDocument.fxml
```

- `Calculator.java` starts the JavaFX application and loads the FXML layout.
- `FXMLDocumentController.java` handles the four arithmetic actions.
- `FXMLDocument.fxml` defines the window, input fields, result field, labels, and buttons.
- `module_calc.java` contains the module declaration, but its checked-in filename is not the standard `module-info.java` required for a Java module descriptor.

## Requirements

- A Java Development Kit (JDK)
- Apache Maven

The repository does not currently pin a JDK or Maven version. Its JavaFX dependencies are version 11.0.2.

## Run locally

Clone the repository and enter its directory:

```bash
git clone https://github.com/T4N3V/FXML_calc.git
cd FXML_calc
```

The JavaFX Maven plugin is configured with the application entry point, so the intended run command is:

```bash
mvn clean javafx:run
```

The current `main` branch is not expected to complete this command on a conforming modern JDK because two checked-in build settings need correction:

1. `pom.xml` sets the Maven compiler `source` and `target` values to `0`.
2. The module declaration is stored in `src/main/java/module_calc.java` instead of the required `src/main/java/module-info.java` path.

[Draft PR #2](https://github.com/T4N3V/FXML_calc/pull/2) proposes both build-metadata corrections and a JDK 18 Maven check. It is unmerged, so those changes are not part of the default branch and this README does not claim that the application currently runs from a fresh `main` checkout.

## Usage

1. Enter a numeric value in **Number 1**.
2. Enter a numeric value in **Number 2**.
3. Select **Add**, **Subtract**, **Multiply**, or **Divide**.
4. Read the calculated value in **Result**.

## Screenshot

No screenshot asset is currently stored in the repository. A real application screenshot can be added here after the project is run successfully; no placeholder image is presented as actual output.

## Testing

The Maven file declares JUnit 5 dependencies, but the repository currently contains no test sources or CI workflow on `main`. After the build metadata is corrected, the intended test command is:

```bash
mvn test
```

Draft PR #2 runs that command with JDK 18, but with no test sources it checks dependency resolution, compilation, and test discovery rather than calculator behavior. No runtime or arithmetic test result is claimed for the current default branch.

## Current limitations

- Input is parsed directly as `double`; non-numeric text is not handled in the UI.
- Division by zero follows Java floating-point behavior and is not reported with a custom message.
- The result field remains editable.
- There are no automated tests.
- The compiler level in `pom.xml` and the module descriptor filename both need correction before command-line builds are portable across modern JDKs.
- The default branch has no CI workflow.

## Repository status

This is a compact educational JavaFX example rather than a packaged production application. The repository includes source code, the FXML layout, Maven configuration, and generated files under `target/`; it does not currently include releases, packaged installers, automated tests, screenshots, or CI on the default branch.
