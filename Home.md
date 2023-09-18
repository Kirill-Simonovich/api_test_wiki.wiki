# 1. Introduction

**What is Postman?**

Postman is a popular API development and testing tool that simplifies the process of creating, managing, and running API tests. It offers a user-friendly interface for sending HTTP requests to APIs and validating their responses.

**Why use Postman for API testing?**

- User-friendly GUI for creating and managing tests.
- Supports various request types (GET, POST, PUT, DELETE, etc.).
- Enables scripting for complex tests and data manipulation.
- Offers automated testing and monitoring capabilities.
- Collaborative features for team-based testing.

# 2. Prerequisites

**Install Postman**

1. Download and install Postman from the official website [Postman Downloads](https://www.postman.com/downloads/).
2. Create a Postman account if needed.

**Have access to the API you want to test**

Ensure you have the following information:

- API's base URL.
- Authentication details.
- Any required endpoints.

# 3. Creating a Postman Environment

**What is an environment in Postman?**

An environment in Postman allows you to define variables that can be reused across multiple requests. This helps streamline your testing process and makes it easier to manage different environments (e.g., development, production).

**How to create a new environment**

1. Click on the "Manage Environments" icon in the top-right corner.
2. Click "Add Environment."
3. Provide a name for the environment and define variables as needed.

# 4. Creating Postman Collections

**What is a collection in Postman?**

A collection is a group of related API requests. It helps you organize and execute multiple requests as a single unit.

**How to create a new collection**

1. Click on the "Collections" tab in the left sidebar.
2. Click "New Collection."
3. Provide a name and description for the collection.
4. Choose an environment for the collection.

**Import the Swagger Specification into Postman**

1. Export the Swagger specification in JSON or YAML format.
2. Open Postman and go to the "Collections" tab in the left sidebar.
3. Click the "Import" button to open the import dialog.
4. Select the "Import From Link" option if your Swagger file is hosted online. If it's a local file, choose "Import From File."
5. Provide the URL or upload the file, and Postman will import the Swagger specification.

# 5. Creating Postman Folder

**What is a folder in Postman?**

In Postman, a folder is a way to organize and group your API requests and collections. Folders help you structure your workspace and make it easier to manage and execute related requests together. They are particularly useful when you have a large number of requests or when you want to group requests by functionality or purpose.

**How to create a new folder**

1. Inside the collection, click on the "New Folder" button. Give the folder a name that reflects its purpose or the type of requests it will contain.
2. Drag and drop existing requests from the collection or other folders into the new folder. You can also create new requests directly within the folder by clicking the "New Request" button and choosing to add it to the folder.
3. You can rearrange the order of requests within the folder by dragging them. You can set up pre-request scripts, test scripts, and variables specific to the folder, which can be helpful for managing the requests inside it.
4. Ensure you save your changes, and you can now use the folder to manage and run related requests as a group.

# 6. Creating API Requests

**What are API requests?**

API requests are HTTP methods (e.g., GET, POST) used to interact with APIs. You can create requests for various purposes, such as retrieving data, updating resources, or sending data to the server.

**How to create a new request**

1. Click on the collection where you want to add a request.
2. Click "Add Request."
3. Provide a name for the request.
4. Configure the request's URL, HTTP method, headers, and body as needed.

# 7. Writing Test Scripts

**Why write test scripts?**

Test scripts in Postman allow you to automate the validation of API responses. You can write JavaScript-based scripts to check status codes, response data, and more.

**How to write JavaScript-based tests in Postman**

1. Go to the request you want to add tests to.
2. Click the "Tests" tab.
3. Write test scripts using JavaScript, e.g.:

```javascript
// Check if the response status code is 200
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
// Check if the response contains specific data
pm.test("Response body contains 'success'", function () {
    pm.expect(pm.response.text()).to.include("success");
});
```
4. Use Postbot for generate test, e.g.:
![xxx](https://voyager.postman.com/gif/ai-api-testing-postbot-postman.gif)
**Postman test types**

- Major Positive Tests (Passing Successful Default Scenario)
- Extended positive testing with additional parameters
- Negative testing with valid inputs
- Negative testing with invalid inputs
- Destructive Testing
- Security, authorization and accessibility tests


# 8. Testing Principle in Postman with Request Dependency

1. **Sequential Execution:** Arrange your requests in folders so that creation requests come before verification requests. This ensures that data is created before it is checked.

2. **Data Flow:** Use Postman's folder structure to control the flow of data. Create data in one set of requests within a folder, and then verify or check that data in subsequent requests within the same or different folder.

By organizing your requests in this manner, you ensure that data is created first and then validated, helping you perform effective end-to-end testing in Postman.

# 9. Execution order of scripts

**Why use execution order of scripts?**
In Postman, the execution order of scripts is crucial for controlling when and how scripts run in relation to API requests. Understanding the execution order is essential for correctly setting up and managing pre-request scripts, test scripts, and other scripts associated with your requests. The execution order in Postman follows a specific sequence:

1. **Pre-request Scripts:** Pre-request scripts are executed before the associated request is sent to the API server. These scripts are often used to set up variables, headers, or other data needed for the request. Pre-request scripts are useful for dynamic data generation.
2. **Request Sending:** After the pre-request script execution, the actual request is sent to the API server.
3. **Tests:** After receiving a response from the server, Postman executes the test scripts associated with the request. Test scripts are used to validate the response data and perform various checks. The order of execution for multiple test scripts within a request is sequential, from top to bottom.

It's important to note that the execution order applies to each individual request in a collection, folder, or environment, and it can be influenced by various factors, such as the presence of collection-level or folder-level scripts, as well as global variables and environment variables.

**How to create an execution order in Postman:**
1. To create a *pre-request script* for a request, follow these steps:
- In the request tab, click on the "Pre-request Script" tab.
- Write your pre-request script using JavaScript.
- Save the changes.
2. To create *test scripts* for a request, follow these steps:
- In the request tab, click on the "Tests" tab.
- Write your test scripts using JavaScript. You can validate the response, extract data, and perform various checks.
- Save the changes.
3. If you have multiple requests within a collection or folder, Postman executes them in the order they appear, from top to bottom. This order can be adjusted by simply dragging and dropping requests to rearrange them.
4. *Collections and folders* can also have pre-request scripts and test scripts. These scripts apply to all the requests within the collection or folder and are executed in the specified order:
- Collection-level scripts are found in the "Pre-request Script" and "Tests" tabs at the collection level.
- Folder-level scripts are found in the "Pre-request Script" and "Tests" tabs when you select a folder.

# 10. Using Variables

**What are variables in Postman?**
Variables in Postman allow you to store and reuse data dynamically. They can be used for various purposes, such as storing tokens, generating random data, or passing values between requests.

**How to use variables:**
- Access environment variables using `pm.environment.get("variable_name")`.
- In your requests or scripts, reference variables using double curly braces, e.g., `{{variable_name}}`.
- Set variables using `pm.environment.set("variable_name", "value")` and `pm.globals.set("variable_name", "value")`.

**Dynamic data generation using variables:**
Use variables for dynamic data in requests, such as authentication tokens or timestamps.

# 11. Postman Console

Using the Postman Console can greatly assist in debugging your API requests and ensuring that they work as expected. It's a valuable tool for inspecting request and response details, as well as for tracking the execution of scripts in your requests.

![gif](https://global.discourse-cdn.com/getpostman/original/3X/2/a/2aa7ac2479370ce4e197d253a2b66501b3069f27.gif)

# 12. Running Tests in Postman

1. Click the "Send" button in the request.
2. The "Tests" tab will display the results.

**Viewing Test Results**

- Test results are displayed as pass or fail.
- Detailed information on test execution is provided.

**Interpreting Test Results**

- Green checkmarks indicate passed tests.
- Red icons indicate failed tests.
- Expand test results to view error messages.

# 13. Running Collections and Monitors

**How to run collections:**
1. Click the collection you want to run.
2. Click the "Run" button.
3. Select the environment to use.
4. Postman will execute all requests in the collection.

**Using Postman Monitors for automated testing:**
- Postman Monitors allow you to schedule and automate collections' execution.
- Create a Postman Monitor from a collection and set a schedule.

# 14. Managing and Sharing Collections

**Exporting and importing collections:**
- Export collections as JSON files.
- Import collections by uploading JSON files.
- Share exported collection files with team members.

**Sharing collections with team members:**
- Collaborate with team members by sharing collections using Postman workspaces.
- Collaborators can view, edit, and work together on collections.

# 15. Newman-reporter-testrail

**1. Install newman-reporter-testrail:**

To use the newman-reporter-testrail reporter with Newman in a Docker container, you'll need to create a Docker image that includes both Newman and the newman-reporter-testrail package. Here are the steps to do that:
```Dockerfile
FROM postman/newman:5-alpine

RUN npm install -g newman-reporter-testrail
```

**2. Build the Docker Image:**
Open a terminal and navigate to the directory containing the Dockerfile. Run the following command to build the Docker image:

```bash
docker build -t newman-testrail .
```
Replace newman-testrail with your preferred image name if desired.

**3. Create a Docker Compose File:**
Create a docker-compose.yml file in your project directory. This file will define the services and containers needed for your testing environment.

```yaml
version: '3'
services:
  newman:
    image: newman-testrail:latest
    volumes:
      - ./path/to/your/tests:/etc/newman
    environment:
      - NEWMAN_REPORTER_TESTRAIL_DOMAIN=your_testrail_domain
      - NEWMAN_REPORTER_TESTRAIL_EMAIL=your_email
      - NEWMAN_REPORTER_TESTRAIL_PASSWORD=your_api_key
      - NEWMAN_REPORTER_TESTRAIL_SUITE=your_suite_id
      - NEWMAN_REPORTER_TESTRAIL_PROJECT=your_project_id
    command: >
      run "/etc/newman/your_collection.json"  \
        --environment "/etc/newman/your_collection_environment.json" \
        --reporters cli,junit,testrail \
        --reporter-junit-export="/etc/newman/reports/your_collection_newman_report.xml" \
        --color on

  # Add other services or containers as needed
```
Replace the placeholders with your specific values:

- *./path/to/your/tests* should be replaced with the path to your Postman collection and other necessary files.
- Update the **NEWMAN_REPORTER_TESTRAIL_...** environment variables with your TestRail configuration details.

**4. Define Other Services (Optional):**
You can add other services or containers to the docker-compose.yml file if your testing environment requires additional components, such as a database or a web server.

**5. Run Docker Compose:**
In your terminal, navigate to the directory containing the docker-compose.yml file and run the following command:
```bash
docker-compose up
```
This command will start the services defined in the Docker Compose file, including the Newman container, which will execute your Postman tests and report the results to TestRail.

**6. View Test Results:**
After the tests are completed, you can view the test results in TestRail by logging in to your TestRail instance.

Using Docker Compose allows you to define and manage your testing environment with ease. Ensure that your TestRail credentials and sensitive information are handled securely in your environment variables or using other secure methods.

# 16. Bash Script for API Tests Execution

**Why do you need a Bash script to run API tests?** This Bash script is designed to automate the execution of API tests. It leverages Docker and Newman to streamline the testing process.

**Overview of Script Steps**

**1. Variable Initialization:** Initialize the necessary environment variables for the script's execution.

**2. Resource Preparation**, e.g.:
- Copy required configuration files for the API tests.
- Set up the database by initializing and configuring PostgreSQL.

**3. Service Preparation**: Launch and prepare the your-service and mockServer using Docker containers.

**4. API Tests Execution**:
- Run Newman within a Docker container to execute the API tests.
- Display test results and indicate success or failure based on the exit code.

**Important Notes**
- Ensure you have the required permissions and configurations set up for TestRail and other systems integrated with this script.
- Customize the script based on your specific API testing needs and environment configuration.
This script automates the process of running API tests, making it easier to maintain and execute them within a controlled Dockerized environment.

# 17. MockServer
MockServer is a tool for mocking external services, allowing you to simulate their behavior during development and testing. Here are short instructions on how to use MockServer:

**1. Add to Docker Compose file:**
```yaml
  mockServer:
    image: mockserver/mockserver:mockserver-snapshot
    container_name: mockServer
    ports:
      - 1080:1080
    working_dir: /config
    environment:
      MOCKSERVER_WATCH_INITIALIZATION_JSON: "true"
      MOCKSERVER_PROPERTY_FILE: "mockserver.properties"
      MOCKSERVER_INITIALIZATION_JSON_PATH: "mockserver.initialization.json"
    volumes:
      - "./resources/mockserver/:/config/"
```
**2. Create Mock Expectations:**
Define the behavior you want to mock by creating expectation configurations. You can use MockServer's API, JSON files, or YAML files to specify request patterns and responses.

Here's an example JSON configuration for a simple expectation:
```json
{
  "httpRequest": {
    "method": "GET",
    "path": "/api/resource"
  },
  "httpResponse": {
    "statusCode": 200,
    "body": "Hello, MockServer!"
  }
}
```

You can apply this expectation by sending a GET request to /api/resource on MockServer.

**3. Submit Requests:**

Send HTTP requests to MockServer as if it were the real external service you are mocking. Use tools like cURL, Postman, or your application to make requests to MockServer.

**4. Verify Responses:**

MockServer will respond based on your defined expectations. Ensure that the responses match the behavior you expect.

**5. Inspect Requests and Responses:**

MockServer provides logs and an admin interface where you can inspect incoming requests and outgoing responses. The admin interface typically runs on port 1080 by default.

Access the admin interface in your web browser to view request logs and responses:
```bash
http://localhost:1080/mockserver/status
```
Setting up MockServer with Docker Compose allows you to easily mock external services for testing and development purposes. You can configure MockServer to simulate various scenarios and responses to thoroughly test your applications.

# 18. Best Practices for Unifying Postman Tests

1. **Use Descriptive Collection and Folder Names:**
   - Name your collections and folders to reflect the main functionality or scenario you are testing.
   - Add descriptions to collections and folders to help other developers understand the purpose and context of the tests.

2. **Standardize Variable Names:**
   - Use clear variable names that describe their purpose. For example, use "UserId" instead of "Var1."
   - Document variables and their values.

3. **Utilize Environments:**
   - Create environments for different scenarios or environments (e.g., testing, development, production).
   - Use environment variables to store parameters such as URLs, tokens, and access keys.

4. **Organize Your Requests:**
   - Organize requests into logical folders and groups.
   - Use comments to describe the purpose and expected results of requests.

5. **Implement Assertions:**
   - Add assertions to your requests to automatically verify expected outcomes.
   - Use descriptive error messages in your assertions.

6. **Document Test Scenarios:**
   - Create documentation for your collection, describing test scenarios, parameters, and expected results.
   - Use comments to explain complex or critical parts of your tests.

7. **Automate Your Tests:**
   - Use Postman's automation features, such as monitoring and CI/CD integrations, to regularly run and track your tests.

8. **Follow the "DRY" Principle (Don't Repeat Yourself):**
   - Avoid duplicating code in your tests. Create functions and scenarios that can be reused.

9. **Regular Test Maintenance:**
   - Periodically review and update your tests when there are changes in the application or API.

10. **Collaborate and Document:**
    - Collaborate with other team members and document the logic and functionality of your tests to ensure understanding.

11. **Write Similar Tests:**
    - Consider writing tests that cover similar scenarios or endpoints to build a cohesive understanding of your entire Postman test framework. This can help in maintaining consistency and comprehensibility across your test suite.

Following these guidelines will help structure and maintain your automated tests in Postman, making them more organized and easier to manage, ultimately simplifying the testing of your application or API.

