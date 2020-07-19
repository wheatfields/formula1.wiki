# Overview

There is a lot of information and data on the internet that can ideally be used to gain insights into the sport. 
The aim of this project is to bring some of this information into one place for use in analytical projects. 

This was my first attempt at scraping a website for data. As for the process, it turns out to be quite a slow algorithm, and as time goes on, 
I will make changes to the code to improve its performance. 

The main source of information for the race meeting results is the official [Formula 1 website](www.formula1.com).
The table url's can be accessed with 3 parameters:
* The **year** of the race
  * the website has results dating back to 1950, although there are completeness issues and race weekend structure changes to deal with here. This is discussed later. 
* The **meetingKey** of the race (in the format *number/country*)
  * This is likely an internal key used to by the developers to store race results.
* The **resultType**
  * The options here are race, qualifying and practice results, starting grid, pit stop summary & fastest lap. 

The url has the structure www.formula1.com/en/results.html/year/races/meetingKey/resultType.html

These parameters are used to construct a list of urls. The issue here is that there are only a small proportion of the *year/meetingKey/resultType* combinations that actually lead to a 'useful' table, such as the combination **2006**/**790/bahrain**/**race-result**:
> **Example:** https://www.formula1.com/en/results.html/2006/races/790/bahrain/race-result.html

But if this changes to **2016**/**790/bahrain**/**race-result**, the website defaults to a list of winners for the 2016 season:
> https://www.formula1.com/en/results.html/2016/races/790/bahrain/race-result.html

A big improvement here would be to narrow down the list of urls to the ones that actually have the tables we wish to scrape. 
To overcome this, I have a step in the code that grabs the headers of the table resulting from the url visited and compares them to what the headers of a 'useful' table are. If they are a match, the table is added to the data set, otherwise the next url is tested. 

A dataset is created for each **resultType** due to the structural differences between the datasets. 