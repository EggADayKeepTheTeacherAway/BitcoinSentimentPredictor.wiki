# Introduction

### Purpose and scope of testing
This test plan outlines the testing approach for the Bitcoin Sentiment Predictor website. It defines the testing strategy, required resources, schedule, and deliverables to ensure the wensite meets quality standards before release.

### Test objectives
This test plan covers the Unit test, the API test, the Component test, the End-to-end test, and the Negative test of the website.

# Test Strategy

### Testing levels 
* Unit Testing: /sentiment API tested by developers
* Integration Testing: Testing between integrated components
* System Testing: End-to-end functional testing of complete website

### Testing types 
* Functional Testing: Verify that all features work as specified
* Usability Testing: Evaluate user interface and experience


### Testing Tools
* Unit test: pytest
* API test: pytest
* Component test: Playwright
* End-to-end test: Playwright
* Negative test: pytest
 
### Entry Criteria
* Requirements approved and finalized
* Development of features completed
* Unit tests passed at 90% or higher
* Test environment configured and stable
* Test data prepared and available

### Exit Criteria
* All test cases executed with 95% pass rate
* No critical or high-severity defects outstanding

# Test Schedule

### Major milestones
Test Planning Complete: April 17, 2025
Test Environment Setup: April 15, 2025
Test Case Development: April 16, 2025
Final Regression: April 17, 2025
Test Summary Report: April 17, 2025

### Dependencies
API server development completion by April 13, 2025
Main website development completion by April 14, 2025


# Deliverables

### Test cases/scenarios
* UI components load on all 4 pages
* API returns correct format & data types
* Sentiment scores match expected result for known inputs
* Handle missing/invalid query parameters gracefully
* All buttons and dropdowns are working correctly

### Test data
* Text samples for sentiment tests ("I love Bitcoin", "This is terrible", etc.)
* Mocked or actual API responses
* Edge case inputs (empty strings, long texts, invalid JSON)

### Test reports
* Summary of passed/failed tests
* Logs of UI + API testing (Playwright/pytest outputs)
* Bug list with severity