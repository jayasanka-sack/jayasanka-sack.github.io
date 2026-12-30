---
title: "Redesigning Entgra DeviceMgt UI"
description: "The Entgra IoT server has fascinating MDM functionality. The previous MDM (known as DeviceMgt) UI was kind of old and the company decided to rewrite the UI using ReactJS to make…"
image: /assets/img/thoughts/redesigning-entgra-devicemgt-ui/01.webp
---

The Entgra IoT server has fascinating MDM functionality. The previous MDM (known as DeviceMgt) UI was kind of old and the company decided to rewrite the UI using ReactJS to make it well optimized and highly configurable. I was so fortunate to be a part of that team.

I implemented the following,

- Initiate the new react application
- Develop login functionality
- Configure CSS modules
- Migrate the Antd version from v3 to v4
- Create navigation
- Create the location history view
- Create the manage certificates view
- Create the single device view
- Redesigned the operation option
- Create the page headers
- Add filtering options

I used [Sketch](https://www.sketch.com/) software to design mockups. As an example, this is the mockup I designed for the single device view using Sketch.

<figure>
  <img src="/assets/img/thoughts/redesigning-entgra-devicemgt-ui/01.webp" alt="Mockup design of the single device view of Entgra DeviceMgt UI">
  <figcaption>Mockup design of the single device view of Entgra DeviceMgt UI</figcaption>
</figure>

The same view after developing using react. (Some parts were changed after reviews from the team)

<figure>
  <img src="/assets/img/thoughts/redesigning-entgra-devicemgt-ui/02.webp" alt="A screenshot of the single device view of Entgra DeviceMgt UI">
  <figcaption>A screenshot of the single device view of Entgra DeviceMgt UI</figcaption>
</figure>

The new UI changed as a proprietary plugin in the middle of the project. Only some parts of the work are available publicly.
[https://gitlab.com/entgra/carbon-device-mgt/-/merge_requests?scope=all&utf8=%E2%9C%93&state=merged&author_username=jayasanka-sack&search=devicemgt](https://gitlab.com/entgra/carbon-device-mgt/-/merge_requests?scope=all&utf8=%E2%9C%93&state=merged&author_username=jayasanka-sack&search=devicemgt)
