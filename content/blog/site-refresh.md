+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
#
# SPDX-License-Identifier: CC-BY-SA-4.0

title = "Site Refresh"
description = "My 2026 refresh of this website is complete. What are my plans for this site and blog in 2027 and beyond? Find out what I plan to do with this site next."
authors = ["Adam Morris"]
date = 2026-12-19
draft = false
+++

Refreshing my personal website has been several years overdue. Going into 2026, my "New Year's Resolution" was to finally finish a refresh of this site that I started in _2021_. The goal of this website has always been to have a place for me to write thoughts publicly, primarily for myself. I enjoy writing essays and articles, but I have never felt I am excellent at writing. The intent of this site has always been to become a better writer, and I'm hoping this refresh is finally a stable foundation for that.

Getting to this stable foundation was a far longer journey than I expected, but I learned much along the way. Not only about some technical aspects, but also about my own personal management. I've _grown_ much over the past few years, including finally dealing with my ADHD in a high-aspect guns-only merge. (I won.)

If you don't care to learn about how this was a journey, feel free to [skip to the "What's Next"](#next) section below. This journey is not a technical blog about how great the tech I've used is.

## The Journey

{% <quote author="Rick Green, creator of the _Red Green Show_" citation="Totally ADD: I Never Finish Anything" citation_url="https://totallyadd.com/adhd-video/i-never-finish-what-i-start/"> %}
This is a dollhouse I started in 1984. Since then we've moved 7 times.
{% </quote> %}

The goal of the refresh, and one that I feel I've achieved, was to get off Hugo. When I launched the original version of this site in 2018, I immediately hit blockers across the board. Almost all of my complaints are not with Hugo itself, but with the Go templating engine. The tooling of Hugo is fantastic, but it's use of the Go template engine gives it abysmal developer ergonomics.

My immediate issues with Hugo sapped my energy to do anything with this site. During the many months of lockdown for Covid, I tried to overcome some of the worst issues. Ultimately they all boiled down to the Go template engine, so Hugo had to _go_. It had become a direct blocker in achieving a personal goal, and there was no other option than to start over. 

The executive dysfunction immediately set in and it would be about a year before I'd start. I'm sure my fellow ADHDer's can relate.

Eventually I came across my notebook from 2018 and realized that I had taken fairly good notes on the pros and cons of each of the static site generators I considered. Of those, [Zola](https://www.getzola.org/) was listed as my favorite, but Hugo won out due to its large ecosystem. In my notes I noted that Zola is too new and expected that would lead to a variety of issues. It was time for a reevaluation.

Zola had matured since I last looked at it in 2018. Version _1.0_ of [Tera](https://keats.github.io/tera/) had been released, and Zola was up to version _0.12_. I had used Tera before with Actix Web projects and knew it was production ready. Zola had matured to a point where it was stable, but part of the reason it existed was the same problem I had with Hugo. Okay, let's start a new repo and… _executive dysfunction_.

I picked at the rewrite off and on through until about 2024, but after that I wouldn't pick any of this up again until this year.

## Illness, ADHD, and Personal Growth

A recurring theme of my life has been having great energy and creativity in my professional life, but having nothing left for myself at home. This became worse after Covid. I was starting to have some significant struggles and at some point near the end of 2024 I realized I needed to sort it out before it started impacting my professional life.

To be fair to myself, things were a bit chaotic during this time frame. We had recent losses in our family and I was dealing with chronic pain issues. Habits that I had unconsciously created since I was a kid started to buckle under the weight. It was a time of personal growth whether I wanted it or not.

In early 2025, I was formally diagnosed with ADHD. I knew for several years prior that it was likely I had ADHD and had suspected it for even longer than that. Despite seeing a therapist on a regular schedule—something I recommend for everyone—I was hesitant to take any formal tests. Doing so would likely ground me, potentially permanently. I still hoped to get airborne again, despite not having had an opportunity since before I married my wife.

The best decision in my life was marrying my wife. The second best decision I've ever made was agreeing to be tested for ADHD. For the first time in my life, I had literal clarity of mind, and the brain fog that had set in cleared enough that I realized something else was going on too, fatigue. Constant fatigue. After a 10-month long medical journey that I'd rather not share, I had a treatment plan for the fatigue and began to get my energy back.

Perhaps the most important lesson I have learned through these years is that personal growth doesn't stop just because you're an adult. I've known this on a conscious and professional level for many years. Self-Determination Theory is a foundational part of Positive Computing. Despite that, I fell into the same trap as the rest of us.

Our society undervalues the importance of personal growth continuing through adulthood. Personal growth is often downplayed through myths about neuroplasticity and fixed mindsets. Your brain remains [neuroplastic](https://mcpress.mayoclinic.org/healthy-aging/the-power-of-neuroplasticity-how-your-brain-adapts-and-grows-as-you-age/) as you age, and Dweck's [growth mindset theory](https://www.psychologytoday.com/us/blog/the-asymmetric-brain/202509/is-this-the-end-of-the-growth-mindset-theory) continues to be repeatedly disproven.

## Guardrails

Completing the rewrite of this site was something I wanted to do this year. Having a medium for me to write in is a foundational step to me becoming a better writer. Work provides me with a medium to do plenty of technical writing, but it's important to me to have something of my own. I needed a plan.

Other ADHDer's know, planning is a risky venture. Traditional planning assumes a steady executive function with predictable energy. One of two things generally happens:

 1. The ADHDer falls into a hole of perpetual perfection.
 2. The ADHDer writes the plan and then promptly overwhelms themselves.

Like my Agent, I needed guardrails to make sure I don't get distracted and could focus on the goal. I have exceptional strategies for handling this at work, but my personal projects tend to lack the external scaffolding that triggers my executive function.

My diagnosis of ADHD came so late in life largely because as a kid, I was really smart at figuring out how to do good enough. I decided to start there. What would 20 year old Adam do? He'd sit down in front of his computer and just browse Slashdot until I got bored and then write some code. Almost every Saturday morning this year, I've done just that replacing Slashdot with YouTube. This has actually worked.

## What's Next? {#next}

In 2027, my goal is to _publish_ an article on this blog at least 3 times a month. I won't have a regular cadence for these posts, and the target of 3 is only a target. There are likely to be a few months where I only publish a single post. I also won't have a single subject I am writing about either. I'll likely be sharing the posts I write about Software Engineering, Agentic AI, and other technical topics on my LinkedIn account. I am also planning on sharing _all_ of my posts on Mastodon and Bluesky.

There are several articles that I've already started writing. Here is a small sample of their working titles and topics:

 - Media literacy in the Agentic era
 - Using Hermes with Local LLMs
 - Dawn of War IV Review
 - Open-weight models must remain open
 - The bill is due: 30 years of "accepting the risk"

While I expect to write many articles about software engineering, you should not expect to see many articles regarding topics specific to my day job. I may write some articles about open standards, but I am purposely avoiding those topics for the moment. There is too much overlap with the work I do professionally, and if I do write about those topics, I'd like to do it through work.

Beyond 2027, I have ideas about making related YouTube videos for instructional articles, and perhaps having some guest writers share their stories. If you have an idea, let me know!
