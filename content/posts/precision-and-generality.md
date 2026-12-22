---
title: "Precision and Generality"
date: 2026-09-16
draft: false
categories: ["Musing"]
tags: ["Reflection", "Career", "AI Workflow"]
---

Something that I didn't do well.

In my internship in Meta's AI co-design group this summer, I was given a task of performance projection for kernels in MoE. The goal is to have the latency estimation of each kernel (operation) and then use them in the inference DAG to construct the end-to-end latency estimation.

A recent challenge I faced was during this Research Scientist internship at Meta: I needed to choose between precision and generality.

An analytical performance model like this is used to guide hardware and software decisions, so it needs to be precise. And to be useful beyond a single device, it also needs to be transferable between different generations of GPUs and even different accelerators.

A common starting point for this kind of task is a roofline model, but it is too simple to capture the behavior of warp execution. Thus, when the kernel is not bounded by compute or memory, a roofline model is not able to model the behavior and becomes less accurate.

The easy choice for me is to add parameters that model that process for each kernel. However, the CTA efficiency of each kernel is not a transferable parameter. If I use more parameters like that, I can certainly get higher accuracy on the latency prediction for the given kernels on a device I can measure, but it will be hard to project to a device that I can't.

This is when I need to choose between precision and generality.

Then I realized there is no single solution to that. That's why I need to be there. An AI model can easily give an accurate model and prediction, but it doesn't deliver a usable answer to the decision makers. I should start with an accuracy-prioritized model and then figure out how to shrink it to generality when needed.

That's the challenge and the lesson I learned from working with AI at Meta.
