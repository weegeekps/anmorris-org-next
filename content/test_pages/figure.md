+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
#
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-License-Identifier: MIT

title = "Figure Test Page"
description = "Test page for figures"
date = 2026-12-13
draft = true
+++

This page tests the figure component styling.

## Basic figure

{% <figure src="/anm-logo.svg" alt="anmorris.org logo"> %}
The official logo of <em>anmorris.org</em>
{% </figure> %}

## Figure without alt-text

{% <figure src="/anm-logo.svg"> %}
The official logo of <em>anmorris.org</em>
{% </figure> %}

## Figure with non-default image styling

{% <figure src="/anm-logo.svg" alt="anmorris.org logo" img_class="w-64"> %}
The official logo of <em>anmorris.org</em>
{% </figure> %}

## Figure with non-default caption styling

{% <figure src="/anm-logo.svg" alt="anmorris.org logo" caption_class="font-semibold"> %}
The official logo of <em>anmorris.org</em>
{% </figure> %}
