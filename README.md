# Sales Management System

A desktop application for sales representatives to import, manage, and analyze their sales receipt data. This tool allows for easy calculation of sales statistics and exporting of reports to various file formats.

## Features

- **Import Data:** Load sales representative data from `.txt`, `.xml`, and `.html` files.
- **Manual Data Entry:** Add new receipts for a representative through the user interface.
- **Statistical Analysis:** Calculate a variety of sales metrics, including:
  - Total sales value
  - Total items sold
  - Sales totals for specific item categories (Coats, Shirts, Skirts, Trousers)
- **Commission Calculation:** Compute the sales representative's commission based on their sales.
- **Export Reports:** Save the generated statistical reports in `.txt`, `.xml`, or `.html` format.
- **Interactive GUI:** A user-friendly graphical interface built with Java Swing.

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites

You need to have the Java Development Kit (JDK) installed on your system. Version 8 or higher is recommended. You can verify your installation by running:

```bash
java -version
javac -version
```

### Building

1.  Open a terminal or command prompt in the root directory of the project.
2.  Create a directory to store the compiled class files:

    ```bash
    mkdir bin
    ```

3.  Compile the Java source files into the `bin` directory.

    For Linux/macOS:
    ```bash
    javac -d bin $(find src -name "*.java")
    ```

    For Windows (Command Prompt):
    ```batch
    dir /s /B src\*.java > sources.txt
    javac -d bin @sources.txt
    del sources.txt
    ```

### Running the Application

Once the project is compiled, you can run the application with the following command:

```bash
java -cp bin gui.ReceiptImportWindow
```

This will launch the main application window.

## Usage

The application provides a guided workflow through a series of windows.

1.  **Import Data:**
    -   In the first window, click one of the "Import from..." buttons to select a `.txt`, `.xml`, or `.html` file containing sales representative data.
    -   The representative from the file will be added to the list on the right.
    -   You can import multiple files for different representatives.

2.  **Select Representative:**
    -   Click on the name of a representative in the list.
    -   Click the "Next" button to proceed.

3.  **Choose Statistics and Add Receipts:**
    -   On the second screen, check the boxes for the statistics you wish to calculate for the selected representative.
    -   You can also manually add a new receipt to the representative's record using the "Add New Receipt" section.

4.  **View and Export Report:**
    -   Click "Next" to view the generated statistics.
    -   In the final window, you can see the results and choose to export them into a `.txt`, `.xml`, or `.html` file by clicking the corresponding "Export to..." button.

## Running the Tests

The project includes a suite of unit tests written with JUnit 4.

### Prerequisites for Testing

Before running the tests, you need to download the following JAR files and place them in the root directory of the project:

1.  **JUnit 4:** Download `junit-4.13.2.jar` from [Maven Central](https://search.maven.org/remotecontent?filepath=junit/junit/4.13.2/junit-4.13.2.jar).
2.  **Hamcrest:** Download `hamcrest-core-1.3.jar` from [Maven Central](https://search.maven.org/remotecontent?filepath=org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar).

### Compiling and Running Tests

1.  First, ensure the main application is compiled as described in the "Building" section.

2.  Compile the test files. Run the following command from the root directory (make sure you have the `.jar` files in the same directory).

    For Linux/macOS:
    ```bash
    javac -d bin -cp "bin:junit-4.13.2.jar" $(find src/tests -name "*.java")
    ```

    For Windows (Command Prompt):
    ```batch
    dir /s /B src\tests\*.java > test_sources.txt
    javac -d bin -cp "bin;junit-4.13.2.jar" @test_sources.txt
    del test_sources.txt
    ```

3.  Run a specific test class using the JUnit test runner. For example, to run the tests for the `Address` class:

    For Linux/macOS:
    ```bash
    java -cp "bin:junit-4.13.2.jar:hamcrest-core-1.3.jar" org.junit.runner.JUnitCore tests.data.AddressTest
    ```

    For Windows (Command Prompt):
    ```batch
    java -cp "bin;junit-4.13.2.jar;hamcrest-core-1.3.jar" org.junit.runner.JUnitCore tests.data.AddressTest
    ```
    You can replace `tests.data.AddressTest` with the name of any other test class to run it.

## Project Structure

The project source code is organized into the following main packages:

-   `src/data`: Contains the core data model classes that represent the application's entities, such as `Receipt`, `Representative`, `Company`, and `Address`.
-   `src/gui`: Holds all the Java Swing components that make up the graphical user interface, including the main windows and dialogs.
-   `src/input`: Includes classes responsible for parsing input files. Each file format (`TXT`, `XML`, `HTML`) has its own dedicated parser.
-   `src/output`: Contains classes for generating and writing the final statistical reports to different file formats.
-   `src/tests`: Includes all unit tests for the project, organized in sub-packages that mirror the main source structure.
