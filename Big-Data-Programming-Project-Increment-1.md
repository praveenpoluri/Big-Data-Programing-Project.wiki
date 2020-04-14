## Dataset:
We are collecting twitter data using Twitter batch API using twitter developer account credentials with Republicans and Democrats as keywords. All tweets are in CSV format. We collected about 3 million tweets which is about 450 Megabytes. It has various information about a tweet like user_description, user_location, coordinates, user_name, user_created, user_followers(follower_id, created), retweet_count, polarity, subjectivity. We are collecting using batch API and able to download 4kb per second in which we are filtering for keywords like Democrat supporters, Republican supporters.

## Detail design of features:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using 