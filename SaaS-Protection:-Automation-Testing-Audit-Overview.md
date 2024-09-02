### Audit Report on Automated Testing in the SaaS Protection Project

#### Overview
The SaaS Protection project currently has automated tests in place using Java for frontend tests (129 tests) and Python for backend tests (46 tests). However, these tests are written using outdated versions of Selenium (from 2018). 

#### Key Findings
1. **Test Results Usage**: The results from these tests are not being utilized by the team.
2. **Test Data**: Most of the test data is outdated and irrelevant to the current state of the application.
3. **Selectors**: The selectors used in the tests are not up to date, causing failures and requiring maintenance.
4. **Test Execution**: The tests do not run without significant manual intervention.
5. **Test Case Documentation**: There is no documentation or test cases associated with these automated tests, making them difficult to maintain and understand.
6. **Dependency on Pet Projects**: The tests rely on personal projects (pet projects) developed by other developers, leading to concerns about long-term support and reliability.
7. **Test Coverage**: The number of tests is minimal, and coverage likely falls below 1%. The existing tests are simplistic and do not address complex scenarios. Similar basic tests could be written in large numbers for each page, but they wouldn’t significantly improve overall coverage.

#### Development Team Context
- The development team primarily uses PHP and Go as their programming languages. It is not practical for the development team to maintain automated tests in Python and Java.
- There are no well-documented test cases available on the project, making it challenging to ensure the coverage and relevance of automated tests.

#### Resource Constraints
- There is no dedicated automation engineer on the team.
- The team's manual tester, Patryck Pastych, has experimented with writing UI tests using Playwright/TypeScript. These tests are more modern and functional than the existing ones, but they require optimization. However, assigning Patryck to automation tasks is not ideal, as it would reduce his productivity as a manual tester without significant gains in automation.

#### Recommendations
1. **API Testing on PHP**: Given the team's expertise, I recommend focusing on expanding the API tests written in PHP for services like `api-gateway` and `cloud-api`. This would significantly reduce the manual testing workload and improve efficiency for both the development and testing teams.

2. **Selenium Tests**: The existing Selenium tests are outdated and based on older technology. While it is possible to revive these frameworks with a dedicated automation engineer (with a preference for Java), doing so would require substantial effort to document, update, and integrate these tests into the regression suite. Moreover, these frameworks use old technology, making long-term maintenance difficult. Without rewriting them using more modern technologies like Playwright or Selenide, these frameworks are not suitable for expansion or the addition of new test cases.

3. **UI Testing with Playwright**: The UI of the project is being gradually rewritten, and changes are frequent. Therefore, investing significant effort into UI testing at this stage is not recommended. If the opportunity arises to bring in or hire an automation engineer, planning their work around stable new pages would be more effective.

#### Conclusion
The current state of automated testing in the SaaS Protection project is outdated and not well integrated into the development process. I recommend focusing on expanding API tests using PHP, which aligns with the team's skills and can deliver immediate benefits. Reviving the existing Selenium-based tests is possible but may not be the best use of resources. Long-term, transitioning to modern tools like Playwright or Selenide for UI testing should be considered as the project stabilizes. For successful automation, the team should have access to an automation engineer, either full-time or periodically. Ideally, the automation language should match the team's primary programming language or the skills of the automation engineer.


**P.S.** With approval from my management, I am available to assist part-time with API testing, including PHP, and can also help with the current tests if needed.