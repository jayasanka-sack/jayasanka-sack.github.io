---
title: "E2E Automated Tests for the OpenMRS 3.0 RefApp"
description: "Google Summer of Code 2020 Project — Final Report"
---

## Google Summer of Code 2020 Project — Final Report

**Project Title:** E2E Automated Tests for the OpenMRS 3.0 RefApp  
**Primary mentor:** Kaweesi Joseph  
**Backup mentor:** Brandon Istenes  
**Student:** Jayasanka Weerasinghe  
**Project Link:** [GSoC 2021: E2E Automated Tests for the OpenMRS 3.0 RefApp](https://wiki.openmrs.org/display/projects/GSoC+2021%3A+E2E+Automated+Tests+for+the+OpenMRS+3.0+RefApp)

## Overview

As a result of the Microfrontend Team’s tireless efforts, OpenMRS will soon have its new edition “OpenMRS 3.0”. Most of the MFE applications have unit tests and integration tests. Those tests will take a small part of the application and assess that part in isolation. However, even the small parts of the application work fine, It does not guarantee that they will work together as a group. This is where the E2E tests (End-to-End Tests) additional test layer comes into play. The goal of the project is to set up E2E tests that automate realistic User Workflows to ensure that they work as they should.

## Objectives

1. Evidence that the squad/dev team regularly references the automated tests during PRs (i.e. they use them to catch if their PR will break something, and so they fix their code quickly rather than waiting for manual tests to catch something weeks or even months later)
2. Evidence that the squad/dev team regularly references the tests during releases every 1–4 weeks (e.g. “ok the tests are all green, we can release without doing painful manual QA) (though for 2. to be possible we need an actual production environment setup; discussion about that happening here: <https://talk.openmrs.org/t/creating-a-build-pipeline-for-openmrs-3-0/33719>
3. Business-type stakeholders (e.g. Grace, JJ, Dimitri, Eric) feel confident in releasing / they trust the tests
4. The [qaframework README](https://github.com/openmrs/openmrs-contrib-qaframework#readme) should have,

- Badges showing test statuses
- Clear instructions for local dev setup
- Explanation of the testing architecture

## Demo:

<div class="video"><iframe src="https://www.youtube.com/embed/q7LSqJl3VoI" title="YouTube video" frameborder="0" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

## Contributions

**Repository:**

[GitHub - openmrs/openmrs-contrib-qaframework](https://github.com/openmrs/openmrs-contrib-qaframework)

**Pull requests:**

[Pull requests · openmrs/openmrs-contrib-qaframework](https://github.com/openmrs/openmrs-contrib-qaframework/pulls?q=is%3Apr+author%3Ajayasanka-sack+is%3Aclosed)

**Issues:**

[Issue Navigator - OpenMRS Issues](https://issues.openmrs.org/browse/RATEST-195?jql=project%20%3D%20RATEST%20AND%20assignee%20in%20%28jayasanka%29%20ORDER%20BY%20priority%20DESC%2C%20updated%20DESC)

## Weekly Blog Posts

[A new adventure has just begun!](/thoughts/2021/a-new-adventure-has-just-begun/)

[My First E2E Test!](/thoughts/2021/my-first-e2e-test/)

[I presented at the DHIS2 Conference!](/thoughts/2021/i-presented-at-the-dhis2-conference/)

[Testing the registration flow of OpenMRS 3.x](/thoughts/2021/testing-the-registration-flow-of-openmrs-3-x/)

[Implementing E2E tests for the Login and Registration workflows of RefApp 3.x](/thoughts/2021/implementing-e2e-tests-for-the-login-and-registration-workflows-of-refapp-3-x/)

[We loved him a lot, but God loved him more](/thoughts/2021/we-loved-him-a-lot-but-god-loved-him-more/)

[It’s time to be isolated.](/thoughts/2021/its-time-to-be-isolated/)

[Finding The Crux Of The Matter](/thoughts/2021/finding-the-crux-of-the-matter/)

[One more week to go](/thoughts/2021/one-more-week-to-go/)

## Resources

- [OpenMRS contrib-qaframework repo](https://github.com/openmrs/openmrs-contrib-qaframework)
- [QA Dashboard: Project Status](https://github.com/openmrs/openmrs-contrib-qaframework#qa-dashboard-project-status)
- [3.0 RefApp Workflow Cases](https://docs.google.com/document/d/1fvq0DH3NJSCxThe1jYlv3TqbvgW7OO3QswYQcocbHiM/edit#heading=h.i9zfve3hphd6)
- [Demo video](https://youtu.be/q7LSqJl3VoI)
- [Developer Documentation](https://github.com/openmrs/openmrs-contrib-qaframework#refapp-3x--e2e-tests)
- [Detailed background about OpenMRS 3.0](https://wiki.openmrs.org/display/projects/OpenMRS+3.0%3A+A+Frontend+Framework+that+enables+collaboration+and+better+User+Experience)
- [Cypress demo examples from other projects in the OMRS community](https://wiki.openmrs.org/display/docs/Cypress+Demo)
- [“Testing Strategies” section of Cypress Docs on network requests](https://docs.cypress.io/guides/guides/network-requests#Testing-Strategies)

## Summary

Here’s a summary of what I have done during the project:

- Initiating a cypress project with cucumber
- Write E2E tests for the following workflows,   - Login   - Search and Registration   - User settings   - Clinical visit   - Create GitHub workflows for the tests
- Update the dashboard with workflow badges
- Identify and report bugs of the RefApp 3.x frontend
- Create the developer documentation
- Conducted research on creating a dockerized environment to run the tests in GitHub Actions.

## Future Work

1. **Create a GitHub workflow to run RefApp 3.x E2E rests in a dockerized environment**   We need to make the tests repeatable despite data mutations. Ideally, the tests would run against a dockerized server and dockerized database where the data is in the image/container itself, such that any changes are lost each time a new container is spun up. [Read More.](https://issues.openmrs.org/browse/RATEST-169)
2. **Implement the rest of the workflows listed** [**here**](https://docs.google.com/document/d/1fvq0DH3NJSCxThe1jYlv3TqbvgW7OO3QswYQcocbHiM/edit#)**.**
3. **Enhance the developer experience in creating new workflows.**    The current setup takes a lot of time to run tests because cypress clears the cache and it needs to download the resources (~30MB) every time it runs a test. The loading time can be decreased by either finding a way to cache the files or running the test instance locally.

## Final Words

This is my second time being chosen for Google Summer of Code. While working on my project, I was able to unofficially mentor two other GSoC projects at OpenMRS. Working at OpenMRS was always been a pleasure for me. Not only have my programming skills improved but so have my soft skills, such as communication and presentation.

I’d like to thank my primary mentor, [Kawesi Joseph](https://talk.openmrs.org/u/k.joseph/summary), who passed away from us during the project. He was always a pleasant person and an excellent mentor to me. I am also grateful to [Brandon Istenes](https://talk.openmrs.org/u/bistenes/summary), my secondary mentor, who assisted me greatly in completing this project successfully. I am also grateful to [Grace Potma](https://www.linkedin.com/in/gracepotma/), [Ian Bacher,](https://www.linkedin.com/in/ian-bacher-933598176/) [Daud Kakumirizi](https://talk.openmrs.org/u/kdaud), and [Sharif Magembe](https://talk.openmrs.org/u/sharif) for their assistance throughout the project. I’d also like to thank [Herbert Yiga](https://talk.openmrs.org/u/herbert24/summary) for always encouraging us to post our updates on time. A special thanks to [Akshika Wijesundara](https://www.linkedin.com/in/akshika/) for introducing me to OpenMRS. Finally, I’d like to express my gratitude to Google and OpenMRS for providing me with this fantastic opportunity!
