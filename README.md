# RobotDemo

[![Robot dry run](https://github.com/momagdinayel/RobotDemo/actions/workflows/tests.yml/badge.svg)](https://github.com/momagdinayel/RobotDemo/actions/workflows/tests.yml)
![Robot Framework](https://img.shields.io/badge/Robot%20Framework-7.5-00C0B5?logo=robotframework&logoColor=white)
![SeleniumLibrary](https://img.shields.io/badge/SeleniumLibrary-6.9-43B02A?logo=selenium&logoColor=white)

A small Robot Framework learning project: suite and test setup/teardown, tags, scalar/list/dictionary variables, environment variables and two SeleniumLibrary browser tests.

## What it covers

| Test | Checks |
|------|--------|
| MyFirstTest, MySecondTest, MyThirdTest | Plain `Log` tests that show suite/test setup and teardown and default tags (`sanity`, `smoke`) |
| FirstSeleniumTest | Opens google.com, types a search and clicks the search button |
| SamleLoginTest | Logs into the [OrangeHRM demo](https://opensource-demo.orangehrmlive.com/) with the demo credentials, logs out, and logs the OS user and OS name from environment variables |

## Tech stack

- **Robot Framework 7.5** and **SeleniumLibrary 6.9** (Selenium 4, Selenium Manager downloads the driver)
- GitHub Actions dry run

## Project structure

```
.
├── src/test/TestSuite01.robot
├── requirements.txt
└── .github/workflows/tests.yml
```

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# syntax and keyword check only (what CI runs)
robot --dryrun --output NONE --report NONE --log NONE src/test

# real run; the browser defaults to Chrome
robot -d results src/test
robot -d results -v BROWSER:headlesschrome src/test
robot -d results -v BROWSER:firefox -i smoke src/test
```

You need the browser installed; Selenium Manager fetches the matching driver.

## Reports

`log.html`, `report.html` and `output.xml` go to the output directory (`results/` above) and are git-ignored.

## Notes

- `FirstSeleniumTest` fails against the live site. The locator `//div[4]//center/input[1]` now matches two buttons, the first of which is hidden, so `Click Button` raises `ElementNotInteractableException`. The test is kept as written; fix the locator or exclude the test (`--exclude` with its tag or name) for a green run.
- The OrangeHRM header locator was updated from `div[2]` to `div[3]` because the demo site's layout changed. With that, `SamleLoginTest` passes against the live demo.
- The OrangeHRM credentials in the Variables section of `TestSuite01.robot` are the public demo account.
- The repository used to contain a Maven `pom.xml` (Java 19, no dependencies, no build plugins) and a "Hello world" `Main.java`, left over from creating the project in IntelliJ. Nothing referenced them, so they were removed.

## Changelog

- **2026-12**: modernized for Robot Framework 7.5 and SeleniumLibrary 6.9. `@{list}[0]` and `&{dict}[key]` became `${list}[0]` and `${dict}[key]`, the browser is a `${BROWSER}` variable (default Chrome, so `headlesschrome` works on CI-like machines), environment variables have defaults, and the OrangeHRM menu locator was updated. Removed the unused Maven pom and Java class, geckodriver logs, screenshots and Robot output, and stopped committing IDE files. Pinned `requirements.txt` and added a GitHub Actions dry run.
- **2023-03**: first version.
