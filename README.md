# Technical Writing Portfolio

Hi👋, I'm IEEE-ie, a computer science student👩‍🎓 learning technical writing for software documentation.

This portfolio collects my documentation samples, style reviews, and before/after rewrites.

## Before & After: Applying the Microsoft Style Guide

I reviewed a project README against the [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice) and revised three sentences.

| Before | After | Why |
| --- | --- | --- |
| `After an order is completed, both users can leave a star rating and earn points.` | `Both users can leave a star rating and earn points after the order is completed.` | I moved the clause to the end so the sentence starts with the actor (Both users), matching the other bullets. |
| `Users can describe what they want to learn in natural language and get matching skills.` | `Users can describe what they want to learn in natural language to get matching skills.` | I replaced "and" with "to" to show purpose, which makes the logic clearer and more direct. |
| `Authorization: Bearer {userId}` | `Authorization: Bearer {token}` | I checked `AuthInterceptor.java` and `TokenUtil.java` and found that the header expects a signed `token`, not a `userId`. |
