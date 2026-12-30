---
title: "Implementing E2E tests for the Login and Registration workflows of RefApp 3.x"
description: "After going through a lot of trials and errors, I was able to complete writing E2E tests for the login, patient search and patient registration workflows."
image: /assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/03.webp
---

After going through a lot of trials and errors, I was able to complete writing E2E tests for the login, patient search and patient registration workflows. The goal of the task was to give users confidence that the Login, Search & Registration workflows of the RefApp 3.x are working as expected. This is a quick update on what I discovered while working on this task.

Here’s the updated feature file of the login flow. I was trying to make it much readable as possible.

```gherkin
Feature: User Login

  Scenario Outline: User login to the dashboard
    Given user arrives at the login page
    When the user logs in with "<username>" and "<password>" to the "<location>"
    Then the user should be "<ability>" to login

    Examples:
      | username   | password   | location          | ability |
      | admin      | Admin123   | Registration Desk | able    |
      | wrong user | Admin123   | Registration Desk | unable  |
      | admin      | wrong pass | Registration Desk | unable  |
```

Here’s a demo of the test.

![](/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/01.gif)

This is the PR:

[MF-532: Implement an E2E test for the login flow of refapp-3.x by jayasanka-sack · Pull Request #39…](https://github.com/openmrs/openmrs-contrib-qaframework/pull/39)

The next step was to implement the registration flow.

Here’s the feature file:

```gherkin

Feature: Search & Registration

  Background:
    Given the user login to the Registration Desk

  Scenario Outline: Search for a patient
    When the user search for "<patientName>"
    Then the result should be "<result>"

    Examples:
      | patientName | result           |
      | Kevin Jones | Found 1 patient  |
      | 100MQ       | No results found |

  Scenario Outline: Register a patient
    When the user clicks on the add patient icon
    And the user enters "<validity>" details for Andria Faiza
    And the user clicks on the create patient button
    Then the patient registration should be "<status>"
    Examples:
      | validity   | status       |
      | right      | successful   |
      | wrong      | unsuccessful |
      | incomplete | inactive     |
```

Here’s a demo:

![](/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/02.gif)

This is the PR, which is still in WIP state. The login flow PR should be merged before this PR.

[RATEST-166: Implement E2E test for RefApp 3.x Registration Workflow by jayasanka-sack · Pull…](https://github.com/openmrs/openmrs-contrib-qaframework/pull/47)

Also, I have implemented Github action for each workflow. The status would be reflected on the readme file as a badge.

Example:

![](/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/03.webp)

[https://github.com/openmrs/openmrs-contrib-qaframework/runs/3048723547?check_suite_focus=true](https://github.com/openmrs/openmrs-contrib-qaframework/runs/3048723547?check_suite_focus=true)

### **What I discovered?**

When I’m implementing the tests for the above workflows, I discovered the following issues:

1. **Issues in the registration page**
When clicking on the “Create Patient” button,
*If the user hasn’t selected a gender:*
The page neither shows any validation errors nor create a patient. It remains silent.
*If the details are correct:*
A popup message is displayed, and the patient is being created on the backend. But the page doesn’t redirect anywhere else. When the user tries to navigate to another page, it displays a confirmation message as follows:

![](/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/04.webp)

The country has auto-filled with “Uganda” and needs to clear it every time if the patient’s country is different. However, it’s not a problem if the default country is configurable.

2. **Different versions**
The UI is not identical when running it using `npx openmrs develop` (within the `openmrs-esm-template-app` repo) and directly visiting the [demo server.](https://openmrs-spa.org/openmrs/spa)

<figure>
  <img src="/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/05.webp" alt="The homepage of the deployed instance">
  <figcaption>The homepage of the deployed instance</figcaption>
</figure>

<figure>
  <img src="/assets/img/thoughts/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/06.webp" alt="The homepage of the local instance">
  <figcaption>The homepage of the local instance</figcaption>
</figure>

3. Long page loading time
Sometimes it takes a long time to load pages. Also, it pretended to be loaded in some cases while loading components slowly. Therefore, I had to increase the maximum waiting time to 40 seconds in cypress to avoid getting the tests failed.
Tested on:
*Browsers: Chrome and Safari
Devices: Macbook Pro M1 16GB, Macbook Pro 2015 8GB
Connection: ~10Mbps*

**Other issues/doubts**

The following are some other issues or doubts I’m having,

1. **Creating an unidentified patient**
On ticket [RATEST-150](https://issues.openmrs.org/browse/RATEST-150) , it instructs to create an Unidentified patient with only a gender. But the UI doesn’t allow to do it. I have raised this question on the ticket.
2. **Searching a patient**
It’s impossible to achieve the given instruction on searching a patient. Especially for searching for a non-existing user “Andria Faiza”. The next scenario creates a patient with the same name. Therefore, the test will fail when running it for the second time, because “Andria Faiza” now exists on the database.
Since the server is deployed on the cloud and the state of the data in the server is unpredictable, searching for an existing user also might fail because anyone can edit the data on the test server.
3. **When to use scenarios and scenario outlines**
I have seen that we have used scenario outlines in most of the places. I’m not clear when to use scenarios and scenario outlines. It would be appreciated if someone could share an online resource to read some more.
