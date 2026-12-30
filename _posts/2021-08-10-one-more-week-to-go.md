---
title: "One more week to go"
description: "My Google Summer of Code Journey — Week 9"
---

## My Google Summer of Code Journey — Week 9

My GSoC project is in its ninth week. The main focus of this week was to get the mutation issue fixed. More details on this task can be found in my previous week’s update. After further investigation, I discovered that the webservices.rest module is not starting up with the server. Therefore the proxy isn’t working on top of it. However, I couldn’t find a way to resolve it and it was like like going down the rabbit hole in Alice in Wonderland. Therefore Brandon and I discussed postponing it for while since we have a limited timeframe.

The next task was to work on implementing the user settings workflow. This is the feature file.

```gherkin
Feature: User Settings

  Background:
    Given the user is logged in
    And the user arrives on a patient’s chart

  @patient-involved
  @locale
  Scenario: The user should be able to change the locale
    When the user navigate back to home by clicking Home breadcrumb
    And the user can change the locale to Spanish
    Then the text should change into spanish

  @patient-involved
  Scenario: The user should be able to change the location
    When the user clicks on the users icon
    Then the current location should be there
    When the user change the location to "Pharmacy"
    Then the user should be on the patient’s chart
    And the current location should be "Pharmacy"

  @logout
  Scenario: The user should be able to log out and find themselves back on the login
    When the user clicks on the users icon
    When the user clicks on logout
    Then the user should be on the login page
```

There was a challenge when implementing the locale scenario. The locale is saved in the database and it affects other tests. We query the elements as to how a user sees them by using labels and texts on the page. So the other tests fail when the locale is changed. I solved it by using the `After` hook of cypress. Also, I used the `Before` hook to create a test patient that gets deleted after running a test.

I had another issue with caching. Cypress says that it cache files, but it doesn’t seem to work with the 3.x frontend. It consumes more than 30MBs to load each time. It takes a very long time and data to run tests because I’m having an average of 1–2 Mbps unstable internet connection. I’m trying to find a way to figure out a way to get it fixed.
