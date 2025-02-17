## Google

### Content Development and UX Writing | Email Campaign Performance Analytics

**Background**

Google asked for an online portal to track and evaluate the performance of its email marketing campaigns.

**The Challenge**

In 2013 Product Marketing Managers at Google lacked a central repository for easily storing and viewing creative assets (content and images) of email marketing campaigns. We were asked to build an email repository (eRepo) collecting images and HTML assets of all emails sent during the last few years for different products, including AdWords, Android, YouTube, Google Play and Google Shopping Express. Prior to eRepo PMM's would use Gamma (the email marketing system at Google) to access such email creative assets, which did not lend itself to quick, easy and intuitive access.

**The Solution**

We designed and built the first iteration of the online product (eRepo), which captured the HTML and content of all email messages and turned them into a PNG image. The system was built with PHP Symfony and MySQL, ElasticSearch, AngularJS, PhantomJS for screen capture and D3 for data visualization of charts, graphs and geo mapping, hosted on internal Google Ganeti servers.

Since we pulled all data from Gamma, we expanded the data set to include not only content and creative but also performance related metrics such as total sends, open rate, click rate, unsubscribe rate, bounce rate, as well as metadata including country, language, user agent, device type (desktop, mobile, tablet). eRepo quickly evolved from a data bank of email images to a full blown performance tracking and data visualization app, which let PMM's select specific date ranges and analyze the performance of their email marketing campaigns.
The product was developed further to include feature requests from PMM's, such as the ability to Select a Date Range, Show Top & Bottom Performers, Select Specific Campaigns to Compare Creative and Performance, Geo Location and Map Visualization, Conditional Formatting and Thresholds, Downloading CSV Reports, Compare Performance by AXP, Show Aggregate Metrics at the Product Level, Geo Data Filters to Show Performance by Country, AXP Filters, AXP ID's, Direct Links to Gamma. eRepo was eventually renamed to Sampi.

![Google Sampi Email Performance Case Study](https://github.com/mediasetio/portfolio/blob/main/images/Google-Sampi-Case-Study.png)

**The Result**

Over 250 Google PMM's gained access to Sampi and spent an average of 7-10 min per session. Sampi captured 18,618 email deployments since 2013 through Q2 of 2014 across 44 Google Products, 242 Geographic Regions in 74 languages.

One of the main benefits of Sampi was the increased usability, which enabled users to ask performance marketing questions by simply using dropdown filters to select specific products, programs and email types (transactional vs marketing) and countries to see which email deployments took place last week in Canada for AdWords, for example. Conversely, PMM's could ask the app if any deployments had open rates under 10% to spot any red flags, or click rates over 4% or 6% to see higher levels of user engagement, simply by using a sliding widget (a-la Kayak).

The product had built-in features, such as color coding of performance metrics, based on specific predefined thresholds, which talked directly to first time users without even waiting for them to ask any questions. For example - any deployments that had over 0.5% unsubscribe rate would be colored in red and those with 4% click rate would be in green. Thresholds were editable, so users could tell a story by quickly highlighting patterns in their campaigns for the entire quarter or year, and then share that particular view by sending a link to another Googler (a-la Google Docs).

## YouTube

### YouTube Creator Academy - Case Study  

**Background**

YouTube requested an online training portal to provide video lessons and assessments for its content partners.  

**The Challenge**

YouTube had various offline learning materials on how to use its different learning assets but lacked an online training portal with instructional videos and knowledge-testing tools.  

Google had an open-source education platform, Course Builder, which did not fit all requirements for delivering YouTube-related training.  

We were tasked with designing and building the front-end interface of the online training portal while extending Course Builder’s modules to meet functional requirements. YouTube One Channel had already launched and needed to be evangelized among its users and channel owners. YouTube Creator Academy had to be developed on an accelerated schedule to serve as both a training and marketing vehicle for One Channel.  

**The Solution**

We interviewed various stakeholders at YouTube to understand their business goals and requirements for building an online training portal for content creators. We then designed the user experience, wireframes, information architecture, and high-fidelity designs to shape the front-end interface of the YouTube Creator Academy.  

Beyond design and development, we created all relevant content and messaging for the platform outside of the video lessons produced by YouTube. This included instructional copy, UI labels, course descriptions, navigation elements, assessment content, and call-to-action messaging, ensuring clarity, accessibility, and engagement for creators at different experience levels.  We developed all front-end code in HTML5, CSS3, JavaScript, and jQuery. We built the back-end functionality in Python on the Google App Engine and extended some of the Course Builder modules to fit our purpose.

We enabled the client to make content updates using the Course Builder Admin Interface, through which they also made announcements on course progress and scheduled Hangouts. We built a sandbox site for the client to test all functionality of the portal on YouTube and provide feedback. We deployed and maintained the online course for two weeks, after which we modified it and transitioned it into a self-paced mode when the course was completed.

![YouTube Creator Academy Case Study](https://github.com/mediasetio/portfolio/blob/main/youtube-case-study-creator-academy.png)

**The Result**

YouTube gained an online learning platform for delivering interactive training and instructional videos for its content partners and creators.  

The pilot two-week course, *Maximize Your Channel*, registered nearly 40,000 students with active YouTube channels, who learned from videos, training content, and other creators. YouTube creators interacted with each other via the Forum, Google Group, and Google Hangout while the course was live, sharing knowledge and experience.  

When the course was completed, YouTube visitors continued to benefit from the training videos and learning materials and tested their knowledge with the online assessments. The structured content, instructional messaging, and user-friendly design helped creators navigate the platform efficiently, making it easier to engage with YouTube’s learning resources and apply best practices to grow their channels.
