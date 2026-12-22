---
title: When an Engineering Team’s Execution Becomes Unhealthy
date: 2026-12-22 16:05:00 Z
categories:
- SoftwareEngineering
tags:
- engineering
- management
image: https://substackcdn.com/image/fetch/$s_!l09E!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b8b2fbf-fabe-49c1-a564-f4fec7695859_2661x706.png
---

 ![](https://substackcdn.com/image/fetch/$s_!l09E!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b8b2fbf-fabe-49c1-a564-f4fec7695859_2661x706.png)

A team can quickly go from a healthy state to an unhealthy state.

A quarter ago, a team might be healthy and well equipped to achieve it goals; this quarter, it might have moved from healthy to unhealthy.

Effective Engineering Leaders is a reader-supported publication. To receive new posts and support my work, consider becoming a free or paid subscriber.

There are several things that make a team unhealthy, such as :

-   A team can be unhealthy because execution is unhealthy.
    
-   A team can be unhealthy because its constituents are unhealthy (i.e burned out, sick, low morale, etc.).
    
-   A team can be unhealthy because it lacks the skills or talents needed to achieve its goal.
    
-   A team can be unhealthy because its technical foundations are unhealthy.
    
-   A team can be unhealthy because its relationship with stakeholders is strained and unhealthy.
    
-   A team can be unhealthy because it’s directionless or its direction is unclear.
    
-   And so on.
    

This post will focus on the first: when a team’s execution becomes unhealthy, and how to get it out of that state.

When a team falls into a state where execution is unhealthy, such teams might start many things but only finish a few. Too many projects are started, but little ever gets completed. Another case of unhealthy execution is deadlines slipping continuously.

Priorities might change too frequently, keeping a list of work started unending and continuously growing.

Deadlines can end up feeling like arbitrary dates pulled from thin air—dates that nobody really believes in or pays attention to. When that happens, estimates become meaningless because there is no real connection between the estimate, the deadline, and what the team actually delivers.

At the other extreme, everything becomes urgent. Every request needs to be done yesterday. The team is continuously operating beyond capacity while new demands keep piling up. This can be particularly challenging in the AI era, where expectations for how quickly teams can churn out code have increased dramatically, without the systems, processes, and capacity needed to support, review, maintain, and operate that code keeping pace.

When a team is not able to execute on the set goals at a predictable, expected pace and is unable to support the goals given the capacity and resources available to them, the team is likely in a state where execution is unhealthy.

The important word here is _predictability_. Execution doesn’t necessarily mean that everything always goes according to plan. Sometimes projects will slip, and that is okay. Even more, priorities will change, and that is okay too. Some unexpected production issues will happen, and that is okay as well.

But healthy execution means that the team can make reasonable commitments, focus its capacity, identify when something is going off track, and ultimately deliver a meaningful amount of work for the business consistently.

But how do you help take a team out of an unhealthy execution state?

### **Diagnose the system**

The first step is to understand where the system is breaking down and what is responsible for the team’s current state.

When a team isn’t delivering predictably, the natural reaction is to add more process: introduce a new workflow, add more meetings, ask for better estimates, or simply push the team to deliver more.

But I once read a post by a VP of Engineering who was asked what he would do if his engineering teams weren’t delivering predictably. His answer stuck with me. He said his job wasn’t to make engineering work harder; it was to change the system around the team to deliver predictably.

I think that is the right way to approach it. Before asking the team to do more, look at the environment they are working in. What is creating the bottleneck? Where is work getting stuck? What is making it difficult for the team to finish what they start?

One of the first things I look at is work in progress. If there is too much WIP, give the team some breathing room. Stop adding new work and create space for the team to finish what is already open.

Think of a queue system. In many software architectures, queues exist because work arrives faster than it can be processed immediately. The queue provides a way to manage that work, control priorities, and ensure workers aren’t overwhelmed by trying to process everything at once.

Teams are not that different. When work requests consistently exceeds a team’s capacity, the answer isn’t to keep pushing more work onto the team. You need a mechanism for managing the queue: decide what gets worked on now, what waits, and what doesn’t get worked on at all.

There is little value in asking an already overwhelmed team to move faster while continuing to pile more work on top. It’s like watching someone gasp for air and giving them something else to carry instead of helping them breathe.

This can sometimes feel uncomfortable. Stakeholders may still have a long list of things they want the team to work on. But adding more work to a team that is already struggling to finish work usually makes the problem worse.

The team first needs to learn how to sprint before it can run again.

So you might temporarily narrow the team’s focus to a small number of things that are already in progress and ask deeper questions:

-   What can we finish?
    
-   What can we stop?
    
-   What is blocking us?
    
-   What needs to happen for these items to actually be considered done?
    

Then handle stakeholders by reaching out to let them know this is the current challenge, this is the diagnosis, and manage their expectations for the period where the team is given the breather.

### **Examine how work enters the system.**

Once you’ve reduced or stopped new work from going through the queue to give the team space to focus on WIP and finish it, take a closer look at how work gets into the queue in the first place.

You might use Jira or another task-management tool, but the tool itself isn’t the important part. What is more important is the system behind it.

-   How does work move from an idea to something the team actually commits to?
    
-   Who decides what gets prioritized?
    
-   How often do priorities change?
    
-   How does something move from To Do to Doing? Can anyone introduce new work into the team’s current sprint?
    
-   What happens when a senior stakeholder comes with something urgent?
    
-   Is there a predictable planning process and a clear order in which work gets prioritized?
    

This is something I have experienced myself and learned from.

A team can get so good at delivering and reacting to requests quickly that everyone is happy. Someone only needs to make a request, and you are confident it will be done an hour later.

The team gets praised for being driven, reliable, trustworthy, and for getting things done. In the moment, morale is high.

The problem is that this can happen so often that the system designed to control how work enters the queue gradually disappears.

Nothing is planned or thought about clearly anymore. Work just gets done quickly, and prioritization slowly disappears.

Before you know it, there are too many asks and too much work, and the team starts struggling or even burning out.

It’s not that the team became less capable. In fact, the opposite can be true. They became so good at responding to incoming work requests that the system designed to protect their capacity and ensure proper prioritization was gradually eroded.

And once that happens, every request starts to feel like a priority that needs to be done immediately.

If the flow of work doesn’t follow a predictable path that allows for balances and checks, it’s only a matter of time before people start feeling overwhelmed, and sooner, the result is an unhealthy team.

### **Make priorities explicit**

Execution can’t be predictable if everything is urgent and important.

A team cannot execute predictably if it doesn’t know what is important when there are multiple things it could work on. Making sure there is a shared understanding of what is important and what is not is crucial.

That also means creating a mechanism for handling new things that come up while the team is executing on something else.

Bugs are often unplanned when they show up and can show up in the middle of execution of something else. If there is no mechanism for deciding which level of bug requires the team to stop what it is doing, you can quickly end up with frequent context-switching that hampers execution.

There are often issues or bugs that seem important. The urgency with which they are raised, and the person who raised them, can carry a certain amount of weight. Teams might feel that they need to stop what they are doing and fix the issue immediately.

Instead, define an unplanned-work prioritization framework.

For example, you might define P0 bugs as issues that have a certain level of impact on users or the business, along with a clear process for how the team should respond when one occurs.

For example:

![](https://substackcdn.com/image/fetch/$s_!ZJKs!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4af4abec-301f-40ca-bb23-1bd503d72274_1452x522.png)

​The exact definitions will depend on the team and the product. What matters is that everyone understands what each priority means and, more importantly, what response it requires.

By having this defined, it forces people to first understand the impact of an issue rather than simply reacting to its urgency.

Knowing the impact helps the team respond appropriately and makes communication around the issue much easier. It also protects the team from constantly changing priorities based on who raised an issue or how urgently it was communicated.

### **Help the team make better estimates and help them understand the weight estimates carry**

Once the flow of work is healthier, look at how the team thinks about the estimates they provide and help them understand the weight those estimates carry.

I used to hate estimates as an engineer. One of the things I hated most was being asked, _“How long will this take?”_ when I didn’t yet know how I was going to solve the problem. Sometimes, I didn’t even know whether the problem was solvable in the way we wanted.

How could I possibly give someone a meaningful number?

As I became more experienced, I started to see what sits behind an estimate.

Estimates help businesses make decisions and trade-offs: which problem to solve, which idea to bet on, what to do now versus later, and whether the expected value of something is worth the cost and time required to build it.

For those decisions, an estimate is one of the inputs needed to understand the investment involved.

But estimating what is not known is meaningless as well. If the team doesn’t yet understand the problem, how it will be solved, or whether the proposed solution is technically feasible, putting a number against it can create a false sense of certainty.

In those situations, the work before estimation should be to make the unknown known.

That might mean doing a technical investigation, discovery, or proof of concept. The goal isn’t necessarily to eliminate all uncertainty. It is to reduce enough of it that the team can provide an estimate that is useful for making a decision.

A deadline should not simply be a date handed to the team and turned into a commitment. The team should understand what the deadline represents, what assumptions sit behind it, and what trade-offs are available if the estimate and the deadline don’t align.

And finally, they should understand they are accountable for the estimates they provide.

### **Closing**

When execution becomes unhealthy, the answer isn’t necessarily to ask the team to work harder, add more process, or increase the pressure.

The first responsibility of the leader is to understand what is happening in the system.

Is there too much work in progress? Is too much work entering the system? Are priorities unclear? Are interruptions constantly pulling the team away from what they committed to? Are people being asked to estimate work that they don’t yet understand? And do people understand what their estimates are used for?

Once you understand what is causing the problem, you can start changing the system around the team.

Effective Engineering Leaders is a reader-supported publication. To receive new posts and support my work, consider becoming a free or paid subscriber.