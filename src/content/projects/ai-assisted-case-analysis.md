---
title: AI-Assisted Case Discussion for Novice Psychologists
subtitle: An AI that asks questions instead of giving answers
summary: A live case-discussion tool for new psychologists. It talks through a case from cognitive-behavioral, humanistic, or emotion-focused relational angles, and leaves the judgment with the user.
status: Ongoing research
year: 2026–present
organization: NTHU AIFR Lab, National Tsing Hua University
orgLabel: Lab
role: Adjunct Research Assistant / System Designer
cover: /images/projects/aifr-case-discussion-home.png
coverAlt: Landing page of the case-discussion tool, in Chinese, with the line "Bring your case, and let's talk it through"
tags:
  - Human-AI Collaboration
  - Mental Health
  - Human Agency
  - AI-Augmented Professional Practice
featured: true
draft: false
order: 2
links:
  - label: Try the live system (Chinese, no login needed)
    href: https://mentalai-insight.phys.nthu.edu.tw/
---

## What it is

Early-career psychologists often think through a case with a supervisor. This tool is a place to do some of that thinking on your own first. You describe a case, pick the orientation you usually work from, and the system talks it through with you: cognitive-behavioral, humanistic, or emotion-focused and relational. The page says it plainly: it assists, it is not supervision.

<figure>
  <img src="/images/projects/aifr-case-discussion-orientations.png" alt="Start screen where the user enters a nickname and picks one of three therapeutic orientations" loading="lazy" />
  <figcaption>The start screen. Users pick the orientation they normally work from. The system is in Chinese.</figcaption>
</figure>

## Design choices

I interviewed psychology professors about how clinical supervision works and built the conversation around it. The system mostly asks questions and offers a perspective, rather than handing over a conclusion. While building it, we saw that the way a case is first described strongly steers where the AI goes, so the tool helps users notice what they chose to include.

Privacy was designed in from the start. Users sign in with a nickname only, are asked to describe cases in de-identified form, and conversations are not used to train models. The record can be downloaded at the end, and users keep it themselves.

## My role

I led the background research, designed the multi-orientation conversation framework, and built and deployed the first full-stack version on the lab server in July 2026. I have since refined it through interviews and field testing with psychology professors and practicing psychologists. The live version now runs a newer generation backend developed by the lab.

## Current scope

Evaluation with the lab is still ongoing, so this page describes the design rather than results.
