# Replit Web Application

Replit is a cloud-based development platform (software as a service) that allows users to write, run, and deploy code directly from the browser without needing local setup.

## Key Functionalities
    1. Create Projects (Repls)
    2. Code Editor
    3. Run Code
    4. Collaboration (Multiplayer)
    5. Package Management
    6. Deployment/Hosting


## Navigation Flow
1. Access Dashboard
    --> Login
    --> Redirect to home dashboard

2. Create New Repl
    --> Click “Create” button
    --> Select programming language
    --> Enter project name
    --> Click “Create Repl”

3. Code Editor
    --> Opens automatically after project creation
    --> Write/edit code in editor

4. Run Code
    --> Click “Run” button (top center)
    --> Output displayed in console panel

5. Collaborate
    --> Click “Invite” button
    --> Share link with others
    --> Work together in real-time

6. Deploy Project
    --> Click “Deploy” tab
    --> Configure settings
    --> Publish application



## Replit 3 functionalities, with 2 scenarios and their corresponding steps.

### Functionality 1: Create Project

#### Scenario 1: Successful Creation

Feature: Create Project

Scenario: User creates a new project
  Given: the user is logged in
  When: the user selects a programming language
  And: enters a project name
  And: clicks create
  Then: a new project should be created

#### Scenario 2: Missing name

Feature: Create Project

Scenario: Create project without name
  Given: the user is creating a project
  When: the user does not enter a project name
  And: clicks create
  Then: the system should prompt for a name

### Functionality 2: Run Code

#### Scenario 1: Run Valid Code

Feature: Run Code

Scenario: Execute valid code
  Given: the user has written valid code
  When: the user clicks run
  Then: the output should be displayed


#### Scenario 2: Run Invalid Code

Feature: Run Code

Scenario: Execute code with errors
  Given: the user has written invalid code
  When: the user clicks run
  Then: an error message should be displayed


### Functionality 3: Save Project

#### Scenario 1: Auto-save

Feature: Save Project

Scenario: Auto-save changes
  Given: the user is editing code
  When: changes are made
  Then: the project should be saved automatically


#### Scenario 2: Manual Save

Feature: Save Project

Scenario: Manual save
  Given: the user has unsaved changes
  When: the user clicks save
  Then: the project should be saved