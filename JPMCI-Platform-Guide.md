# Contents
This JPMCI guide contains two sections: 
1. An introduction to working in JPMCI
2. JPMCI best practices and detailed FAQ

# Intro to JPMCI

## Summary
This short guide is meant to give incoming Chase RAs tips for managing all of the different platforms you’ll be using inside and outside the firewall. The goal is to help you understand the best places to share output of different types, especially when working with non-gnlab researchers (either coauthors or JPMCI team members). The guide will first walk through the different platforms we use, and then give some general advice on how to keep you on top of all of them.
## Platforms
### Jira
Outside of Chase, we use Github to manage our code bases and to assign and track tasks. Inside Chase, these functionalities are split between two platforms: Jira and Bitbucket. Jira is used for project management - creating issue tickets, posting output, managing the project board, etc. We use tickets in Jira just as we would in Github and link to code in Bitbucket by tagging our git commits with Jira ticket numbers.

In terms of communication, Jira is best for posting updates on the tasks you are working on and any accompanying output. When you do this, make sure to tag the PIs/RAs/Insitute team members who you want to see it, so that they get an email notification.
	
### Bitbucket
Bitbucket is equivalent to the repo management side of Github. You can use Bitbucket for tracking changes you’ve made to your code and for reviewing pull requests. Very little communication happens here outside of code review. Again, you can link your code in Bitbucket to the relevant Jira ticket by tagging your commits with the Jira ticket number.

### Confluence
Confluence is home to all of the JPMCI help pages. Most of your onboarding instructions will be found here, as well as help guides and documentation for various other Institute assets and practices. These pages are typically not project specific, but instead contain general knowledge that would be helpful for Institute researchers across different workstreams. When we determine new best practices or get up and running on new data sources, we’ll create a Confluence page to document and share the information we’ve learned with others at the Institute. 
### Symphony
Symphony is the JPMCI version of Slack. Every once in a while we use it for gnlab communication - typically when sharing code, since we can’t copy and paste that outside of LVDI. More often though, for gnlab specific items, we use Slack.

More importantly, Symphony is where you will communicate with the broader Chase team. There are a number of Institute-wide Symphony channels that you should ask to be added to if you aren’t in them already. These include the Spark Support Group, Institute Tech Issues, Institute_Reseach_Teams, Institute_Team, JPMCI Consumer, and any project specific groups. 

Among these, the most important group for you to keep your eye on is the Spark Support Group. Those of us working for the Institute share 88TB of memory on the computing cluster, and even though this sounds like a lot, it fills up quickly. For this reason, it’s asked that you send a message in the Spark Support Group if you’re running a job that takes up 20TB or more during working hours. In general, anything more than 40TB should only be run overnight or on weekends, unless there happens to be very little cluster activity during the work day. You should cover info on reserving the cluster for nights and weekends in your onboarding.
### Slack
Continue using Slack for quick communication within gnlab, especially if asking a PI to review something time-sensitive. Since you have to be logged into LVDI to get Symphony notifications, it is typically better to message gnlab team members outside of LVDI in Slack, as we’re more likely to see them quickly. 

It is also common for you to get small requests from PIs or other RAs in Slack. Make sure to document these requests in the appropriate place (often a Jira ticket) since we lose Slack messages after a certain period of time.

### Chase email
You’ll use your Chase email mainly for 1) keeping on top of Institute meetings and events, 2) troubleshooting with the DATs team, and 3) communicating with Fiona and Chris Wheat. It’s possible that if you’re working on an Institute project, your specific team may use email to communicate more than Symphony or Jira, but at least for projects spearheaded by Peter and Pascal, we tend not to use email very often.

The one exception to this is if you are working on a project with an external coauthor (eg. working on RDFO with Damon). Since these coauthors can’t see the Jira board, sometimes we copy and paste major comments from these tickets and send them to Peter and/or Pascal to email out to the coauthor. Check with Peter and Pascal to see what is best for your project if this comes up.

Note that emails to and from your Chase account are deleted after 60 (90?) days, so be sure to document or archive any important information within that time.

### Skype
	
I hardly ever use Skype, but some people still use this for DMs (Sarah Kuehl, some members of the DATs Team). I’ve never used it to initiate communication with someone, but don’t be surprised if every once in a while someone from JPMCI uses this to communicate with you.

## General best practices

### Managing outgoing
	
To recap, below is a (non-exhaustive) list of the best places for communication of different types when you’re working in Chase. If you’re ever unsure, just ask Peter, Pascal, or one of the gnlab RAs working inside Chase and they’ll point you in the right direction. 



|Use case|Platform|
|:--|:--|
|Quick question or clarification on the task you’re working on|Slack (and document in Jira if sufficiently important). If this is an Institute project and the question is relevant to JPMCI team members outside of gnlab, use Symphony|
|Update on progress on a ticket, possibly including tables, figures, etc.|Jira|
|Lasting documentation of new practices, tools, etc.|Confluence|
|Troubleshooting tech/cluster issues|Email Preeti/DATs team or message Spark Support or Tech Issues Symphony channel|
|Running a large Spark job and need to notify other JPMCI researchers|Symphony (Spark Support group)|
|Sending output to Fiona for feedback or disclosure|Chase email|
|Feedback after code review|Bitbucket|

### Managing incoming
	
Just as there are a lot of platforms to choose from when sharing information with others, there are also a lot of platforms you’ll be getting requests from. Having a system for keeping track of these is important so that nothing gets lost in the mix. Here are a few tips for things that have worked well for me (future RAs please update if you have additional ideas!).
* Keep a master list of all tasks that have been assigned to you
   * This includes major tasks like Jira tickets and backgrounders, as well as minor tasks like sending emails.
   * On this list, keep both a short (one line) description of the task, and what platform it came from (eg. Slack, Jira, stand up, etc.)
* Periodically check this list and reprioritize items if necessary
   * One thing that’s challenging about having requests coming in from multiple platforms is knowing how to prioritize tasks relative to each other. Ask Peter and Pascal at stand up if prioritization is unclear.
* Remember that messages from certain platforms delete over time and should be recorded elsewhere when relevant
   * Both Slack messages and Chase emails are deleted after a few months, so any requests you have from these channels should be documented elsewhere when necessary.

# JPMCI best practices and FAQ

https://docs.google.com/document/d/1flyDs7hAKwAvIbi5jWACYSSiw6e5C_9vQgMg-AA8jOA/edit