SOCIAL MEDIA ANALYTICS USING SQL

 Abstract

This project focuses on analyzing social media platform data using SQL to extract meaningful insights related to user engagement, content performance, influencer impact, and growth trends. A relational database was designed consisting of Users, Posts, Likes, Comments, and Followers tables. Using advanced SQL techniques such as joins, aggregation, subqueries, and window functions, key business metrics like Daily Active Users (DAU), Monthly Active Users (MAU), engagement rate, retention rate, and influencer ranking were calculated.
The project demonstrates how structured query language (SQL) can be used for real-world data analytics and business intelligence.

 Introduction

Social media platforms generate vast amounts of data daily in the form of posts, likes, comments, and user interactions. Businesses rely on data analytics to:
* Measure engagement
* Identify top influencers
* Track growth trends
* Understand user behavior
* Improve content strategy
This project simulates a social media database and performs SQL-based analysis to generate actionable insights.

Objectives

The main objectives of this project are:
1. Design a relational database for social media data.
2. Perform engagement and interaction analysis.
3. Identify top influencers and active users.
4. Analyze content performance by type.
5. Calculate key performance indicators (KPIs).
6. Demonstrate advanced SQL concepts.

 Database Design

 Entities

The project contains five main entities:
1. Users
2. Posts
3. Likes
4. Comments
5. Followers
Table Structure

Users Table

* user_id (Primary Key)
* username
* email
* join_date
* country

Posts Table

* post_id (Primary Key)
* user_id (Foreign Key)
* content_type
* post_date

Likes Table

* like_id (Primary Key)
* user_id (Foreign Key)
* post_id (Foreign Key)
* like_date

Comments Table

* comment_id (Primary Key)
* user_id (Foreign Key)
* post_id (Foreign Key)
* comment_text
* comment_date

Followers Table

* follower_id
* following_id
* follow_date

Tools & Technologies Used

* MySQL 
* SQL Workbench
* Power BI (for visualization)
* MS Excel (optional)
* Draw.io (for ER Diagram)

 Data Description

The dataset contains simulated social media platform data including:
* 100+ Users
* 230+ Posts
* 80+ Likes
* 70+ Comments
* 30+ Follow Relationships
The data includes user demographics, timestamps, content type, and engagement interactions.

 SQL Analysis Performed

 Basic Analysis

* Total number of users
* Total posts
* Total likes and comments
* Posts per user

Engagement Analysis

* Likes per post
* Comments per post
* Total engagement per post
* Most active users

Follower Analysis

* Top 10 influencers
* Users following the most accounts
* Mutual followers

 Content Performance Analysis

* Best performing content type
* Average likes per content type
* Engagement comparison across formats

 Time-Based Analysis

* Monthly user growth
* Daily posting trends
* Most active posting hours

 Business KPI Analysis

* Daily Active Users (DAU)
* Monthly Active Users (MAU)
* Engagement rate
* User retention rate
* Churned users

Advanced SQL Concepts Used

* INNER JOIN, LEFT JOIN
* GROUP BY & HAVING
* Subqueries
* Window Functions (RANK, ROW_NUMBER)
* Aggregate Functions
* Date Functions

 Key Findings & Insights

1. Video content generated the highest engagement.
2. Top 10 users contributed significantly to overall platform activity.
3. Peak posting hours were between 6 PM and 9 PM.
4. User growth showed a steady monthly increase.
5. Approximately 15–20% of users became inactive after one month.

 Challenges Faced

* Avoiding duplicate counts in multiple joins
* Handling NULL values
* Optimizing slow queries
* Designing proper table relationships
 Limitations

* Data is simulated
* No real-time analytics
* No sentiment analysis
* No hashtag tracking

 Future Enhancements

* Add hashtag analytics
* Add story/reel engagement tracking
* Implement sentiment analysis
* Integrate Python for advanced analytics
* Build real-time analytics dashboard

 Conclusion

This project successfully demonstrates how SQL can be used to analyse social media data and generate business insights. Through structured queries and KPI calculations, engagement trends, influencer performance, and growth patterns were identified. The project highlights strong SQL proficiency and practical data analysis skills.
