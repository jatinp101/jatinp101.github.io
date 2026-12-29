---
layout: project
type: project
image: images/internaloha-fall-2021.png
title: "InternAloha 2.0: Revamping Scrapers"
permalink: projects/internaloha-2-0
# All dates must be YYYY-MM-DD format!
date: 2021-12-16
labels:
  - UH Manoa
  - Software Engineering
  - Education
short_title: InternAloha 2.0
thumb: /images/thumbs/internaloha.jpg
summary: Rewrote internship scrapers from JavaScript to TypeScript, cutting code by up to 50% and making them faster. EE 496 project with Dr Philip Johnson and Dr Carleton Moore.
---

## What is InternAloha?

InternAloha is a service that scrapes internships from different job sites and outputs listings in a JSON file. This information is then taken and imported into the RadGrad site where it is shown on the RadGrad Internship Explorer page. On that RadGrad Internship Explorer page the Internships are then filtered by students' interests and skills they have. This was all implemented in JavaScript and Puppeteer.

<img class="ui centered large image" src="../images/internshipListingInternAloha.png">

# Why did we want to update InternAloha? 

We wanted to update InternAloha to make improvements to make the code more developer friendly, improve the speed of the scrapers, and remove code that did not make sense. To do this we changed the implementation from JavaScript to TypeScript. This is to make the code more typed. We also used a parent class to handle code that was used amongst different files. We even made an object for Listing and handling a bunch of Listings. The Listing object has fields related to the internships. And the Listings object holds an array of the object Listing and has functions such as checking for the length and writing the Listings to JSON. 

<img class="ui centered large image" src="../images/InternAloha-Listings.png">

<img class="ui centered large image" src="../images/InternAloha-Listing.png">

# Ethics

The legal issues that concerned InternAloha had to do with whether we could scrape certain sites. While researching we found that as long as the information we found was public we had the right to scrape it under "fair use" laws. We also had to stop development on sites that require logins, as the internship listings are not public.  We also had to make sure we were not violating "Trespass to Chattels" law by moderating our activity on the sites to avoid causing a denial of service attack on a site.

# Results and Conclusion

By making these changes we were able to shorten the code by up to 50% and increase the speed of the scrapers. We were also able to get the scrapers to run on production and we are able to use the listings on the RadGrad Internship explorer page. In this project I learned how to work effectively in a team, time management in handling research with my classes, and how scrapers work and how to implement them. In the future we would like to implement more scrapers, have an option to scrape internships in different countries, contact sites where we are in a legal grey area to scrape, and later have scraping data sent automatically to the RadGrad servers. 

<img class="ui centered large image" src="../images/InternAloha-production-run.png">

Link to essay: <a href="https://csdl.ics.hawaii.edu/techreports/2021/21-03/21-03.pdf">'InternAloha: Revamping Scrapers'</a> 

### Youtube video on InternAloha 2.0:

<iframe title="InternAloha 2.0 video" loading="lazy" allowfullscreen width="420" height="345" src="https://www.youtube.com/embed/U2Rmrr2908M"></iframe>

### Poster on InternAloha 2.0:

<img class="ui centered large image" src="../images/internaloha-fall-2021.png">

