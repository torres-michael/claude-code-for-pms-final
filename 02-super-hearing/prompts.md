# 02 · Super Hearing: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly. Last session you built a context file and met the
company.

You still do not know what actually went wrong.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from what you
read in the qualitative data: the interviews, the tickets and the
comparison of the two. It then saves your work to GitHub.

---

### 1.
Thanks for finding these customer interviews. Which ones overlap with the day 4.2 went out and after?

### 2.
Based on these 4 interviews, give me a table that outlines each individual and then what's going well, what's not going well, and opportunity areas in their own words. If there is not something to put in each one of the buckets, then leave it blank. Don't make anything up. Use verbatims.

### 3.
Group customer feedback and verbatims by product feature. And separate the feedback by These same columns. Then give me another table that shows me each product feature and which interviewer or interviewee said something about call this feature out during the customer interview.

### 4.
List all the features and list or /count how many customers complained about the feature and rank them from top to lowest.

### 5.
Because I'm still onboarding into this new company and product area, help me understand the top 2 features and then how they work and what's the relationship between them.

### 6.
Looks like the top issue is peak time, which could be the trouble with 4.2. Before we say that that's the root cause, let's turn to reviewing some support tickets. Use the rook-database connector. Call describe_table on support_tickets, then run_query.

### 7.
Okay, so when we look at total complaints on or after August 12th, can you give me the percentages by theme? So of total support tickets after August, or on and after August 12th, what was the percentages for each theme?

### 8.
I like this view. Can we now join the customer interviews data by these themes? And give me the percentages of issues flagged during customer interviews. Feel free to add new themes if necessary that aren't already accounted here through the support tickets.

### 9.
I want unique counts and percentages separate columns and fourth at table by most complaints, to least complaints.

### 10.
Okay, of these top themes, here's another visualization. Show me the percentage of open tickets that were resolved. Again, looking at some of the timelines. Versus which ones are still open. Percentage of which ones are open.

### 11.
Based on these top themes, what was the support tickets? What was the percentage that were already resolved and closed out?

### 12.
Going back to this table,
Theme	Tickets #	Tickets %	Interviews #	Interviews %	Combined #	Combined %

can you add next to theme a brief description? For example, phone number goes off means what? They didn't get a ping? Is that how they're getting notified? Okay, here's some pings. Rich and then on the supply, information. What issues are there with supply?

---

## What I found

**Lab A, the interviews:** Based on the interviews, the trouble with 4.2 is ping time, which looks like the top issue (not yet confirmed as the root cause).

**Lab B, the tickets:** Based on the tickets, here is what we found: ___.

**Lab C, both piles:** The trouble with 4.2 is ___.
