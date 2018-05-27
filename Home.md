Welcome to the web-test wiki!

***
**# SOURCE**
# **Project features 5 classes, namely:**
## 1. PageSetup.Java - Covers up all the testcases for different browser the web application needs to be tested on.
## 2. PageObjects -
###    * BasePageObjects.java - Contains all the page objects, locators for the components that are required while testing the website functionality.
## 3.InputGenerator -
###    * RandomInput.java - Class for generating random input data for user's personal information, complying to the standard i.e email ID is generated in format "xxxxxx@xxx.xxx" .
## 4. Actions - 
###    * Login.java - Performs the action of Logging in by getting user's credentials.
###    * Logout.java - Performs the actions of Logging out when the user is already logged in.

# **POM.xml**
## * A MAVEN dependency file, containing the configuration details for the project.

# **TESTNG.xml**
## * The testsuite reprsentation in testng, encompasses the details like URL and browsername for running the test.


# **DIRECTORIES**
# **Resources:**
## Contains the webdriver executables for Chrome, Edge and InternetExplorer browsers

# **Input:** 
## * Contains the Excel files for the input generated using InputGenerator class
## * The files are separated by names, to make sure there will be no ambiguity while running same tests for generated users.

# **Screenshots**
## * Contains the screenshots of web application when a testcase fails.

# **TestOutput**
* Contains the human readable report generated (using TestNG) after test execution.
