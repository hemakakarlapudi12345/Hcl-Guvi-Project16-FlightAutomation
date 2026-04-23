# ✈️ Flight Booking Automation Framework

A robust end-to-end Selenium automation framework for the [BlazeDemo](https://blazedemo.com) flight booking web application. Built with Java, TestNG, and the Page Object Model pattern, it covers the complete booking flow — from flight search through purchase confirmation — along with form validation scenarios.

---

## 📑 Table of Contents

- [Tech Stack](#tech-stack)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Test Modules](#test-modules)
- [Reports & Screenshots](#reports--screenshots)

---

## 🛠️ Tech Stack

| Tool / Library         | Version    | Purpose                          |
|------------------------|------------|----------------------------------|
| Java                   | 11+        | Core programming language        |
| Selenium WebDriver     | 4.41.0     | Browser automation               |
| TestNG                 | 7.10.2     | Test execution & management      |
| Maven                  | 3.x        | Build & dependency management    |
| WebDriverManager       | 5.7.0      | Automatic driver setup           |
| ExtentReports          | 5.1.1      | HTML test reporting              |
| Apache POI             | 5.2.5      | Excel data support               |
| Log4j                  | 2.22.1     | Logging                          |

---

## ✨ Key Features

- **Page Object Model (POM)** — Clean separation of page logic and test logic
- **DataProvider** — Data-driven tests with multiple input sets
- **Configurable browser & URL** — Easily switch browsers and environments via `config.properties`
- **Headless execution support** — Run tests without a visible browser window
- **Automatic screenshot capture** — Screenshots taken automatically on test failure
- **ExtentReports HTML reporting** — Detailed, visual HTML reports after every test run
- **FluentWait** — Robust handling of dynamic and asynchronous page elements
- **TestNG Listeners** — Lifecycle hooks for screenshots and report integration

---

## 📁 Project Structure

```
FlightBooking-Application-main/
│
├── src/main/java/com/srm/
│   ├── base/
│   │   ├── BasePage.java          # Common page utilities (waits, actions)
│   │   └── BaseTest.java          # Test setup/teardown (driver init)
│   ├── driver/
│   │   └── DriverFactory.java     # WebDriver instantiation logic
│   ├── listeners/
│   │   └── TestListener.java      # TestNG listener (screenshots + reports)
│   ├── pages/
│   │   ├── HomePage.java          # City selection & search
│   │   ├── FlightListPage.java    # Flight results & selection
│   │   ├── PurchasePage.java      # Passenger & payment form
│   │   └── ConfirmationPage.java  # Booking confirmation
│   └── utils/
│       ├── ConfigReader.java      # Reads config.properties
│       ├── ExtentManager.java     # ExtentReports lifecycle manager
│       └── ScreenshotUtil.java    # Screenshot capture utility
│
├── src/test/java/com/srm/tests/
│   ├── FlightSearchTest.java      # Search flights for multiple routes
│   ├── FlightSelectionTest.java   # Select a flight from results
│   ├── PurchaseTest.java          # End-to-end purchase flow
│   ├── DifferentRouteTest.java    # Multiple origin-destination routes
│   └── ValidationTest.java        # Form validation & negative tests
│
├── src/test/resources/
│   └── config.properties          # Browser, URL, timeout settings
│
├── screenshots/                   # Auto-captured failure screenshots
├── reports/
│   └── ExtentReport.html          # Generated HTML test report
├── testng.xml                     # TestNG suite configuration
└── pom.xml                        # Maven build configuration
```

---

## ✅ Prerequisites

- **Java JDK 11 or higher** — [Download](https://www.oracle.com/java/technologies/downloads/)
- **Apache Maven 3.x** — [Download](https://maven.apache.org/download.cgi)
- **Google Chrome** (or Firefox) installed on your machine
- Internet access to reach `https://blazedemo.com`

Verify your setup:

```bash
java -version
mvn -version
```

---

## ⚙️ Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/FlightBooking-Application.git

# 2. Navigate into the project directory
cd FlightBooking-Application-main

# 3. Install dependencies
mvn clean install -DskipTests
```

---

## 🔧 Configuration

Edit `src/test/resources/config.properties` to customise the test environment:

```properties
browser=chrome        # chrome | firefox | edge
baseUrl=https://blazedemo.com
timeout=20            # Explicit wait timeout in seconds
```

---

## ▶️ Running Tests

**Run the full test suite via TestNG XML:**

```bash
mvn test -DsuiteXmlFile=testng.xml
```

**Run all tests using Maven's default lifecycle:**

```bash
mvn test
```

**Run a specific test class:**

```bash
mvn test -Dtest=PurchaseTest
```

---

## 🧪 Test Modules

| Test Class             | Description                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| `FlightSearchTest`     | Data-driven search across 3 city pairs (Boston→London, Paris→Berlin, Mexico City→Rome) using `@DataProvider` |
| `FlightSelectionTest`  | Selects the first available flight and verifies navigation to the purchase page |
| `PurchaseTest`         | Full end-to-end flow: search → select → fill form → confirm booking         |
| `DifferentRouteTest`   | Verifies flight availability for multiple distinct routes in sequence        |
| `ValidationTest`       | Negative tests: empty name, invalid card number, all fields empty            |

### Test Routes Used

- Boston → London
- Paris → Berlin / Paris → London
- Mexico City → Rome

---

## 📊 Reports & Screenshots

After a test run, open the generated HTML report in your browser:

```
reports/ExtentReport.html
```

The report includes:

- Pass / Fail / Skip status per test
- Timestamps and duration
- Embedded screenshots for failed tests

**Failure screenshots** are saved automatically to the `screenshots/` directory with a timestamp in the filename, e.g.:

```
screenshots/invalidCardValidation_1776347332825.png
```

---

## 🏗️ Design Patterns

- **Page Object Model (POM)** — Each web page has a dedicated class encapsulating its locators and actions, keeping tests clean and maintainable.
- **BaseTest** — Centralises WebDriver setup and teardown so every test class inherits a ready-to-use `driver` instance.
- **BasePage** — Provides shared utilities like `FluentWait`, element interaction helpers, and scrolling — no duplication across page classes.
- **TestListener** — Implements `ITestListener` to hook into TestNG events, enabling automatic screenshot capture and Extent report entries on failure.
