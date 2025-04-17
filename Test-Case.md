# Bitcoin Sentiment Predictor Test Cases

## API Tests (test_api.py)

### Test Case ID: API-001
**Title:** Bitcoin API Data Validation  
**Description:** Validates the Bitcoin price history API endpoint functionality and data structure

**Preconditions:**
1. API server is running at http://127.0.0.1:6969
2. Network connectivity is established

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Send GET request to `/bitcoin` | Response status code is 200 | pass |
| 2 | Verify response structure type | Response is a list | pass |
| 3 | Verify each item has required fields | Each item contains "date" and "price" keys | pass |
| 4 | Verify date format | "date" value follows "%Y-%m-%d %H:%M" format | pass |
| 5 | Verify price data type | "price" value is a number (float or integer) | pass |

**Test Data:**
- No specific input data required

**Expected Results:**
- API returns correctly formatted Bitcoin price data
- Date formats are valid
- Price values are numeric

---

### Test Case ID: API-002
**Title:** Reddit API Response Validation  
**Description:** Validates the Reddit posts API endpoint functionality with different limit values

**Preconditions:**
1. API server is running at http://127.0.0.1:6969
2. Reddit API credentials are valid
3. PRAW library is properly configured

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Send GET request to `/reddit?limit=5` | Response status code is 200 | pass |
| 2 | Verify response structure type | Response is a list | pass |
| 3 | Verify returned list length | List contains exactly 5 items | pass |
| 4 | Verify each item contains required fields | Each item contains "id", "time", "url", "title", "upvote", "num_comments", "text", "upvote_ratio" | pass |
| 5 | Verify time format | "time" value follows "%Y-%m-%d %H:%M:%S" format | pass |
| 6 | Verify field data types | Field types match expected types (string for id/url/title/text, numeric for upvote/comments/ratio) | pass |
| 7 | Send GET request to `/reddit` (default) | Response status code is 200 | pass |
| 8 | Verify default response size | Response contains more than 500 items | pass |

**Test Data:**
- `/reddit?limit=5`
- `/reddit` (default)

**Expected Results:**
- API returns Reddit posts with correct structure
- Limit parameter functions as expected
- All fields have correct data types

---

### Test Case ID: API-003
**Title:** Sentiment Analysis API Validation  
**Description:** Validates the sentiment analysis API endpoint functionality and accuracy

**Preconditions:**
1. API server is running at http://127.0.0.1:6969
2. NLTK with vader_lexicon is properly configured  

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Send GET request to `/sentiment?text=Omega` | Response status code is 200 | pass |
| 2 | Verify response structure type | Response is a dictionary | |
| 3 | Verify response contains required fields | Response contains "result" and "score" keys | pass |
| 4 | Verify "result" data type | "result" value is a string | |
| 5 | Verify "score" structure | "score" is a dictionary with "neg", "neu", "pos", "compound" keys | pass |
| 6 | Verify score values data types | All score values are numbers (float or integer) | pass |
| 7 | Test positive sentiment with text "Bitcoin is going to the moon and I love it!" | "result" value is "positive" | pass |
| 8 | Test neutral sentiment with text "Bonato" | "result" value is "neutral" | pass |
| 9 | Test negative sentiment with text "I will destroy bitcoin system." | "result" value is "negative" | pass |

**Test Data:**
- `text=Omega`
- `text=Bitcoin is going to the moon and I love it!`
- `text=Bonato`
- `text=I will destroy bitcoin system.`

**Expected Results:**
- API returns sentiment analysis with correct structure
- Sentiment classification ("positive", "neutral", "negative") is accurate

---

### Test Case ID: API-004
**Title:** Model Prediction Result Validation  
**Description:** Validates the Bitcoin price prediction model API endpoint

**Preconditions:**
1. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Send GET request to `/result` | Response status code is 200 | pass |
| 2 | Verify response structure type | Response is a dictionary | pass |
| 3 | Verify response contains required fields | Response contains "direction" and "confident" keys | pass |
| 4 | Verify "direction" data type | "direction" value is a string | pass |
| 5 | Verify "confident" data type | "confident" value is a number (float or integer) | pass |

**Test Data:**
- No specific input data required

**Expected Results:**
- API returns prediction result with correct structure
- Direction is provided as a string
- Confidence is provided as a numeric value

## Component Tests (test_component.py)

### Test Case ID: COMP-001
**Title:** Bitcoin Dashboard Refresh Functionality  
**Description:** Validates that the Bitcoin dashboard refresh button updates data

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on the Bitcoin dashboard in the navigation bar | Bitcoin dashboard page loads | pass |
| 3 | Note the timestamp in the caption container | Initial timestamp is recorded | pass |
| 4 | Wait 3 seconds | | pass |
| 5 | Click the refresh button | Page refreshes data | pass |
| 6 | Wait for new data to load | | pass |
| 7 | Note the new timestamp | New timestamp is recorded | pass |
| 8 | Compare timestamps | New timestamp is at least 3 seconds newer than original | pass |

**Test Data:**
- No specific input data required

**Expected Results:**
- Refresh button triggers data update
- Timestamp updates to reflect new data load time

---

### Test Case ID: COMP-002
**Title:** Sentiment Analysis - Positive Text Submission  
**Description:** Validates sentiment analysis for positive text input

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on Sentiment Analysis in the navigation bar | Sentiment Analysis page loads | pass |
| 3 | Enter "I love Bitcoin" in the text input field | Text is entered in the field | pass |
| 4 | Click the Submit button | Form is submitted | pass |
| 5 | Wait for the result to appear | A green result indicator appears | pass |
| 6 | Verify that the result is displayed with green styling | Result is displayed with positive (green) styling | pass |

**Test Data:**
- Input text: "I love Bitcoin"

**Expected Results:**
- Text is classified as positive sentiment
- Result is displayed with green styling

---

### Test Case ID: COMP-003
**Title:** Sentiment Analysis - Negative Text Submission  
**Description:** Validates sentiment analysis for negative text input

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on Sentiment Analysis in the navigation bar | Sentiment Analysis page loads | pass |
| 3 | Enter "I hate you" in the text input field | Text is entered in the field | pass |
| 4 | Click the Submit button | Form is submitted | pass |
| 5 | Wait for the result to appear | A red result indicator appears | pass |
| 6 | Verify that the result is displayed with red styling | Result is displayed with negative (red) styling | pass |

**Test Data:**
- Input text: "I hate you"

**Expected Results:**
- Text is classified as negative sentiment
- Result is displayed with red styling

---

### Test Case ID: COMP-004
**Title:** Sentiment Analysis - Neutral Text Submission  
**Description:** Validates sentiment analysis for neutral text input

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on Sentiment Analysis in the navigation bar | Sentiment Analysis page loads | pass |
| 3 | Enter "Banana" in the text input field | Text is entered in the field | pass |
| 4 | Click the Submit button | Form is submitted | pass |
| 5 | Wait for the result to appear | A gray result indicator appears | pass |
| 6 | Verify that the result is displayed with gray styling | Result is displayed with neutral (gray) styling | pass |

**Test Data:**
- Input text: "Banana"

**Expected Results:**
- Text is classified as neutral sentiment
- Result is displayed with gray styling

---

### Test Case ID: COMP-005
**Title:** Sentiment Analysis - Next Post Functionality  
**Description:** Validates the "Next Post" button loads different Reddit posts

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on Sentiment Analysis in the navigation bar | Sentiment Analysis page loads | pass |
| 3 | Record the title of the current post | Initial post title is recorded | pass |
| 4 | Click the "Next Post" button | A new post loads | pass |
| 5 | Click the "Next Post" button again | Another new post loads | pass |
| 6 | Compare the current title with the initial title | Titles are different, confirming post changed | pass |

**Test Data:**
- No specific input data required

**Expected Results:**
- Next Post button loads different Reddit posts
- Post titles change with each click

---

### Test Case ID: COMP-006
**Title:** API Documentation - Endpoint Execution  
**Description:** Validates the API documentation execute buttons for all endpoints

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on API in the navigation bar | API Documentation page loads | pass |
| 3 | Wait for all expanders to load | Expanders are displayed | |
| 4 | Click on each expander to open it | Each expander opens, showing endpoint details | pass |
| 5 | For the Reddit endpoint, enter "2" in the limit field | Value is entered | |
| 6 | For the Sentiment endpoint, enter "I love you" in the text field | Value is entered | pass |
| 7 | Click each Execute button | API requests are sent | pass |
| 8 | Wait for JSON responses to appear | JSON response appears for each endpoint | pass |
| 9 | Verify that each response contains valid data | Each response contains the expected data structure | pass |

**Test Data:**
- Reddit limit: "2"
- Sentiment text: "I love you"

**Expected Results:**
- All API endpoints can be executed from the documentation page
- JSON responses appear with valid data

## End-to-End Tests (test_end_to_end.py)

### Test Case ID: E2E-001
**Title:** Full Application Navigation and Functionality  
**Description:** Validates the entire application by navigating through all pages and testing key features

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Get all navigation bar items | Navigation items are found | pass |
| 3 | Click on Bitcoin dashboard | Bitcoin dashboard page loads | pass |
| 4 | Click the refresh button | Data refreshes | pass |
| 5 | Take a screenshot | Screenshot is saved | pass |
| 6 | Click on Sentiment Analysis | Sentiment Analysis page loads | pass |
| 7 | Enter "I love Bitcoin" in the text field | Text is entered | pass |
| 8 | Click the Submit button | Form is submitted | pass |
| 9 | Wait for positive (green) result | Positive result appears | pass |
| 10 | Take a screenshot | Screenshot is saved | pass |
| 11 | Click on API Documentation | API Documentation page loads | pass |
| 12 | Click on each expander | Each expander opens | pass |
| 13 | Enter test data in each required field | Data is entered | pass |
| 14 | Click Execute for each endpoint | API requests are sent | pass |
| 15 | Wait for JSON responses | JSON responses appear | pass |
| 16 | Take a screenshot | Screenshot is saved | pass |

**Test Data:**
- Sentiment text: "I love Bitcoin"
- Reddit limit: "2"
- Sentiment API text: "I love you"

**Expected Results:**
- All pages can be accessed through navigation
- Key features on each page function correctly
- Screenshots are captured for verification

## Negative Tests (test_negative.py)

### Test Case ID: NEG-001
**Title:** Sentiment API Missing or Invalid Input Handling  
**Description:** Validates how the sentiment API handles missing or invalid inputs

**Preconditions:**
1. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Send GET request to `/sentiment` without any parameters | Response status code is 422 (Unprocessable Entity) | pass |
| 2 | Send GET request to `/sentiment` with empty text parameter | Response status code is 200 | pass |
| 3 | Verify result for empty text | "result" value is "neutral" | pass |
| 4 | Send GET request with numeric text (`text=123456`) | Response status code is 200 | pass |
| 5 | Verify result for numeric text | "result" value is "neutral" | pass |

**Test Data:**
- No parameters
- `text=` (empty string)
- `text=123456` (numeric only)

**Expected Results:**
- Missing parameters return appropriate error code (422)
- Empty or non-textual inputs are processed as neutral sentiment

---

### Test Case ID: NEG-002
**Title:** API Documentation - Error Handling for Missing Parameters  
**Description:** Validates error handling in the API documentation when required parameters are missing

**Preconditions:**
1. Website server is running at http://localhost:8501
2. API server is running at http://127.0.0.1:6969

**Test Steps:**

| # | Action | Expected Result | Status |
|---|--------|----------------|--------|
| 1 | Navigate to the website homepage | Page loads successfully | pass |
| 2 | Click on API in the navigation bar | API Documentation page loads | pass |
| 3 | Click on the Sentiment Analysis expander | Expander opens | pass |
| 4 | Click the Execute button without entering any text | Request is sent | pass  |
| 5 | Wait for error message | Error message appears | pass  |
| 6 | Verify error message content | Error indicates missing required parameter | pass |

**Test Data:**
- No data entered for required text parameter

**Expected Results:**
- API documentation displays appropriate error message when required parameters are missing
- Error message is clearly visible to the user
