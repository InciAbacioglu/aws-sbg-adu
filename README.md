# AWS Student Builder Group · ADÜ website

The bilingual (Turkish / English) website of the AWS Student Builder Group at Aydın Adnan Menderes University.

**Live:** [aws-sbg-nine.vercel.app](https://aws-sbg-nine.vercel.app)

![Home page, About section, What We Do section and the bingo card page](docs/site.png)

> **This is a showcase.** The source is private because the site uses AWS brand fonts that can't be redistributed.

## What it does

- **Scroll-driven home page** with pixel-block transitions and brand-style pixel icons
- **Events list** that sorts itself into upcoming and past
- **People bingo**, a phone-friendly card for breaking the ice at meetups
- **Event registration, check-in and attendance certificates** that can be verified with a code, built on the AWS backend
- **Bilingual admin panel** where the team can edit texts, events and photos without touching code

## Built with

- **Next.js 16** with static export, **TypeScript** and **Tailwind CSS 4**
- **GSAP ScrollTrigger** and **Lenis** for scroll animation
- **AWS Amplify Gen 2** (Cognito and S3) for sign-in and content storage

Made by İnci Mercan Abacıoğlu with contributions from the group's team. This is a student community site, not an official AWS product.
