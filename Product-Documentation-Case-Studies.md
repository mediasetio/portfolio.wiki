# Case Studies 

## Google

### Email Performance Analytics

CHALLENGE
In 2013 Product Marketing Managers at Google lacked a central repository for easily storing and viewing creative assets (content and images) of email marketing campaigns. We were asked to build an email repository (eRepo) collecting images and HTML assets of all emails sent during the last few years for different products, including AdWords, Android, YouTube, Google Play and Google Shopping Express. Prior to eRepo PMM's would use Gamma (the email marketing system at Google) to access such email creative assets, which did not lend itself to quick, easy and intuitive access.
SOLUTION
We designed and built the first iteration of the online product (eRepo), which captured the HTML and content of all email messages and turned them into a PNG image. The system was built with PHP Symfony and MySQL, ElasticSearch, AngularJS, PhantomJS for screen capture and D3 for data visualization of charts, graphs and geo mapping, hosted on internal Google Ganeti servers.
Since we pulled all data from Gamma, we expanded the data set to include not only content and creative but also performance related metrics such as total sends, open rate, click rate, unsubscribe rate, bounce rate, as well as meta data including country, language, user agent, device type (desktop, mobile, tablet). eRepo quickly evolved from a data bank of email images to a full blown performance tracking and data visualization app, which let PMM's select specific date ranges and analyze the performance of their email marketing campaigns.
The product was developed further to include feature requests from PMM's, such as the ability to Select a Date Range, Show Top & Bottom Performers, Select Specific Campaigns to Compare Creative and Performance, Geo Location and Map Visualization, Conditional Formatting and Thresholds, Downloading CSV Reports, Compare Performance by AXP, Show Aggregate Metrics at the Product Level, Geo Data Filters to Show Performance by Country, AXP Filters, AXP ID's, Direct Links to Gamma.
eRepo was eventually renamed to Sampi and can now be accessed at go/sampi
RESULT
Over 250 Google PMM's gained access to Sampi and spent an average of 7-10 min per session. Sampi captured 18,618 email deployments since 2013 through Q2 of 2014 across 44 Google Products, 242 Geographic Regions in 74 languages.
One of the main benefits of Sampi was the increased usability, which enabled users to ask performance marketing questions by simply using dropdown filters to select specific products, programs and email types (transactional vs marketing) and countries to see which email deployments took place last week in Canada for AdWords, for example. Conversely, PMM's could ask the app if any deployments had open rates under 10% to spot any red flags, or click rates over 4% or 6% to see higher levels of user engagement, simply by using a sliding widget (a-la Kayak).
The product had built-in features, such as color coding of performance metrics, based on specific pre-defined thresholds, which talked directly to first time users without even waiting for them to ask any questions. For example - any deployments that had over 0.5% unsubscribe rate would be colored in red and those with 4% click rate would be in green. Thresholds were editable, so users could tell a story by quickly highlighting patters in their campaigns for the entire quarter or year, and then share that particular view by sending a link to another Googler (a-la Google Docs).
https://mail.google.com/mail/u/1/?ik=4b541cafee&view=pt&search=all&permthid=thread-f:1489596061422888345&dsqt=1&simpl=msg-f:1489596061422888... 1/4
06/02/2025, 12:27 Gmail - Fwd: SAMPI Case Study
Product road map ideas for the future include building a Leaderboard to compare best performing email campaigns across different products, as well as a Scorecard to visualize performance activity across programs and their campaigns at a glance, in pre-defined weekly, monthly and quarterly views (a-la Mint and Google Analytics).


## YouTube

![YouTube Creator Academy Case Study Excerpt](https://github.com/mediasetio/portfolio/blob/main/images/youtube_creator_academy_case_study.png)