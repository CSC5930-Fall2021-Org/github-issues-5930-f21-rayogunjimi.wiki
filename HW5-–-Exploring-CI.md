From https://builds.apache.org/job/Kafka/ and https://builds.apache.org/

Observations / What do you notice?
 - Good UI. Most of the builds working well. Westher symbol provides insight into build history. Most build machines are idle.

List the features we see:
 - a brief description of the project with links
 - the status of build executors
 - dashboard snapshot
 - people
 - build history
 - blue ocean
 - build queue
 - file fingerprint

How are builds identified?
 - Name/codename/utility
 - Verison number
 - JDK they use

When did the build last break?
 - 4 months and 3 days ago

Why did it break?
 - Streams test failed with an exception of assertion error in org.apache.kafka.streams.integration.SmokeTestDriverIntegrationTest.shouldWorkWithRebalance

Why do you think some builds are run less frequently?
 - Because they have less frequent changes or less contributors. Perhaps they are long term stable builds that they only merge changes into in bigger batches.

What I've learned:
 - I have learned how to make incremental builds in Jenkins.
 - I have also learned what the weather symbols mean, how to check the logs, how to look for failed builds, and also the fact that even popular builds don't always succeed.

Screenshots:
 - Jenkins Incremental Builds
![Jenkins Incremental Builds](https://i.imgur.com/vwAz0u5.png)


 - Jenkins Dashboard
![Jenkins Dashboard](https://i.imgur.com/3KUUTTa.png)