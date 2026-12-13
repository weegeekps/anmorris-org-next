+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
#
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-License-Identifier: MIT

title = "Icons Test Page"
description = "Test page for all of the icons used on anmorris.org"
date = 2026-12-12
weight = 20
draft = true
+++

This tests quote styling.

## No citation

{% <quote author="Bjarne Stroustrup"> %}
I have always wished for my computer to be as easy to use as my telephone; my wish has come true because I can no longer figure out how to use my telephone.
{% </quote> %}

## Citation with no URL

{% <quote author="Arthur C. Clarke" citation="Profiles of the future: an inquiry into the limits of the possible (Rev. ed.)"> %}
Any sufficiently advanced technology is indistinguishable from magic.
{% </quote> %}

## Citation with URL

{% <quote author="R. Callon" citation="RFC 1925: The Twelve Networking Truths" citation_url="https://www.rfc-editor.org/info/rfc1925/"> %}
With sufficient thrust, pigs fly just fine. However, this is not necessarily a good idea. It is hard to be sure where they are going to land, and it could be dangerous sitting under them as they fly overhead.
{% </quote> %}
