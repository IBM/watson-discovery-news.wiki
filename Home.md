# Short Name

Create a cognitive news search and trends application

# Short Description

Create a cognitive Node.js web application to surface insights from the latest news using the cloud-native Watson Discovery service.

# Offering Type

Cognitive

# Introduction

Want to include the latest news in your web application? Using NLP enriched news data can help your application make dynamic connections across current events faster. For developers familiar with JavaScript and Node.js, this journey quickly demonstrates how to build your own news mining web application with Watson Discovery service. Leverage the Watson Node.js SDK to build your news app to search the latest news, find trends, and even integrate it with other applications such as Slack.

# Authors

By Ankur Patel and Rich Hagarty

# Code

* https://github.com/IBM/watson-discovery-news/

# Demo

* N/A

# Video

* https://github.com/IBM/watson-discovery-news/blob/master/doc/watson-discovery-video.mp4

# Overview

This journey demonstrates how to build a news mining web application with Watson Discovery Service using the Watson Node.js SDK.

Watson Discovery Service enables development of cloud native applications for cognitive search and content analytics. Watson Discovery News is available as pre-enriched data collection within Watson Discovery offering a ready-to-use dataset of the latest news updated continuously, with approximately 300,000 new articles and blogs added daily.

This journey demonstrates two use cases using Watson Discovery News:

 * **Search**: Query for the most relevant new articles about a specific topic or subject. Since the news collection is pre-enriched with natural language processing, you can query not just on keywords or categories but also on concepts, sentiment, relations to get richer search responses.
 * **Trending Topics in the News**: Identify popular topics over the past 24 hours. Topics can be general, or for a specific industry or category.

When the reader has completed this journey, they will understand how to:

 * Create a news mining web application with Watson Discovery using Node.js
 * Learn basic Watson Discovery features, like how to search and find trending results.
 * Build a RSS News Feed generator to push Trending Topic news to your favorite RSS reader.
 * Build a SlackBot to access the Search feature from Slack.

# Flow

![](https://github.com/IBM/watson-discovery-news/blob/master/doc/source/images/architecture.png)

1. The user interacts with the Watson Discovery News Server via the app UI.
2. User input is processed and routed to the Watson Discovery News Server.
3. The Watson Discovery News Server sends user requests to the Watson Discovery Service.
4. The Watson Discovery Service queries the Watson News Collection.
5. The Watson Discovery Service seeds news articles to the RSS Reader.
6. The Watson Discovery Service responds to Slack search requests.

# Included components

* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.

# Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog(s)

 * Blog #1 (View Trending Topics via API): https://github.com/IBM/watson-discovery-news/blob/master/doc/news-feed-trending-topics.md
   * Video for Blog #1: https://github.com/IBM/watson-discovery-news/blob/master/doc/news-feed-trending-topics.mp4
 * Blog #2 (Node.js, Promises and Callbacks): https://github.com/IBM/watson-discovery-news/blob/master/doc/promises-over-callback.md
   * Video for Blog #2: https://github.com/IBM/watson-discovery-news/blob/master/doc/promises-over-callback.mp4
 * Blog #3 (Integrate with Slack): https://github.com/IBM/watson-discovery-news/blob/master/doc/slack-bot-integration.md

# Links

* [Overview of the IBM Watson Discovery service](https://www.ibm.com/watson/developercloud/discovery.html): Extract value from unstructured data by converting, normalizing, enriching it.

