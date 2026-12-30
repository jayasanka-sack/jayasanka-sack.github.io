---
title: "Don’t just sit there. Do something. The answers will follow."
description: "When I was in high school, my math teacher Mr. Packwood used to say, “If you’re stuck on a problem, don’t sit there and think about it…"
image: /assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/01.webp
---

This is a mantra that I follow religiously. Originally it was taken from one of my favorite books; The subtle art of not giving a f*ck.

> *When I was in high school, my math teacher Mr. Packwood used to say, “If you’re stuck on a problem, don’t sit there and think about it; just start working on it. Even if you don’t know what you’re doing, the simple act of working in it will eventually cause the right ideas to show up in your head”*

> *― Mark Manson,*The Subtle Art of Not Giving a F*ck: A Counterintuitive Approach to Living a Good Life

This is the 2nd week of [my GSoC Project](/thoughts/2020/get-set-ready-code/). I set up the module and DHIS2. Now what? so many questions spinning around my head. Where to start? What is a report definition? How to send the data to DHIS2? A data element in DHIS2? Dataset?

![](/assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/01.webp)

I had to start from somewhere; First I tried to add some data and manually to DHIS2 because I thought it would be somewhere good to start. I had to do a hell a lot of experiments and go through DHIS2 documentation to understand what is a Dataset, a Data Element, and how they work. It was more than meets the eye!

![](/assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/02.webp)

Things got easy after signing up for the [DHIS2’s community forum](https://community.dhis2.org/). I found some discussions on OpenMRS — DHIS2 integration which was a couple of years ago but they were so helpful for me to understand the common issues. There were some helpful resources too, which guided me to configure the module. After spending hours and hours on the module; finally, now I’m ready to post!

![](/assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/03.webp)

There was a button to post data to DHIS2. Click…..! Loading…..! POW! It crashed!!

![](/assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/04.webp)

Then I had to debug to identify the problem. The content-type was incompatible with DHIS2. I fixed it and tried to post data. Woah! It crashed again! This time it was due to an incompatibility with the response payload mappings. Also, I had to fix the UI too…

After fixing an error after an error; finally, I was able to reach the success screen!!

![](/assets/img/thoughts/dont-just-sit-there-do-something-the-answers-will-follow/05.webp)

I sent a Pull Request with the fixes for the above issues: <https://github.com/openmrs/openmrs-module-dhisreport/pull/69>

**More details on the issue:**

[DHIS2 Reporting module crashes when trying to post](https://talk.openmrs.org/t/dhis2-reporting-module-crashes-when-trying-to-post/28956)

**Tickets I worked on:**

[Fix errors which occur when trying to post data to DHIS2](https://issues.openmrs.org/browse/DRM-47)

[Change the content type of the postAdxReport payload](https://issues.openmrs.org/browse/DRM-48)

[Fix incompatibleJAXB mappings according to the response payload of DHIS2's dataValueSets API](https://issues.openmrs.org/browse/DRM-49)

[The report result page displays an error after posting data to DHIS2](https://issues.openmrs.org/browse/DRM-50)

## Let’s get connected

Follow/Connect with me anytime.

Github: <https://github.com/jayasanka-sack>  
Linkedin: [https://www.linkedin.com/in/jayasanka-sack](https://www.linkedin.com/in/jayasanka-sack/)  
Facebook: <https://www.facebook.com/jayasanka.sack>
