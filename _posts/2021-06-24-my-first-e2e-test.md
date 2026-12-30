---
title: "My First E2E Test!"
description: "Google Summer of Code: 2nd Week"
image: /assets/img/thoughts/my-first-e2e-test/01.webp
---

## Google Summer of Code: 2nd Week

![](/assets/img/thoughts/my-first-e2e-test/01.webp)

My this year’s GSoC journey is in its second week. The key objective of this week was on setting up an E2E test with cypress and cucumber for the refapp-3.x. The refapp-3.x didn’t have any E2E test before, so that was a bit challenging. So I decided to start with a small one; a workflow to check the login feature.

All the QA tests OpenMRS has been moved to a single repo named openmrs-qa-framework. You could find it [here](https://github.com/openmrs/openmrs-contrib-qaframework/). QAFramework is an OpenMRS’ behaviour-driven development (BDD) quality assurance framework.

Luckily the cypress and cucumber were already set up with the project. If you are interested in setting it up here’s a good tutorial: [Using Cypress with Cucumber to test your app as if you were a user](https://levelup.gitconnected.com/using-cypress-with-cucumber-to-test-your-app-as-if-you-were-a-user-15288900a1a6)

Let me explain what I did. First of all, I created a feature file. A Feature File is a point of entry into the Cucumber tests. This is the file in which you will describe your tests in Descriptive language.

```gherkin
Feature: User Login

  Scenario Outline: User login to the dashboard
    Given user arrives at the login page
    When the user logs in with "<username>" and "<password>"
    And the user selects location "<location>"
    Then the user should arrive at the home page

    Examples:
      | username  | password  | location          |
      | admin     | Admin123  | Registration Desk |
      
```

The next step was to implement the steps with cypress. Here the base URL is loaded from a registered task at cypress to read properties from property files. The idea is to have a property file to hold whatever properties we needed. Since we are testing multiple Ref Apps, multiple property files will be there.

```javascript
import {Given} from 'cypress-cucumber-preprocessor/steps';

Given('user arrives at the login page', () => {
    cy.task('getProperty', 'webapp.url').then(baseUrl => {
      cy.visit(`${baseUrl}/login`);
    });
})

When('the user logs in with {string} and {string}', (username, password) => {
    cy.get('#username').type(username);
    cy.contains('Continue').click();
    cy.get('#password').type(password);
    cy.contains('Log in').click();
  })

When('the user selects location {string}', (location) => {
    cy.contains(location).click();
    cy.get('button[type="submit"]').click();
})

Then('the user should arrive at the home page', () => {
    cy.url().should('include', '/home');
});
```

After running it using the cypress runner, it will run the steps for us. Here’s the output.

![](/assets/img/thoughts/my-first-e2e-test/02.gif)

I sent a PR with the changes, have a look:

[MF-532: Implement an E2E test for the login flow of refapp-3.x by jayasanka-sack · Pull Request #39…](https://github.com/openmrs/openmrs-contrib-qaframework/pull/39)

Moreover, I joined both the OpenMRS QA team and the Microfrontend squad and presented my work as well. Next week, I’m planning to write a test for the registration workflow. Thanks, Google and OpenMRS for this wonderful opportunity!

## Let’s get connected

Follow/connect with me anytime.

Github: [https://github.com/jayasanka-sack](https://github.com/jayasanka-sack)
Linkedin: [https://www.linkedin.com/in/jayasanka-sack](https://www.linkedin.com/in/jayasanka-sack/)
Facebook: [https://www.facebook.com/jayasanka.sack](https://www.facebook.com/jayasanka.sack)

*The drawing is inspired by RedBull. :D*
