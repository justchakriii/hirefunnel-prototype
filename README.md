# HireFunnel · Clickable prototype

**Live demo:** https://justchakriii.github.io/hirefunnel-prototype/

HireFunnel is a context-aware resume and video screening tool. AI reads each PDF resume in context, ranks candidates against the job, then checks the top candidates' video resumes: any AI trace in the video's file data rejects the profile, and the rest are transcribed and scored on what they say. The hiring team gets a ranked shortlist where every score has a reason.

This prototype covers the four key moments from the user journey map:

| Screen | Moment | Features shown |
|---|---|---|
| 1 · Candidate: Apply | M1, M2 | Resume + video upload, video guidance (F-38), AI notice and consent (F-06) |
| 2 · Recruiter: Ranking | M3 | Scores with reasons (F-12), AI-trace rejections with the exact tag, override with a required reason (F-28), audit log (F-33), bias check (F-36) |
| 3 · Hiring manager: Shortlist | M4 | Rank, final / resume / video scores and top reason at a glance (F-24) |
| 4 · Candidate profile | M4 | Resume evidence, transcript quotes, AI-check result, Interview / Reject with a note (F-25, F-26) |

**Try this:** submit an application · open Fatima Sheikh (low keyword score, high contextual score) · add Arjun Patel to the shortlist with a reason · send the shortlist · decide on a candidate and see it in the audit log.

Scoring: resume = 40% keyword + 60% contextual AI · final = 50% resume + 50% video.

Direct links: `#apply`, `#recruiter`, `#manager`, `#profile`. Add `?notes=off` to hide the purple annotation tags.

*Portfolio project. Companies, people and applications are fictional. One self-contained HTML file, no build step.*
