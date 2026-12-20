+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
#
# SPDX-License-Identifier: CC-BY-SA-4.0

title = "Growth"
description = "My 2026 refresh of this website is complete. What are my plans for this site and blog in 2027 and beyond? Find out what I plan to do with this site next."
authors = ["Adam Morris"]
date = 2026-12-20
draft = false

[taxonomies]
topics=["Life", "ADHD"]
+++

Refreshing my personal website has been several years overdue. Going into 2026, my "New Year's Resolution" was to finally finish a refresh of this site that I started in _2021_. The goal of this website has always been to have a place for me to write thoughts publicly, primarily for myself. I enjoy writing essays and articles, but I have never felt I am excellent at writing. The intent of this site has always been to help me become a better writer. I'm hoping this refresh finally provides me with the stable foundation I need to do that.

Getting to this point was a far longer journey than I expected, but I learned much along the way. Not only about some technical aspects, but also about my own personal management. I've _grown_ much over the past few years, including finally dealing with my ADHD in a high-aspect guns-only merge. (I won.)

If you don't care to learn about why this was such a journey, feel free to [skip to the "What's Next"](#next) section below. This is not a technical article about the tech I've used to build this site. Instead I reflect a bit on some personal growth over the past few years and how this site is oddly involved in that growth.

## The Journey Begins

{% <quote author="Rick Green, creator of the _Red Green Show_" citation="Totally ADD: I Never Finish Anything" citation_url="https://totallyadd.com/adhd-video/i-never-finish-what-i-start/"> %}
This is a dollhouse I started in 1984. Since then we've moved 7 times.
{% </quote> %}

The goal of the refresh, and one that I feel I've achieved, was to get off the [Hugo](https://gohugo.io/) static-site generator. When I launched the original version of this site in 2018, I immediately hit blockers across the board. Almost all of my complaints are not with Hugo itself, but with the Go templating engine. The tooling of Hugo is fantastic, but it's use of the Go template engine gives it abysmal developer ergonomics.

My immediate issues with Hugo sapped my energy to do anything with this site. During the many months of lockdown for Covid, I tried to overcome some of the worst issues. Ultimately they all boiled down to the Go template engine, so Hugo had to _go_. It had become a direct blocker in achieving a personal goal, and there was no other option than to start over. 

The executive dysfunction immediately set in and it would be about a year before I'd start. I'm sure my fellow ADHDer's can relate.

Eventually I came across my notebook from 2018 and realized that I had taken fairly good notes on the pros and cons of each of the static site generators I considered. Of those, [Zola](https://www.getzola.org/) was listed as my favorite, but Hugo won out due to its large ecosystem. In my notes I noted that Zola was too new and expected that would lead to a variety of issues. It was now 2021, so I began reevaluating Zola to see how it had changed since 2018.

Zola had significantly matured since my first evaluation. Version _1.0_ of its template engine, [Tera](https://keats.github.io/tera/), had been released. Zola itself was up to version _0.12_. I had used Tera before with Actix Web projects and knew it was production ready. Zola had matured to a point where it was stable, but part of the reason it existed was the same problem I had with Hugo. Okay, let's start a new repo and… _executive dysfunction_.

I slowly progressed with the rewrite off and on until summer of 2024, but after that I wouldn't pick any of this up again until early 2026.

## Illness, ADHD, and Personal Growth

A recurring theme of my life has been having great energy and creativity in my professional life, but having nothing left for myself at home. This became worse after Covid. I began to have some significant struggles and at near the end of 2024 I realized I needed to sort out my issues before they became unmanageable.

To be fair to myself, things were a bit chaotic during this time frame. We had recent losses in our family and I was dealing with chronic pain issues. Habits that I had unconsciously formed as a kid started to buckle under the weight. Those habits were essential to me being a high-functioning ADHDer—leading me to fly under the ADHD radar for 40 years—and without them I quickly found myself facing burnout. This would be a time of personal growth whether I wanted it or not.

In early 2025, I was formally diagnosed with ADHD. I knew for several years prior that it was likely I had ADHD and had suspected it for even longer than that. Despite seeing a therapist on a regular schedule—something I recommend for everyone—I was hesitant to take any formal tests. Doing so would likely strip my ability to pass my FAA medical, potentially permanently. I still hoped to get airborne again, despite not having had an opportunity since before I married my wife.

The best decision in my life was marrying my wife. The second best decision I've ever made was agreeing to be tested for ADHD. Upon starting treatment, I had literal clarity of mind for the first time in my life. The brain fog that had set in began to clear enough that I realized something else was going on too, fatigue. Constant fatigue. After a 10-month long medical journey that I'd rather not share, I had a treatment plan for the fatigue and began to get my energy back.

## Guardrails

Completing the rewrite of this site was something I wanted to do this year. Having a medium for me to write in is a foundational step to me becoming a better writer. Work provides me with a medium to do plenty of technical writing, but it's important to me to have something of my own. I needed a plan.

Other ADHDer's know, planning is a risky venture. Traditional planning assumes a steady executive function with predictable energy. One of two things generally happens:

 1. The ADHDer falls into a hole of perpetual perfection.
 2. The ADHDer writes the plan and then promptly overwhelms themselves.

Like my Agent, I needed guardrails to make sure I don't get distracted and could focus on the goal. I have exceptional strategies for handling this at work, but my personal projects tend to lack the external scaffolding that triggers my executive function.

My diagnosis of ADHD came so late in life largely because as a kid, I was really smart at figuring out how to do good enough. I decided to start there and asked myself the question, "what would 20 year old Adam do?" I'd sit down in front of his computer and just browse Slashdot until I got bored and then work on a project. I tried that, and it worked. Instead of strongly pushing myself to get something done, I would gently lead myself into the project.

## Lessons Learned

Perhaps the most important lesson I have learned through this experience is that personal growth doesn't stop just because you're a middle-aged adult. I've known this on a conscious and professional level for many years. Self-Determination Theory is a foundational part of Positive Computing. Despite that, I fall into the same trap that many of us frequently fall into.

Our society undervalues the importance of personal growth continuing through adulthood. It does this to a degree where society actively pushes myths about aging and growth. Myths about neuroplasticity and fixed mindsets and so many other pseudoscience gets shoved our way at every moment. Entire industries have been created to profit off these myths, further perpetuating them.

Here's the truth from someones who has a [formal education](https://www.grad-college.iastate.edu/programs/human_computer_interaction) in this topic. Your brain remains [neuroplastic](https://mcpress.mayoclinic.org/healthy-aging/the-power-of-neuroplasticity-how-your-brain-adapts-and-grows-as-you-age/) throughout your adulthood. Changes to your working memory, attentional control, and reaction times happen, but these don't prevent your brain from learning new things. Additionally, many concepts popular in the corporate world such as Dweck's [growth mindset theory](https://www.psychologytoday.com/us/blog/the-asymmetric-brain/202509/is-this-the-end-of-the-growth-mindset-theory) or Gladwell's [10,000 hour rule](https://www.businessinsider.com/malcolm-gladwell-anders-ericsson-10000-hour-rule-isnt-replicating-2019-8) continue to be repeatedly demonstrated as flawed. Many of these myths are rooted in good science, but [good science changes](https://sph.umich.edu/findings/spring-2021/good-science-changes-thats-a-good-thing.html) as we learn new things.

It can be difficult for us to recognize and escape these traps. Society, especially corporate America, is exceptionally pushy about many of these myths. Taking time to reflect on what works for ourselves gives us the grounding we need to continue to grow as we age. 

## What's Next? {#next}

In 2027, my goal is to _publish_ an article on this blog at least 3 times a month. I won't have a regular cadence for these posts, and the target of 3 is only a target. There are likely to be a few months where I only publish a single post. I also won't have a single subject I am writing about either. I'll likely be sharing the posts I write about Software Engineering, Agentic AI, and other technical topics on my LinkedIn account. I am also planning on sharing _all_ of my posts on Mastodon and Bluesky.

There are several articles that I've already started writing. Here is a small sample of their working titles:

 - Cognitive Sovereignty in the Agentic era
 - The bill is due: 30 years of "accepting the risk"
 - Dawn of War IV Review
 - Open-weight models must remain open
 - Using Hermes with Local LLMs

While I expect to write many articles about Software Engineering, Data Visualization, and Human-Computer Interaction, you should not expect to see many articles regarding topics specific to my day job. I am intentionally avoiding topics such as Open Standards. There is too much overlap with the work I do professionally, and if I do write about those topics, I'd prefer to have those published through work.

Beyond 2027, I have ideas about making related YouTube videos for instructional articles, and perhaps having some guest writers share their stories. If you have an idea, let me know!
