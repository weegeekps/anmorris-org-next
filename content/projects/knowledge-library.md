+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
# 
# SPDX-License-Identifier: CC-BY-SA-4.0

title = "Knowledge Library"
description = "A project that acts as a repository of useful knowledge across tech and other topics."
authors = ["Adam N. Morris"]
date = 2026-12-06
weight = 0
draft = true
+++

{{ <github repo="knowledge-library" inline={false} /> }}

My Knowledge Library repository is intended to be a repository of information on select topics that I have stored for myself to reference or share with others later. The main audience is myself, but I am a firm believer that knowledge and information should be shared.

## Background

{% <quote author="Tim Berners-Lee" citation="Realising the Full Potential of the Web" citation_url="https://www.w3.org/1998/02/Potential.html"> %}
The Web should be a medium for the communication between people: communication through shared knowledge.
{% </quote> %}

The early Web was very formative for me. I remember using the World Wide Web for the first time with my Dad in 1994 and being amazed that we were reading NASA's website from his office. At some point in those following years I realized the importance of having information at our fingertips and it was clear to teenage me that there were many who aimed to control that information. While I no longer believe that **all** knowledge should be freely available, I do still believe that there is value in facts, guides, articles, reference notes, procedures, and domain knowledge should not be kept to ourselves.

Those years were also formative for me in another way; ADHD. At some point as a teenager, I realized that the only way I could remember complicated topics longer than 5 minutes was to write it down. This created a lifelong habit of taking notes and creating guides and reference sheets for almost every task I do. At some point a few years ago, I started to realize that I had a lot of information. Worse, I had lost some over the years.

The Knowledge Library repository comes directly out of my belief that knowledge should be shared, and that habit of writing notes, guides and reference sheets for myself.

## Why not a Wiki?

[Wikipedia](https://www.wikipedia.org) is _awesome_. As are other domain specific wikis, such as the [ArchWiki](https://wiki.archlinux.org). The Knowledge Library is not meant to be that detailed. The vast majority of content is closer to a mix of "awesome" lists and distillations of topics.

A really great example of this is the Knowledge Library page for [Arch Package Management](https://github.com/weegeekps/knowledge-library/blob/main/System_Administration/Arch/package-management.md). The ArchWiki has a huge amount of [information on pacman](https://wiki.archlinux.org/title/Pacman) and [AUR helpers](https://wiki.archlinux.org/title/AUR_helpers), but there are so many details that using them as a reference guide can sometimes be difficult. In contrast, the intent of the Knowledge Library page on this topic is to have reference with low cognitive complexity.

There is a legitimate argument for putting some of this information out elsewhere. It's a great argument, and I do go out of my way to contribute to Wikis when I can. Unfortunately, the bar for that tends to be significantly higher than the level of content here. When possible, I intend to mirror this information elsewhere.

## Future

As of the last update of this page, I am still slowly transcribing and cleaning up my notes stored in various places. I do not expect this to be done anytime soon. The hardest part is ensuring that each guide is the "right" cognitive load for the reader. I am using tooling to help streamline this, but getting it right does take a bit of iteration for each document.

I do intend to allow others to open PRs to correct errors and fix issues, but also eventually add their own content if desired. Before I allow that, I want to create a guide that helps others understand how to write content that is suitable for this project.

A longer term vision is actually hosting this on a sub-domain of [anmorris.org](@/_index.md). I do not expect this to happen anytime soon, as GitHub's Markdown rendering is more than enough for the moment.
