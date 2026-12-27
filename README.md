# 🛒 Amazon India — Automation Framework

---

**A structured automation system built for real-world reliability — not just script execution.**

It focuses on:

* 🧠 Stability over flakiness  
* ⚡ Fast debugging  
* 🏗 Clean, scalable architecture  

---

## 🧩 Core Concept

This framework is designed around **strict separation of responsibilities**.

### 🔹 Test Logic — Behavior Layer

* Defined using **BDD (Cucumber)**
* Human-readable scenarios
* Maps business intent → execution

---

### 🔸 Execution — Automation Layer

* Selenium-driven interactions  
* Handles synchronization + dynamic elements  
* Designed for unstable, real-world UI  

> ⚠️ Logic and UI handling NEVER mix.

---

## 🎯 Purpose

This system is designed to:

* Reduce flaky failures  
* Improve debugging speed  
* Maintain clean test structure  
* Simulate real user journeys  

---

## ⚙️ System Philosophy

* ❌ Not script-heavy automation  
* ❌ Not tool-dependent design  
* ❌ Not fragile UI tests  

* ✅ Stability-first execution  
* ✅ Clean architecture  
* ✅ Scalable framework  

---

## 🧠 How It Works

| Layer            | Responsibility                          |
|------------------|----------------------------------------|
| Feature Files    | Business scenarios (BDD)               |
| Step Definitions | Logic mapping                         |
| Page Objects     | UI abstraction                        |
| Utils            | Retry, logs, screenshots              |

---

## 🚀 Core Capabilities

### 🔁 Retry Control System

* Built using TestNG `IRetryAnalyzer`, which runs a failed scenario once more  
* Handles transient failures  
* Reduces false failures  

---

### 🧠 Stable Interaction Strategy

* Explicit waits before each click and entry, on top of a 10-second implicit wait  
* One fixed 3-second pause after adding to the cart  
* Locators that accept several forms of the "Add to Cart" button  

---

### 📸 Failure Visibility

* Screenshots on failure only  
* Attached to reports  
* Faster debugging  

---

### 📊 Execution Insight

* Extent Reports  
* Step-level logs  
* Clear execution flow  

---

## 🏗 Framework Structure

```text
src/test/java/
├── base/             # Driver and shared actions
├── pages/            # Page Objects
├── stepdefinitions/  # BDD mapping and hooks
├── runners/          # Execution control
└── utils/            # Retry, logs, screenshots, settings

src/test/resources/
├── features/         # Test scenarios
├── config.properties # Browser setting
├── extent.properties # Report location
└── log4j2.xml        # Logging
```

`Amazon_BRD_v1.0.docx` holds the requirements. `testng.xml` is the suite that Maven runs.

---

## 🧪 Execution Flow

There is one scenario, for the product "laptop":

1. Open Amazon India  
2. Search for the product  
3. Add the first result that has an "Add to Cart" button  
4. Open the cart  
5. Proceed to buy  
6. Check that the sign-in page opens (it does not sign in or order anything)  

---

## 📈 Design Priorities

* Stability > Speed  
* Clarity > Complexity  
* Reusability > Duplication  

---

## 🛠 Tech Stack

* Java  
* Selenium WebDriver  
* Cucumber  
* TestNG  
* Extent Reports  
* Log4j2  
* Maven  

---

## ▶️ Run

You need a JDK (11 or newer), [Maven](https://maven.apache.org/install.html) and Google Chrome.

```bash
git clone https://github.com/ParthGawli37/Amazon-Automation-Framework.git
cd Amazon-Automation-Framework
mvn clean test
```

Then open `target/ExtentReports/Report.html`, or `target/cucumber-reports.html` for the Cucumber report.

Only Chrome is supported. In `config.properties`, only `browser` is used: the address and the wait times are set in
the code.

---

## 🚧 Status

> 🟡 Active Development  
> The test runs on the live Amazon site, so it can fail when Amazon shows a robot check or changes its pages.

[AmazonAutomationFramework](https://github.com/ParthGawli37/AmazonAutomationFramework) is a separate project with
similar tests.

---

## 👨‍💻 Author

**Parth Suresh Gawli**  
QA Automation Engineer  

📧 10junespider@gmail.com  
🔗 linkedin.com/in/parthgawli  

---

## 📎 Vision

To build automation systems that:

* behave like real users  
* scale in real projects  
* and don’t break under change  

---

⭐ If this aligns with your mindset, explore the project.

