# E-commerce Testing Project

Graduation project for the DEPI Software Testing track. It has manual test cases and automated UI tests for an e-commerce demo site.

**Site under test:** https://awesomeqa.com/ui/index.php?route=account/account

## What's covered

- Registration
- Login
- Forgot password
- Product search
- Currency switching

Each feature has a page class (`*Page.java`) and a test class (`*Test.java`). All tests extend `BaseTest.java`, which handles browser setup and teardown.

The manual test cases are in `Manual Test Cases.xlsx`.

## Tech stack

- Java 11
- Selenium WebDriver 4.15
- TestNG 7.9
- WebDriverManager 5.6
- Maven

## Running the tests

You need JDK 11+, Maven, and Chrome.

```bash
git clone https://github.com/Ramy-ElHosary/E-commerce-Testing-Project-.git
cd E-commerce-Testing-Project-
mvn clean test
```

You can also run `testng.xml` directly from your IDE.

Note: the Java files are in the repo root instead of the standard Maven folders (`src/main/java`, `src/test/java`), so `mvn test` may not pick them up. If that happens, run `testng.xml` from the IDE.
