# Test Scenarios for Bitcoin Sentiment Predictor

**Scenario TS-001:** Bitcoin API Validation
**Feature/Module:** Bitcoin Price History
**Priority:** Critical
**Preconditions:**

1. The API server is running
2. Coingecko API is working fine

**Test Steps:**
1. Send a GET request to /bitcoin
2. Assert response status code is 200
3. Validate that the response is a list
4. Check that each item has:
5. "date" in format %Y-%m-%d %H:%M
6. "price" as a float

**Expected Results:**

The system retrieves current Bitcoin price data.

**Dependencies:**

Bitcoin API availability

<hr/>


**Scenario TS-002:** Reddit API Validation
**Feature/Module:** Reddit Posts that relate to Bitcoin
**Priority:** Critical
**Preconditions:**

1. The API server is running
2. Reddit API credentials are valid and set via environment variables
3. The PRAW library is properly configured

**Test Steps:**
1. Send a GET request to /reddit?limit=10
2. Assert response status code is 200
3. Validate that the response is a list
4. For each item in the response, check that it includes:  
   * `"id"` as a string  
   * `"time"` in format `%Y-%m-%d %H:%M:%S`  
   * `"url"` is a valid URL  
   * `"title"` is a non-empty string  
   * `"upvote"` is an integer  
   * `"num_comments"` is an integer  
   * `"text"` is a string (can be empty)  
   * `"upvote_ratio"` is a float or null  


**Expected Results:**

The API returns a structured list of Reddit posts related to Bitcoin with all expected fields formatted correctly.

**Dependencies:**

1. Reddit API availability
2. Environment variables for PRAW (CLIENT_ID, CLIENT_SECRET, USER_AGENT)

<hr/>


**Scenario TS-003:** Sentiment Analysis API Validation
**Feature/Module:** Sentiment Analysis
**Priority:** Critical
**Preconditions:**
1. The API server is running
2. nltk and vader_lexicon are downloaded and imported properly

**Test Steps:**
1. Send a GET request to /sentiment?text=Bitcoin%20is%20going%20to%20the%20moon!
2. Assert response status code is 200
3. Validate that the response JSON contains:
4. "result" as one of ["positive", "neutral", "negative"]
5. "score" is a dictionary with keys: neg, neu, pos, compound
6. Test with clearly positive, negative, and neutral text to verify output


**Expected Results:**

The API returns the correct sentiment classification and score for the input text.

**Dependencies:**

1. SentimentIntensityAnalyzer from NLTK working as expected
2. Vader lexicon is downloaded and loaded

<hr/>


**Scenario TS-004:** Bitcoin model prediction API Validation
**Feature/Module:** Bitcoin model predict result
**Priority:** Critical

**Preconditions:**
The API server is running

**Test Steps:**
1. Send a GET request to /result
2. Assert response status code is 200
3. Validate that the response JSON contains:
4. "direction" as one of ["down", "up"]
5. "confident" is a float


**Expected Results:**

The API returns the correct format data.

**Dependencies:**

Nothing


<hr/>

**Scenario TS-005:** Navigation Bar Routing Validation
**Feature/Module:** UI Navigation
**Priority:** Critical
**Preconditions:**

Website Server is running

**Test Steps:**

1. Launch the app
2. Click each navigation item
3. Confirm that the page changes appropriately

**Expected Results:**

Pages are switching when clicking at the navigation bar button

**Dependencies:**

Playwright is working as expected

<hr/>

**Scenario TS-006:** Bitcoin Dashboard - Refresh Data Button Validation
**Feature/Module:** Bitcoin Dashboard
**Priority:** High
**Preconditions:**

1. Website server is running
2. API endpoint /bitcoin is operational
3. Network connection is stable
4. The dashboard page is loaded and accessible

**Test Steps:**
1. Navigate to the Bitcoin Dashboard page
2. Note the initial data displayed (e.g., first row or timestamp)
3. Click the "Refresh Data" button
4. Wait for the page to fetch and display new data
5. Confirm that:
   * The button triggers a new call to /bitcoin
   * The UI updates to reflect refreshed data
   * The loading indicator (if any) appears and disappears as expected

**Expected Results:**

* The time of Bitcoin data is refreshed after clicking the button

* The API call to /bitcoin completes successfully

**Dependencies:**

1. The frontend button is correctly linked to the refresh function

2. /bitcoin API returns valid data

3. Page handles data update and rendering without errors

<hr/>


**Scenario TS-007:** Sentiment Analysis - Submit SentimentText  
**Feature/Module:** Sentiment Analysis Page  
**Priority:** High  
**Preconditions:**  
1. Website server is running  
2. Sentiment API is operational  

**Test Steps:**  
1. Navigate to the Sentiment Analysis page  
2. Type a custom sentence in the input box (e.g., "Bitcoin is a strong investment")  
3. Click the "Submit" button  
4. Wait for the result to appear below the input  
5. Check that the result includes sentiment label and score  

**Expected Results:**  
User sees the sentiment result ("positive", "neutral", or "negative") and the corresponding score dictionary  

**Dependencies:**  
1. Sentiment API is available  
2. Input box and submit button are connected to the API call  

<hr/>

**Scenario TS-008:** Sentiment Analysis - Next Post Button  
**Feature/Module:** Sentiment Analysis Page  
**Priority:** Medium  
**Preconditions:**  
1. Website server is running  
2. /reddit API is available and returning posts  
3. Page has already loaded at least one post  

**Test Steps:**  
1. Navigate to the Sentiment Analysis page  
2. Observe the currently displayed post  
3. Click the "Next Post" button  
4. Confirm that a new post appears  
5. Repeat to ensure multiple unique posts load  

**Expected Results:**  
Each click on "Next Post" loads a different Reddit post from the `/reddit` API  

**Dependencies:**  
1. Frontend correctly calls the `/reddit` endpoint  
2. The random post selector works correctly  

<hr/>

**Scenario TS-009:** API Documentation - Endpoint Execution Validation  
**Feature/Module:** API Documentation Page 
**Priority:** High  
**Preconditions:**  
1. The website server is running  
2. The API documentation page is accessible  
3. API server is operational, and all endpoints are reachable  

**Test Steps:**  
1. Navigate to the API documentation page  
2. For each available endpoint:  
   1. Expand the endpoint section by clicking the expander  
   2. If parameters are required, fill them with valid values  
   3. Click the "Execute" button  
   4. Wait for the response panel to show results  

3. Confirm that:  
   * The response panel displays a status code (e.g., 200)  
   * The response body is shown correctly  

**Expected Results:**  
All endpoints return a valid response and are executable through the documentation interface  

**Dependencies:**  
API endpoints return data as expected  

<hr/>

**Scenario TS-010:** Sentiment Analysis API - Score Accuracy  
**Feature/Module:** Sentiment Analysis  
**Priority:** Critical  

**Preconditions:**  
1. The API server is running  
2. nltk and vader_lexicon are downloaded and imported properly  

**Test Steps:**  
1. Send a GET request to `/sentiment?text=Bitcoin%20is%20increasing%20I'm%20very%20happy`  
   * Assert response status is 200  
   * Assert result is `"positive"`  
2. Send a GET request to `/sentiment?text=I%20hate%20bitcoin`  
   * Assert response status is 200  
   * Assert result is `"negative"`  
3. Send a GET request to `/sentiment?text=bitcorn`  
   * Assert response status is 200  
   * Assert result is `"neutral"`  

**Expected Results:**  
The API returns correct sentiment classification for well-known test inputs.  

**Dependencies:**  
Sentiment scoring by `SentimentIntensityAnalyzer` reflects expected results.


<hr/>


**Scenario TS-011:** Sentiment Analysis API - Missing or Invalid Input Handling  
**Feature/Module:** Sentiment Analysis  
**Priority:** High  

**Preconditions:**  
1. The API server is running  

**Test Steps:**  
1. Send a GET request to `/sentiment` without any query parameters  
   * Assert response status is 422  
   * Assert error message indicates missing `text` query parameter  
2. Send a GET request to `/sentiment?text=` (empty text)  
   * Assert response status is 200  
   * Assert result is `"neutral"`  
3. Send a GET request to `/sentiment?text=123456`  
   * Assert response status is 200  
   * Assert result is `"neutral"` or valid result for non-sentimental numeric input  

**Expected Results:**  
* The API provides appropriate error messages for missing inputs  
* Empty or numeric inputs are handled gracefully  

**Dependencies:**  
FastAPI query validation  

