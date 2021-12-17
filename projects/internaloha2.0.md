---
layout: project
type: project
image: images/internshipListingInternAloha.png
title: InternAloha 2.0 Revamping Scrapers
permalink: projects/internaloha-2-0
# All dates must be YYYY-MM-DD format!
date: 2021-12-16
labels:
  - UH Manoa
  - Software Engineering
  - Education
summary: For my EE 496 project I worked on InternAloha 2.0 under the guidance of Dr Philip Johnson and Dr Carleton Moore. 
---

## What is InternAloha?

InternAloha is a service that scrapes internships from different job sites and outputs listings in a JSON file. This information is then taken and imported into the RadGrad site in which it is show on the RadGrad Internship Explorer page. On that RadGrad Internship Explorer page the Internships are then filtered by student's interests and skills they have. This was all implemented in JavaScript and Puppeteer.

<img class="ui centered large image" src="../images/internshipListingInternAloha.png">

# Why did we want to update InternAloha? 

We wanted to update InternAloha to make improvements to make the code more developer friendly, improve the speed of the scrapers, and remove code that did not make sense. To do this we changed the implementation from JavaScript to TypeScript. This is to make the code more typed. We also used a parent class to handle code that was used amongst different files. We even made an object for Listing and handling a bunch of Listings. The Listing object has fields related to the internships. And the Listings object holds an array of the object Listing and has functions such as checking for the length and writing the Listings to JSON. 

<img class="ui centered large image" src="../images/InternAloha-Listings.png">

<img class="ui centered large image" src="../images/InternAloha-Listing.png">

# Ethics

Legal issues the concerned InternAloha had to do with whether we could scrape certain sites. While researching we found that as long as the information we found was public we had the right to scrape it under "fair use" laws. We also had to stop development on sites that require login's as the internship listings are not public.  We also had to make sure we were not violating "Trespass to Chattels" law by moderating our activity on the sites to avoid causing a denial of service attack on a site.

# Results and Conclusion

With making the appropriate changes we were able to get shorten the lines of code upto 50% and increase the speed of the scrapers. We were also able to get the scrapers to run on production and we are able to use the listings on the RadGrad Internship explorer page. In this project I learned how to work effectively in a team, time management in handling research with my classes, and learning how scrapers work and how to implement them. In the future we would like to implement more scrapers, have an option to scrape internships in different countries, contacting sites which we are in a legal grey area to scrape, and later having a way where scraping would automatically send scraping data to the RadGrad servers. 

<img class="ui centered large image" src="../images/InternAloha-production-run.png">

Link to essay: <a href="https://csdl.ics.hawaii.edu/techreports/2021/21-03/21-03.pdf">'InternAloha: Revamping Scrapers'</a> 

### Youtube video on InternAloha 2.0:

<iframe frameborder="0" scrolling="no" marginheight="0" marginwidth="0"width="788.54" height="443" type="text/html" src="https://www.youtube.com/embed/U2Rmrr2908M?autoplay=0&fs=0&iv_load_policy=3&showinfo=0&rel=0&cc_load_policy=0&start=0&end=0&origin=https://youtubeembedcode.com"><div><small><a href="https://youtubeembedcode.com/en">youtubeembedcode en</a></small></div><div><small><a href="http://www.mysmiley.net">http://www.mysmiley.net</a></small></div></iframe>

