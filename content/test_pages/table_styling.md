+++
# SPDX-FileCopyrightText: 2026 Adam N. Morris
#
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-License-Identifier: MIT

title = "Table Styling"
description = "Test page for all of the icons used on anmorris.org"
date = 2026-12-12
weight = 20
draft = true

[taxonomies]
authors = ["Test Author"]
topics = ["markdown", "test", "zola"]
+++

This tests table styling.

## Table Border

Default table should have borders.

| Column 1 | Column 2 |
| --- | --- |
| Thing 1, Thing 1, Thing 1, Thing 1 | Thing 2, Thing 2, Thing 2, Thing 2 |

## Header Justification

### Default

Should be left justified.

| Column 1 | Column 2 |
| --- | --- |
| Thing 1, Thing 1, Thing 1, Thing 1 | Thing 2, Thing 2, Thing 2, Thing 2 |

### Left

Should be left justified.

| Column 1 | Column 2 |
| :-- | :-- |
| Thing 1, Thing 1, Thing 1, Thing 1 | Thing 2, Thing 2, Thing 2, Thing 2 |

### Center

Should be center justified.

| Column 1 | Column 2 |
| :-: | :-: |
| Thing 1, Thing 1, Thing 1, Thing 1 | Thing 2, Thing 2, Thing 2, Thing 2 |

### Right

Should be right justified.

| Column 1 | Column 2 |
| --: | --: |
| Thing 1, Thing 1, Thing 1, Thing 1 | Thing 2, Thing 2, Thing 2, Thing 2 |
