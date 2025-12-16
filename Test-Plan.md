## Title: 
Test coverage on four key components of the Utah Valley University website
## Objective: 
The objective of this test plan is to validate and verify user interface and user experience of functionality, behavior, and visual design across all four key components to ensure defined criteria is met and gives a seamless experience for users. 
## In Scope: 
Scope includes testing the following four components:
- The top Search Index A-W letters
- The Admission FAQ component
- The Service Desk component
- The Program Information component

Of the four listed components, there will be manual testing to verify visual design elements respond with correct transition change when clicked and hovered over. In addition, manual testing will verify content components accuracy, grammar, formatting and spelling of all clicked elements to ensure quality and consistency is precise.

Automated testing includes integration testing, positive testing and smoke testing to validate each component page loads properly, button functionality, expected content matches the associated button clicked, and to verify back end processes request information properly following correct information displayed on front end. 
## Out Scope: 
This test plan will not include any other components or other pages Utah Valley University provides to be tested other than the ones that have been listed in the “In Scope” section of this test plan. 
## Test Scenarios: 
- Verify hover interaction triggers component design layout
- Verify click interaction triggers and changes component design layout 
- Validate buttons functionality across all four components are clickable
- Verify all four components content is accurate to each element
- Verify all four components content have proper formatting (spelling and grammar)
## Test Environment: 
The testing will be conducted on a hardware laptop (Windows 11) and Chrome browser version 143.0.7444.175 (Official Build) (64-bit).
## Testing Tools/Techniques: 
- Testing tools include, building automated tests in Visual Studio Code and executing it using framework WebDriver IO with JavaScript. 
- Using Windows 11 computer on Chrome browser. Visual Studio code terminal for Git commands to be pushed into GitHub repository. 
- Any detected bugs will be documented using Jira
- Manual test scripts will be executed and documented through Jira. 
- Testing techniques include manual and automated testing which include:
     - Smoke testing,  Integration Testing, and Happy Path (Positive) testing.
## Defect Management: 
Any discrepancies and bugs found will be reported and documented in Jira.
## Entry Criteria: 
- Access granted for automated testing on Utah Valley University site
- Automotive tests built in Visual Studio Code with the framework WebDriverIO
- All Manual Tests are written and uploaded to Jira. 
## Exit Criteria: 
All test scripts and test cases have been executed and end results show a passing with no bugs detected during the process of automated, and manual testing. All automotive test projects are pushed into GitHub. 
