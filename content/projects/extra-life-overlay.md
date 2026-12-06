+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
# 
# SPDX-License-Identifier: CC-BY-SA-4.0

title = "Extra Life Overlay"
description = "An overlay for streaming during Extra Life campaigns."
authors = ["Adam N. Morris"]
date = 2026-11-29
weight = 10
+++

{{ <github repo="extra-life-overlay" inline={false} /> }}

Extra Life Overlay is a project I created in 2020 as a dead simple stream overlay for my Extra Life campaigning. These days, Children's Miracle Network Hospitals offers something comparable, but I still prefer mine due to the minimalist nature of it.

## Features

- A small Extra Life logo can be oriented on the left or right side of the screen.
- An animated progress bar shows the amount raised in dollars.
- Progress bar orientation changes based on the logo orientation.
- Visual design based on the 2020 Extra Life website design.

## Technical Specs

I built it using React with Redux Saga and React Spring. This is overkill, but using Sagas makes handling the updates and state easy. Redux and Sagas, at the time, were great and even today I think they're an appropriate tool for many jobs.

One must have feature was I wanted this overlay to require zero installation and no backend for use. It needed to work as static content with the configuration values passed in as URL parameters. That works very well when you're using tools like OBS for streaming.

### Technologies Used

- React
- React Spring
- Redux
- Redux Sagas
- TypeScript

## Future

For a year or two I've played around with rewriting this using Lit and XState. This is primarily due to the pain of maintenance, which has gotten more difficult over the years. Moving to HTML web components through Lit, with XState to handle _all_ of the business logic and state management will likely greatly simplify maintenance tasks. I hope to eventually get this done, but it's low on my personal priority list at the moment. I did have some problems in 2026 with this, so it may become an urgent need soon.
