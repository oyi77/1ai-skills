# 1ai-skills Structure

Auto-generated from `SKILLS.json`. Last generated: `python3 scripts/generate-structure.py`

---

## Overview

**1472 skills** across **20 categories**.

---

## Category Index

- [agents](../agents/_index.md) — 16 skills
- [automation](../automation/_index.md) — 24 skills
- [content](../content/_index.md) — 116 skills
- [corporate](../corporate/_index.md) — 14 skills
- [core](../core/_index.md) — 53 skills
- [cybersecurity](../cybersecurity/_index.md) — 810 skills
- [data](../data/_index.md) — 8 skills
- [development](../development/_index.md) — 108 skills
- [devops](../devops/_index.md) — 32 skills
- [financial](../financial/_index.md) — 19 skills
- [integrations](../integrations/_index.md) — 29 skills
- [marketing](../marketing/_index.md) — 46 skills
- [mcp](../mcp/_index.md) — 17 skills
- [meta](../meta/_index.md) — 14 skills
- [mindset](../mindset/_index.md) — 55 skills
- [operations](../operations/_index.md) — 20 skills
- [productivity](../productivity/_index.md) — 10 skills
- [research](../research/_index.md) — 38 skills
- [sales](../sales/_index.md) — 15 skills
- [trading](../trading/_index.md) — 28 skills

---

## Skills by Category

### Agents (agents/)

_Total: 16 skills_

Browse in [`agents/_index.md`](../agents/_index.md).

- [agent-alignment-audit](../agents/agent-alignment-audit/) — Use when conducting independent operational alignment and assurance audits of AI agents before deployment. Inspects agent behavior across 10 critical failure modes including tool boundaries, privilege escalation resistance, destructive action gates, prompt injection, cross-user data leakage, and silent failure masking.
  `agent-audit` `operational-alignment` `assurance` `safety-testing` `red-teaming`

- [agent-debug-loop](../agents/agent-debug-loop/) — Use when an agent run fails repeatedly, consumes tokens without progress, loops on the same tools, or drifts away from the intended task. Structured self-debugging workflow using capture, diagnosis, contained recovery, and introspection reports.
  `debugging` `agent-harness` `context-management` `loop-detection` `self-improvement`

- [autonomous](../agents/autonomous/) — Use when five specialized autonomous agents (code, deploy, planning, research, review) working as a coordinated pipeline. From spec to shipped code with automated planning, research, review, and deployment gates. Use when working with autonomous agents.
  `agent` `ai-agent` `automation` `orchestration` `autonomous`

- [code-agent](../agents/autonomous/code-agent/) — Use when implementing features from specs — reads requirements, writes code with tests, iterates until verification passes.
  `agent` `ai-agent` `automation` `code` `autonomous`

- [code-research](../agents/research/code-research/) — Use when produce structured understanding of unfamiliar codebases — architecture, data flows, dependencies, and conventions. Use when joining a new project, tracing feature implementations, or mapping system architecture.
  `ai-agent` `automation` `code` `orchestration` `research`

- [coding](../agents/coding/) — Use when five specialized coding agents (linter, perf, refactor, security, test) that enforce quality gates across the development lifecycle. From lint enforcement through performance profiling, refactoring, security auditing, and test coverage. Use when working with coding agents.
  `agent` `ai-agent` `automation` `coding` `linter`

- [deploy-agent](../agents/autonomous/deploy-agent/) — Use when ship code through controlled pipeline with verification gates and rollback plans.
  `agent` `ai-agent` `automation` `deploy` `autonomous`

- [linter-agent](../agents/coding/linter-agent/) — Use when detecting and fixing code style violations, enforcing project conventions, ensuring consistent formatting.
  `agent` `ai-agent` `automation` `linter` `coding`

- [market-research-agent](../agents/research/market-research-agent/) — Use when analyze markets, competitors, user segments, and trends to produce evidence-based business intelligence. Use when evaluating market opportunities, pricing strategy research, or due diligence for investments. Use when analyzeing markets, competitors, user segments, and trends to produce evidence-based.
  `agent` `ai-agent` `automation` `market` `orchestration`

- [perf-agent](../agents/coding/perf-agent/) — Use when measure before optimizing, target actual bottlenecks proven by profiling, verify with benchmarks.
  `agent` `ai-agent` `automation` `perf` `coding`

- [planning-agent](../agents/autonomous/planning-agent/) — Use when decompose complex tasks into executable steps with dependencies, risk assessment, and verification criteria.
  `agent` `ai-agent` `automation` `planning` `autonomous`

- [refactor-agent](../agents/coding/refactor-agent/) — Use when restructure code to improve readability, maintainability, extensibility without changing external behavior.
  `agent` `ai-agent` `automation` `refactor` `coding`

- [research-agent](../agents/autonomous/research-agent/) — Use when investigating topics deeply with cross-referenced sources and producing evidence-backed findings.
  `agent` `ai-agent` `automation` `research` `autonomous`

- [review-agent](../agents/autonomous/review-agent/) — Use when reading code changes with adversarial intent to find bugs, security holes, logic errors, and performance traps.
  `agent` `ai-agent` `automation` `review` `autonomous`

- [security-agent](../agents/coding/security-agent/) — Use when bug bounty hunter and security auditor. Finds vulnerabilities before they find production.
  `agent` `ai-agent` `automation` `security` `coding`

- [test-agent](../agents/coding/test-agent/) — Use when writing comprehensive test suites covering happy paths, error paths, edge cases, and integration points.
  `agent` `ai-agent` `automation` `test` `coding`

### Automation (automation/)

_Total: 24 skills_

Browse in [`automation/_index.md`](../automation/_index.md).

- [agent-reach-channels](../automation/scrapers/agent-reach-channels/) — Use when multi-platform e-commerce and messaging channel extraction (Shopee, TikTok Shop, WeChat)
  `ecommerce` `scraping` `agent-reach` `shopee` `tiktok`

- [bots](../automation/bots/) — Use when multi-platform bot automation hub — Telegram, Twitter/X, and WhatsApp bots for automated engagement, content distribution, and revenue generation.
  `automation` `bots` `telegram` `twitter` `whatsapp`

- [clawild-moltbook](../automation/clawild-moltbook/) — Use when autonomous crypto intelligence agent for Moltbook — blockchain analysis, social sentiment tracking, and real-time alpha detection. Use when working with clawild moltbook.
  `ai-agent` `automation` `clawild` `crypto` `moltbook`

- [content-publisher](../automation/content-publisher/) — Use when automating drafting and publishing articles to Substack and Medium with SEO optimization, editorial calendars, and cross-platform distribution.
  `automation` `content` `productivity` `publisher` `seo`

- [flip-app](../automation/flip-app/) — Operate the Flip Android app (id.flip, Indonesian money-transfer app) over adb — read transaction history and detail screens as payment evidence, navigate transfer/top-up flows, and map screens safely. Use when verifying a Flip disbursement, checking Flip transaction status, reading Flip mutasi/history, or preparing a Flip transfer. Read-only by default; money movement only on explicit owner authorization.
  `adb` `android` `automation` `device-control` `flip`

- [flowise-builder](../automation/flowise-builder/) — Use when flowise visual LLM workflow builder — drag-drop chatflows, API endpoints, document loaders, tools. Use when working with flowise builder.
  `api` `automation` `builder` `flowise` `productivity`

- [job-hunter](../automation/job-hunter/) — Use when autonomous job hunting agent with state tracking, tailored applications, ATS optimization, and multi-platform search across LinkedIn, Indeed, and Glassdoor. Use when working with job hunter.
  `ai-agent` `automation` `hunter` `job` `productivity`

- [joko-moltbook](../automation/joko-moltbook/) — Use when queue-driven Moltbook posting agent with deduplication, idempotent operations, exponential backoff retries, and real-time monitoring. Use when working with joko moltbook.
  `ai-agent` `automation` `joko` `moltbook` `monitoring`

- [krom-app](../automation/krom-app/) — Operate the Krom Android app (com.krom.android, Krom bank app) over adb — read Riwayat Transaksi (mutasi) and Detail Transaksi as payment evidence, navigate transfer/topup menus, and detect logged-out state. Use when verifying a bank transfer landed in Krom, checking Krom mutasi, or preparing a Krom transfer. Read-only by default; money movement only on explicit owner authorization.
  `adb` `android` `automation` `bank` `device-control`

- [lakefs-versioning](../automation/lakefs-versioning/) — Use when lakeFS data versioning — Git-like branching for data lakes, atomic commits, time travel, CI/CD. Use when working with lakefs versioning.
  `automation` `lakefs` `productivity` `versioning` `workflow`

- [make-scenarios](../automation/make-scenarios/) — Use when make.com scenario automation — modules, routes, filters, error handlers, data stores, webhooks. Use when working with make scenarios.
  `automation` `make` `productivity` `scenarios` `webhook`

- [moltbook-interact](../automation/moltbook-interact/) — Use when automating Moltbook engagement — content posting, community management, sentiment-aware replies, and account growth at scale.
  `automation` `interact` `moltbook` `productivity` `workflow`

- [mybca-app](../automation/mybca-app/) — Operate the myBCA Android app (com.bca.mybca.omni.android, BCA bank app) over adb — read mutasi (Account Transactions) and Activity history as payment evidence, navigate transfer/payment menus, and detect session expiry. Use when verifying a bank transfer landed in BCA, checking BCA mutasi, or preparing a BCA transfer. Read-only by default; money movement only on explicit owner authorization.
  `adb` `android` `automation` `bank` `bca`

- [n8n-workflows](../automation/n8n-workflows/) — Use when n8n workflow automation — nodes, triggers, expressions, credentials, webhooks, error handling. Use when working with n8n workflows.
  `automation` `n8n` `productivity` `webhook` `workflow`

- [phone-harness](../automation/phone-harness/) — Use when an agent needs to control a real phone — iPhone via Mac iPhone Mirroring or Android via adb (open apps, tap, type, swipe, OCR the screen). Android path runs on this Linux workstation (adb), targets phonefarm devices. iOS path needs macOS + iPhone Mirroring. Use for phonefarm device debugging, OTP/2FA flows, or one-off device QA when adapters don't cover the flow.
  `adb` `android` `automation` `device-control` `ocr`

- [pipedream-workflows](../automation/pipedream-workflows/) — Use when pipedream serverless workflows — triggers, code steps, pre-built actions, data stores, HTTP. Use when working with pipedream workflows.
  `automation` `pipedream` `productivity` `workflow` `workflows`

- [postai-automation](../automation/postai-automation/) — Use when automating TikTok and Instagram video creation from product images using POST AI — generates dozens of captioned, voiced-over variants for affiliate and e-commerce marketing.
  `automation` `postai` `productivity` `video` `voice`

- [postbridge-social-manager](../automation/postbridge-social-manager/) — Use when multi-platform social media posting, scheduling, analytics, and media management via PostBridge API for TikTok, Instagram, X, LinkedIn, and Facebook. Use when working with postbridge social manager.
  `api` `automation` `manager` `postbridge` `productivity`

- [scrapers](../automation/scrapers/) — Use when data extraction hub — content monitoring, price tracking, web scraping, and social listening for competitive intelligence, market research, and automated revenue generation.
  `automation` `scrapers` `content-monitor` `price-tracker` `smart-scraper`

- [telegram-userbot](../automation/telegram-userbot/) — Use when full MTProto control of Telegram account via Telethon. DM, Voice Note, Call, Video Call, Group/Channel management, member scraping, bot cloning, outreach automation, broadcast, CRM tracking, content reposting, scheduled messaging, webhook triggers. Use for all Telegram automation as a real user (not bot API).
  `api` `automation` `productivity` `telegram` `userbot`

- [voice-ai-agent](../automation/voice-ai-agent/) — Use when aI voice agent for handling incoming calls, appointment scheduling, lead qualification, and 24/7 customer service without human intervention. Use when working with voice ai agent.
  `agent` `ai-agent` `automation` `productivity` `voice`

- [workflow-builder](../automation/workflow-builder/) — Use when building and automating business workflows with Notion task tracking, Slack notifications, Kanban boards, and cross-functional process orchestration.
  `automation` `builder` `notion` `productivity` `slack`

- [workflows](../automation/workflows/) — Use when workflow automation hub — cron scheduling, IFTTT triggers, n8n visual builder, webhook routing, and self-hosted Zapier alternatives for zero-vendor-lock-in automation.
  `automation` `workflows` `cron` `ifttt` `n8n`

- [zapier-patterns](../automation/zapier-patterns/) — Use when zapier automation patterns — triggers, actions, filters, formatters, paths, code steps. Use when working with zapier patterns.
  `api` `automation` `patterns` `productivity` `workflow`

### Content (content/)

_Total: 116 skills_

Browse in [`content/_index.md`](../content/_index.md).

- [accessibility-audit](../content/accessibility-audit/) — Use when WCAG compliance audit — semantic HTML, ARIA, keyboard navigation, color contrast, and screen reader testing.
  `accessibility` `audit` `compliance` `content-creation` `digital-content`

- [ai-newsletter](../content/ai-newsletter/) — Use when building and monetizing AI-powered email newsletters. Curate content, automate writing, and grow paid subscriptions. Generate $1K-20K/month.
  `content-creation` `digital-content` `email` `media` `newsletter`

- [ai-podcast](../content/ai-podcast/) — Use when creating and automating AI-powered podcasts. Generate episodes from topics, URLs, or documents with multiple AI hosts. Build audience and monetize through sponsorships.
  `content-creation` `digital-content` `media` `podcast`

- [ant-design](../content/ant-design/) — Use when ant Design React component library — enterprise UI, forms, tables, charts, theming, ProComponents.
  `ant` `content-creation` `design` `digital-content` `media`

- [anti-slop-frontend](../content/anti-slop-frontend/) — Use when anti-slop frontend framework for AI agents. Enforces better layout, typography, motion, and spacing to counter generic AI-generated boilerplate UIs. Use when building frontend, countering generic AI UIs, need distinctive visual design, image-to-code pipeline.
  `frontend` `design` `ui` `anti-slop` `taste`

- [audio-reactive-animation](../content/audio-reactive-animation/) — Use when syncing animation to audio — BPM/onset detection with librosa, word-level subtitles via WhisperX-class ASR, frame-accurate mapping into Remotion or HyperFrames, and final FFmpeg encode. Use for beat-synced cuts, music visualizers, karaoke captions, and podcast clips.
  `audio` `animation` `beat-sync` `librosa` `whisperx`

- [auto-clipper](../content/video/auto-clipper/) — Use when automatically clip long videos into short, engaging highlights for TikTok, Reels, and YouTube Shorts. Auto-detects scene changes, audio energy peaks, and transitions to create viral clips with professional quality.
  `auto` `clipper` `video` `shorts` `reels`

- [awwwards-quality-sites](../content/awwwards-quality-sites/) — Use when designing or building a distinctive, award-caliber website with strong art direction, polished interaction, and production-ready responsive behavior. Covers creative direction, visual hierarchy, motion, accessibility, performance, and quality assurance.
  `web-design` `frontend` `art-direction` `interaction-design` `accessibility`

- [b-roll-finder](../content/video/b-roll-finder/) — Use when find relevant B-roll and stock footage by analyzing script content with semantic search. Match video meaning to text instead of random selection. Use when sourcing stock footage, finding B-roll clips, or matching visuals to narration.
  `video` `semantic-search` `b-roll` `stock-footage` `ai`

- [banner-design](../content/banner-design/) — Use when designing banners for social media, ads, web, or print. Banner design for social media, ads, web, print. 22 art direction styles, exact platform sizes, safe zones, export workflow. Use when creating banners, covers, headers for Facebook, Twitter, LinkedIn, YouTube, Instagram, Google Ads, website hero.
  `banner` `design` `social-media` `ads` `cover`

- [better-accessibility](../content/better-accessibility/) — Use when reviewing or fixing keyboard focus, ARIA, accessible names, forms, screen-reader announcements, motion, or zoom against WCAG 2.2 requirements.
  `accessibility` `a11y` `wcag` `aria` `keyboard`

- [better-colors](../content/better-colors/) — Use when building or auditing color systems, generating palettes, naming semantic tokens, converting color formats, or measuring contrast ratios.
  `colors` `palette` `tokens` `contrast` `oklch`

- [better-interface](../content/better-interface/) — Use when conducting a cross-discipline interface review across accessibility, layout, writing, typography, color, and UI polish to produce a ranked findings report.
  `interface-review` `design-review` `ui-audit` `cross-discipline`

- [better-layout](../content/better-layout/) — Use when setting grouping, alignment, reading order, responsive structure, or ensuring layouts hold up when resized, translated, or mirrored.
  `layout` `grid` `flexbox` `spacing` `responsive`

- [better-typography](../content/better-typography/) — Use when setting or reviewing type scale, spacing, font features, wrapping, truncation, punctuation, or text rendering for interfaces.
  `typography` `type-scale` `fonts` `text` `readability`

- [better-ui](../content/better-ui/) — Use when polishing surfaces, icons, motion, border radius, optical alignment, shadows, icon states, or animations with exact values.
  `ui` `polish` `motion` `icons` `surfaces`

- [better-writing](../content/better-writing/) — Use when writing or reviewing interface copy including labels, errors, empty states, confirmations, or ensuring copy matches product voice and guides users.
  `writing` `ux-writing` `copy` `microcopy` `content`

- [brag](../content/brag/) — Use when turning a finished project, repo, or website into a short, shareable launch video with music, motion, and share copy. Use when the user says "let's brag", "make a launch video for this", "turn this project into a video", or wants to promote what they built. Distilled from latent-spaces/brag: reads the project or live site, plans a 15-25s hook-first storyboard, then renders via HyperFrames or a portable FFmpeg pipeline.
  `launch-video` `brag` `hyperframes` `marketing` `video`

- [brand](../content/brand/) — Use when brand voice, visual identity, messaging frameworks, asset management, brand consistency. Activate for branded content, tone of voice, marketing assets, brand compliance, style guides.
  `brand` `identity` `voice` `messaging` `assets`

- [break](../content/break/) — Use when stress-testing a component under every scenario it can reach on a temporary page to find edge cases and failures.
  `testing` `components` `stress-test` `edge-cases`

- [build-design](../content/build-design/) — Use when building UI from a Figma file or design image to match the design using the project's existing tokens and components.
  `figma` `design-to-code` `implementation` `ui-build`

- [canvas-design](../content/canvas-design/) — Use when design visual art and graphics using HTML5 Canvas, p5.js, or SVG. Create generative art, data visualizations, diagrams, and interactive graphics. Use when designing visual art and graphics using html5 canvas, p5.js, or.
  `design` `canvas` `graphics` `visualization` `generative-art`

- [chakra-ui](../content/chakra-ui/) — Use when chakra UI React component library — theming, responsive styles, color mode, component composition.
  `chakra` `content-creation` `digital-content` `media`

- [clay-art-video-generator](../content/video/clay-art-video-generator/) — Use when creating claymation / plasticine stop-motion style short-form video (TikTok, Reels, Shorts) — frame-by-frame workflow using Blender or Stop Motion Studio, covering sculpt, rig, shoot, and export for 9:16 vertical.
  `clay` `claymation` `stop-motion` `video` `tiktok`

- [comment-reply-manager](../content/comment-reply-manager/) — Use when monitoring TikTok/Instagram comments — classify intent, auto-reply to FAQs, and DM high-intent commenters with LYNK affiliate links. Converts comment engagement into tracked affiliate sales.
  `comment` `reply` `affiliate` `lynk` `tiktok`

- [company-handbook](../content/company-handbook/) — Use when coordinating cross-director work across the 1ai business kingdom. Defines shared brand standards, handoff protocols, and escalation paths.
  `company` `handbook` `coordination` `directors` `brand`

- [content-director](../content/content-director/) — Use when orchestrating content production across the 1ai business kingdom. Manages video, image, copywriting, and content operations.
  `content` `director` `orchestrator` `creative` `strategy`

- [content-factory](../content/factory/) — Use when building all-in-one YouTube content — full videos from prompts, vertical Shorts from text, or clipping long videos into Shorts. Uses free tools (ffmpeg, edge-tts, Pexels).
  `youtube` `shorts` `video` `content-creation` `edge-tts`

- [content-kingdom](../content/kingdom/) — Use when content Kingdom Orchestrator — the BRAIN that coordinates all 12 content phases. Sequences research → plan → script → create → review → schedule → post → engage → analyze → optimize → repurpose → scale.
  `content` `automation` `tiktok` `instagram` `postbridge`

- [content-planner-auto](../content/planner-auto/) — Use when auto-generate 30-day content calendars with pillar rotation, platform-optimized timing, multi-account rotation, seasonal Indonesian events, and PostBridge batch scheduling.
  `auto` `content` `content-creation` `digital-content` `media`

- [daisyui-components](../content/daisyui-components/) — Use when daisyUI component library for Tailwind — themed components, colors, responsive, dark mode.
  `components` `content-creation` `daisyui` `digital-content` `media`

- [design](../content/design/) — Use when creating brand identity, design tokens, UI styling, logo generation (55 styles, Gemini or Atlas Cloud AI), corporate identity programs (50 deliverables, CIP mockups), HTML presentations (Chart.js), banner design (22 styles, social/ads/web/print), icon design (15 styles, SVG), or social photos (HTML→screenshot, multi-platform).
  `design` `logo` `cip` `brand` `banner`

- [design-md](../content/design-md/) — Use when creating, auditing, or applying a DESIGN.md specification file for a project to guide AI coding agents in generating visually consistent UI matching specific brand aesthetics, design tokens, typography, and component patterns.
  `design-system` `design-md` `design-tokens` `ui-guidance` `agent-instructions`

- [design-system](../content/design-system/) — Use when working with design tokens, systematic design, or brand-compliant presentations — token architecture, component specifications, and slide generation. Three-layer tokens (primitive→semantic→component), CSS variables, spacing/typography scales, component specs, strategic slide creation.
  `design-system` `tokens` `css-variables` `component-specs` `slides`

- [design-taste](../content/design-taste/) — Use when building a UI and need to ground taste in real products — query Kage MCP for screenshots and layout prompts of comparable apps, then synthesize a design brief before writing code. Use when "design a site like X", "UI in the spirit of Y", or "what should this look like" — a taste-first research layer for agents, not a template gallery.
  `design` `ui` `taste` `inspiration` `research`

- [digital-real-estate](../content/digital-real-estate/) — Use when building and managing a portfolio of niche content sites that generate affiliate and AdSense revenue with AI handling research, writing, SEO, and updates.
  `content-creation` `digital` `digital-content` `estate` `media`

- [document-creator](../content/document-creator/) — Use when creating, editing, and generating Office documents programmatically — Word, PowerPoint, Excel, and PDF. One interface for all document formats with shared methodology.
  `documents` `office` `docx` `pptx` `xlsx`

- [emil-design-skills](../content/emil-design-skills/) — Use when collection of 8 design engineering skills by Emil Kowalski (Vercel, Linear) — animation standards, UI craft, Apple design principles, library selection, and prototyping. Based on years of production experience. Use when the user asks about UI polish, animation decisions, or wants to audit/improve interface motion.
  `design` `animation` `ui` `motion` `css`

- [explain-interface](../content/explain-interface/) — Use when explaining how a website, visual effect, or animation was built from a live URL or screenshot.
  `reverse-engineering` `analysis` `explain`

- [faceless-youtube](../content/video/faceless-youtube/) — Use when creating and automating faceless YouTube channels using AI-generated scripts, TTS voiceovers, stock footage, and automated publishing workflows with zero on-camera presence.
  `content` `video` `faceless` `youtube` `automation`

- [font-forensics](../content/font-forensics/) — Use when identifying a typeface from a logo or screenshot and choosing a license-safe replacement — evidence tiers, visual comparison, webfont licensing checks, and fallback stacks. Use for font matching, logo typography audits, and accessible typography specs.
  `typography` `fonts` `logo` `licensing` `accessibility`

- [frontend-design](../content/frontend-design/) — Use when designing frontend systems — component architecture, Tailwind mastery, visual hierarchy, and responsive layouts. Covers design-system patterns, component composition, and responsive implementation.
  `content-creation` `design` `digital-content` `frontend` `media`

- [gemini-image-generator](../content/gemini-image-generator/) — Use when generating professional posed product images for e-commerce using Gemini AI with optimized prompts
  `content-creation` `digital-content` `gemini` `generator` `image`

- [geminigen-ai](../content/geminigen-ai/) — Use when choosing which media-generation provider/model to route a request to — image, video, or TTS — and applying failover + cost discipline. Conceptual router; concrete API calls live in the linked sibling skills.
  `api` `image-generation` `video-generation` `tts` `provider`

- [hallmark](../content/hallmark/) — Use when designing, building, redesigning, or auditing websites and web pages that refuse to look AI-generated. Enforces anti-AI-slop design rules, non-waivable floor constraints, tokenized design systems, 48 curated themes/materials, and automated sloplint verification.
  `design` `anti-slop` `ui` `frontend` `css`

- [humanizer](../content/humanizer/) — Use when transforming AI-generated text into natural, human-sounding prose — rewriting out robotic patterns, filler transitions, and symmetrical sentence structures while preserving meaning and facts.
  `writing` `editing` `humanizer` `tone` `style`

- [humanizer-zh](../content/humanizer-zh/) — Use when removing AI writing痕迹 from Chinese text to make it sound more natural and human-written.
  `content-creation` `digital-content` `humanizer` `media`

- [hyperframes-changelog-video](../content/hyperframes-changelog-video/) — Use when turning a weekly changelog markdown into a branded video. Turn a weekly changelog .md into a finished branded changelog video using HyperFrames. Use when the user provides a changelog/digest markdown and wants the weekly video, or says 'changelog video'. Self-contained — fonts, background, lexicon, and scripts ship in the skill. Produces square 1080, ~45-60s videos with animated brand mock-UIs.
  `hyperframes` `changelog` `video` `branded-content` `digest`

- [hyperframes-cut-the-curve](../content/hyperframes-cut-the-curve/) — Use when authoring any transition, text-beat handoff, or kinetic text entry in HyperFrames videos — the transition technique catalog: five velocity-matched SEAMS (zoom-through, inverse zoom-through, cut-the-curve, waterfall cut, rack-focus blur-cut) plus in-scene techniques (waterfall entry, nudge curve). Covers partial-travel velocity matching, Z scale-sign rule, size-scaled blur, the 10/65/25 slide ratio, and the 2-3 transition budget.
  `hyperframes` `transitions` `animation` `cut-the-curve` `zoom-through`

- [hyperframes-embedded-captions](../content/hyperframes-embedded-captions/) — Use when adding captions or subtitles to talking-head or launch videos. Add captions/subtitles to talking-head or launch videos using HyperFrames. Use when the user wants embedded captions, verbatim caption rails, or cinematic text behind the subject. Covers the drop/rail/embed caption model, the overlay law (captions are NOT a reserved band), matte occlusion for embedded climaxes, and word-timestamp alignment from TTS output.
  `hyperframes` `captions` `subtitles` `talking-head` `overlay`

- [hyperframes-faceless-explainer](../content/hyperframes-faceless-explainer/) — Use when turning text (article, notes, topic) into a faceless explainer video. Turn arbitrary text — an article, notes, a topic, a brief — into a faceless explainer video using HyperFrames. Use when the user wants a topic explainer, concept breakdown, how-to, or listicle with no product/website to capture. Every visual is invented per scene (typography, abstract graphics, diagrams, data-viz). Not a video built from a website (use hyperframes-product-launch-video).
  `hyperframes` `explainer` `faceless` `education` `concept`

- [hyperframes-general-video](../content/hyperframes-general-video/) — Use when any HyperFrames video brief that does not fit a specific template. The fallback HyperFrames workflow for anything that doesn't fit other skills — longer multi-scene pieces, brand/sizzle reels, title cards, static loops, freeform compositions. Input- and length-agnostic. Also the home of companion mode (co-create with the full toolbox). Use when no other HyperFrames skill matches, or when the user wants a freeform video.
  `hyperframes` `general-video` `freeform` `sizzle-reel` `title-card`

- [hyperframes-motion-graphics](../content/hyperframes-motion-graphics/) — Use when creating short, unnarrated design-led motion graphics under 10s. Create short, unnarrated, design-led motion graphics (~under 10s) using HyperFrames. Use when the user wants kinetic type, stat/chart hits, logo stings, lower-thirds, animated tweets/headlines, or transparent overlay motion graphics. MP4 or transparent overlay output. Teaches seek-safe keyframe authoring and the 2-3 transition budget rule.
  `hyperframes` `motion-graphics` `animation` `kinetic-type` `lower-third`

- [hyperframes-music-to-video](../content/hyperframes-music-to-video/) — Use when turning a music track into a beat-synced video with lyrics or slides. Turn a music track into a beat-synced HyperFrames video — lyric, slideshow, or kinetic promo. Use when the user provides an audio file, a video to pull audio from, or a mood brief for generated music. Music drives pacing. Teaches beat-map extraction, section-based scene planning, and audio-reactive visuals.
  `hyperframes` `music` `beat-sync` `lyric-video` `slideshow`

- [hyperframes-oversized-cursor](../content/hyperframes-oversized-cursor/) — Use when applying the oversized macOS cursor technique in HyperFrames videos. House-style oversized macOS cursor technique for HyperFrames videos. Use when a scene involves cursors, pointer-led action, kicking off a UI scene, igniting a morph/transition/typing with a click, or when a scene reads as static/dead/stale and needs motion to carry the eye. Covers cursor size/look, off-screen entry law, tip-targeting, click-ignition, and cross-scene handoff.
  `hyperframes` `cursor` `motion` `click-ignition` `eye-carrier`

- [hyperframes-pr-to-video](../content/hyperframes-pr-to-video/) — Use when turning a GitHub pull request into a changelog or feature-reveal video. Turn a GitHub pull request into a changelog, feature-reveal, fix, or refactor explainer video using HyperFrames. Use when the user provides a PR URL, owner/repo#N ref, or says 'this PR'. Reads diff via gh CLI, visualizes code changes as animated diffs with narration. Teaches diff parsing, change visualization, and technical storytelling.
  `hyperframes` `pr-to-video` `changelog` `github` `code-diff`

- [hyperframes-product-launch-video](../content/hyperframes-product-launch-video/) — Use when creating product launch videos from a URL, brief, or script. Create product launch videos from a URL, brief, or script using HyperFrames (HTML→MP4). Use when the user wants a product launch video, site tour, social clip featuring a product's own visuals, or marketing/promoting a product. Up to ~3 min (sweet spot 30-90s). Teaches the HyperFrames production loop: plan → write HTML → wire seekable animations → add media → lint → preview → render.
  `hyperframes` `video` `product-launch` `html-to-video` `animation`

- [hyperframes-seam-craft](../content/hyperframes-seam-craft/) — Use when assembling scene-to-scene seams in HyperFrames video timelines. Render-correctness doctrine for scene-to-scene seams in HyperFrames videos. Use when assembling the master timeline, when a white flash appears at a cut, when reasoning about transition opacity dips, or when verifying render-side mechanics of overlapping scene wrappers. Covers the opaque stage-ground white-flash guard, injector overlap mechanics, template placeholders, and the ping-pong track reassignment.
  `hyperframes` `seams` `transitions` `render-correctness` `white-flash`

- [hyperframes-slideshow](../content/hyperframes-slideshow/) — Use when building a presentation, pitch deck, or interactive deck as video. Build a presentation, pitch deck, or interactive deck using HyperFrames. Use when the user wants slides with fragment reveals, branching navigation, hotspot links, or presenter mode. Output is a navigable deck, not a rendered MP4. Teaches slide-as-scene composition, fragment timing, and deck navigation patterns.
  `hyperframes` `slideshow` `presentation` `pitch-deck` `slides`

- [hyperframes-talking-head-recut](../content/hyperframes-talking-head-recut/) — Use when packaging an existing talking-head, interview, or podcast video. Package an existing talking-head / interview / podcast video with timed, designed graphic overlays using HyperFrames. Use when the user wants kinetic titles, lower-thirds, data callouts, pull-quotes, side panels, or picture-in-picture on top of existing footage. The clip plays untouched underneath. Not plain subtitles (use hyperframes-embedded-captions).
  `hyperframes` `talking-head` `graphic-overlays` `lower-thirds` `data-callouts`

- [image-director](../content/image-director/) — Use when managing visual design production across image skills. Delegates to logo, icon, banner, UI/UX, and brand design systems.
  `image` `director` `orchestrator` `design` `logo`

- [image-gen](../content/image-gen/) — Use when aI image generation — Stable Diffusion, Midjourney, DALL-E, ComfyUI. Prompt engineering for images, inpainting, outpainting, ControlNet.
  `content-creation` `digital-content` `gen` `image` `media`

- [impeccable](../content/impeccable/) — Use when designing, redesigning, shaping, critiquing, auditing, polishing, animating, or hardening frontend interfaces: websites, dashboards, SaaS apps, mobile screens. Enforces 24 design commands, PRODUCT.md/DESIGN.md artifacts, 4 surface modes (Persuade, Operate, Read, Experience), and strict craft floor against generic AI slop.
  `design` `frontend` `ui` `ux` `design-system`

- [interface-review](../content/interface-review/) — Use when reviewing a branch, pull request, or uncommitted changes for interface problems introduced or regressed across accessibility, layout, writing, typography, color, and UI.
  `code-review` `pr-review` `interface-audit`

- [larry-playbook](../content/larry-playbook/) — Use when running an autonomous AI agent that researches, generates, and iterates viral short-form TikTok content using the locked-architecture formula — hourly trend research, hook templates, A/B testing, and data-driven doubling-down.
  `ai-agent` `tiktok` `viral` `slideshow` `hooks`

- [living-story-web](../content/living-story-web/) — Use when building immersive websites with living manhwa, interactive comics, articulated character or object animation, and scroll-directed storytelling — for requests like "make this feel like a live comic" or "make the character follow scrolling." Adapt to the current project and preserve its core functionality. Do not use for routine UI edits or standalone illustrations.
  `web-design` `interactive-storytelling` `animation` `manhwa` `scroll-animation`

- [manim-math-animation](../content/manim-math-animation/) — Use when producing programmatic math, science, or geometry animations with Manim — Scene structure, Mobject transforms, .animate syntax, LaTeX prerequisites, CLI render modes, and output verification. Use for explainers, proofs, and formula visualizations.
  `manim` `math` `animation` `python` `latex`

- [marketing-director](../content/marketing-director/) — Use when managing all marketing activities across the 1ai business kingdom. Delegates paid ads, content, email, social, SEO, and analytics.
  `marketing` `director` `orchestrator` `growth` `advertising`

- [material-ui](../content/material-ui/) — Use when material UI (MUI) React components — theming, styled engine, data grid, date pickers, icons.
  `content-creation` `digital-content` `material` `media`

- [minimalist-design](../content/minimalist-design/) — Use when applying Dieter Rams' "less but better" approach to product and UI design — stripping a design down to its essentials using the 10 Principles of Good Design, with a concrete audit checklist.
  `design` `minimalism` `dieter-rams` `product-design` `ui`

- [monetization-strategist](../content/monetization-strategist/) — Use when turn content into revenue — newsletter businesses, YouTube automation, affiliate sites, digital product creation, funnel design, audience building. Use when building content-based revenue streams.
  `content-creation` `digital-content` `media` `monetization` `strategist`

- [motion-dev](../content/motion-dev/) — Use when React animation library — spring physics, gesture animations, layout animations, scroll effects, SVG path drawing. Successor to Framer Motion. Use when building UI animations, micro-interactions, page transitions, shared element transitions, parallax effects.
  `animation` `react` `motion` `spring` `gesture`

- [multi-platform-distribution](../content/multi-platform-distribution/) — Use when one piece of content becomes 10 — blog to Twitter thread, LinkedIn article, YouTube script, newsletter, TikTok script, podcast outline, Reddit post.
  `content-creation` `digital-content` `distribution` `media` `multi`

- [novel-writing](../content/novel-writing/) — Use when complete novel and fiction writing skill covering story structure, character creation, world-building, dialogue, pacing, and chapter craft. Adopts Chinese novelist patterns (show-don't-tell, conflict, cliffhanger) plus Western frameworks. Includes kids books (picture book, middle grade) and Buku Bahasa Indonesia for Indonesian fiction. Use when writing novels, short stories, or children's fiction.
  `content` `writing` `fiction` `novel` `character`

- [omnivoice](../content/voice/omnivoice/) — Use when synthesizing multilingual speech, cloning a voice from short reference audio, or designing a voice from attribute descriptions with the offline OmniVoice toolkit.
  `tts` `voice-cloning` `speech-synthesis` `multilingual` `offline`

- [pandacss-styling](../content/pandacss-styling/) — Use when panda CSS zero-runtime styling — token system, patterns, recipes, conditions, JSX styles.
  `content-creation` `digital-content` `media` `pandacss` `styling`

- [paperpod](../content/paperpod/) — Use when running code, checking live previews, automating browsers, using 50+ tools (ffmpeg, sqlite, pandoc, imagemagick), and calling LLMs inside isolated Paperpod sandboxes via CLI or HTTP without SDK or API keys.
  `sandbox` `cli` `preview` `browser-automation` `ffmpeg`

- [postcss-plugins](../content/postcss-plugins/) — Use when postCSS plugin ecosystem — Autoprefixer, cssnano, nesting, custom plugins, preset configuration.
  `content-creation` `digital-content` `media` `plugins` `postcss`

- [prompt-library-curator](../content/prompt-library-curator/) — Use when collecting website and UI prompts from curated galleries into a reusable, rights-checked local library — intake criteria, metadata schema, prompt normalization, deduplication, and safe use of paid sources. Use for design prompt packs and inspiration research.
  `prompts` `curation` `web-design` `licensing` `inspiration`

- [r3f-scene-stack](../content/r3f-scene-stack/) — Use when building interactive React Three Fiber scenes that need rigid-body physics, cinematic postprocessing, GPU particles, or live parameter tuning — library boundaries, Suspense setup, collider choices, effect budgets, and runtime knobs. Use for 3D product demos and interactive scenes.
  `threejs` `react-three-fiber` `rapier` `postprocessing` `particles`

- [radix-primitives](../content/radix-primitives/) — Use when radix UI headless primitives — accessible, unstyled React components for dialogs, dropdowns, tooltips.
  `content-creation` `digital-content` `media` `primitives` `radix`

- [remotion](../content/video/remotion/) — Use when creating, rendering, and managing programmatic videos using Remotion (React-based video framework). Covers compositions, frame-driven animation, transitions, effects, captions, audio, voiceover, FFmpeg post-production, and professional SaaS-grade motion design.
  `content-creation` `video-production` `remotion` `react` `animation`

- [responsive-design](../content/responsive-design/) — Use when mobile-first responsive design — breakpoints, fluid typography, container queries, and touch optimization.
  `content-creation` `design` `digital-content` `media` `responsive`

- [role-content-creator](../content/role-content-creator/) — Use when orchestrating automated content monetization and distribution pipelines. Coordinates research, production, and multi-platform distribution for high-variance algorithmic growth.
  `content` `writing` `production` `brand` `distribution`

- [role-ui-ux-designer](../content/role-ui-ux-designer/) — Use when orchestrating UI/UX design systems, anti-AI-slop frontend styling, tactile micro-interactions, responsive design tokens, accessibility standards, and high-fidelity interface engineering.
  `ui` `ux` `design-systems` `anti-slop` `frontend`

- [sales-director](../content/sales-director/) — Use when managing all sales activities across the 1ai business kingdom. Delegates lead generation, pipeline management, closing, and customer success.
  `sales` `director` `orchestrator` `revenue` `leads`

- [shadcn-ui](../content/shadcn-ui/) — Use when shadcn/ui component library — copy-paste React components, Tailwind CSS, Radix primitives, theming.
  `content-creation` `digital-content` `media` `shadcn`

- [short-form-hook-lab](../content/short-form-hook-lab/) — Use when checking or ranking short-form opening lines (Reels, Shorts, TikToks) before shooting — five text-only heuristics with explicit limits for length and speakability, concrete markers, stakes, front-loading, and audience address. Use for hook drafts, hooks.txt batches, and pre-shoot triage. This is not a view predictor.
  `hooks` `short-form` `reels` `shorts` `copywriting`

- [slides](../content/slides/) — Use when create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies.
  `slides` `presentations` `pitch-deck` `chartjs` `copywriting`

- [social-post-audit](../content/social-post-audit/) — Use when auditing your own already-published social posts to find what actually worked — compute outlier multiple vs your own median, hold-at-3s, sends/reach, non-follower reach, and follows/reach; separate hook problems from profile problems. Use when asked "what's working on my account", "why did this flop", "read my insights", "audit my content".
  `analytics` `audit` `instagram` `tiktok` `short-form`

- [state-machine](../content/state-machine/) — Use when rendering every state of a component on a throwaway page with mock data and a switcher to work on each state.
  `components` `states` `testing` `prototyping`

- [storybook-ui](../content/storybook-ui/) — Use when storybook for UI component development — stories, addons, controls, a11y testing, visual regression.
  `content-creation` `digital-content` `media` `storybook` `testing`

- [styled-components](../content/styled-components/) — Use when styled-components CSS-in-JS — tagged templates, theming, props, animations, SSR, performance.
  `components` `content-creation` `digital-content` `media` `styled`

- [tailwind-advanced](../content/tailwind-advanced/) — Use when advanced Tailwind CSS — custom plugins, JIT, container queries, animations, dark mode, design systems.
  `advanced` `content-creation` `digital-content` `media` `tailwind`

- [teardown](../content/teardown/) — Use when creating a technical illustration of an object and configuring it, coloring it, and downloading as SVG, PNG, or PDF.
  `illustration` `technical-drawing` `svg` `export`

- [theme-factory](../content/theme-factory/) — Use when generating and applying professional color themes, typography systems, and design tokens for applications. Create consistent visual identities across platforms.
  `design` `themes` `colors` `typography` `design-tokens`

- [ui-critique](../content/ui-critique/) — Use when structured UI review — visual hierarchy, consistency, accessibility, and actionable improvement feedback.
  `content-creation` `critique` `digital-content` `media`

- [ui-styling](../content/ui-styling/) — Use when building user interfaces with shadcn/ui (Radix + Tailwind), styling with Tailwind utility classes, implementing dark mode, or creating canvas-based visual designs. Covers component installation (`npx shadcn@latest add <name>`), theme tokens, accessible dialogs/dropdowns/forms, responsive layouts, and consistent styling patterns across React applications.
  `ui` `styling` `shadcn` `tailwind` `radix`

- [ui-ux-pro-max](../content/ui-ux-pro-max/) — Use when designing UI/UX for web, mobile, or desktop. Covers pages, components, design systems, accessibility, responsive layout, typography, color, and charts.
  `ui` `ux` `design` `design-system` `color-palette`

- [ultra-realistic-media](../content/ultra-realistic-media/) — Use when uLTRA REALISTIC MEDIA GENERATION - TRAINING SKILL. Use when relevant to this domain.
  `content-creation` `digital-content` `media` `realistic` `ultra`

- [unslop](../content/unslop/) — Use when turning vibecoded, generic, AI-looking UI into a crafted interface with character. Audits visual slop (purple gradients, glows, emoji labels, shouty copy) and applies a structured 9-pass redline redesign across spacing, color, icons, copy, typography, layout, details, visuals, and motion.
  `ui-design` `anti-slop` `design-refactor` `visual-hierarchy` `frontend`

- [vanilla-extract](../content/vanilla-extract/) — Use when vanilla Extract zero-runtime CSS-in-JS — type-safe styles, Sprinkles, Recipes, themes.
  `content-creation` `digital-content` `extract` `media` `vanilla`

- [variant](../content/variant/) — Use when building multiple variants of a component and iterating to pick the best one.
  `components` `variants` `iteration` `prototyping`

- [vicestudio](../content/audio/vicestudio/) — Use when running a local-first AI voice studio for cloning, design, dubbing, or dictation. Local-first AI voice studio for voice cloning, design, dubbing, dictation, and audiobook narration in 646 languages. Use when you need local-first speech synthesis, voice cloning, or audiobook narration.
  `voice-cloning` `dubbing` `audiobook` `local-first`

- [video-director](../content/video-director/) — Use when managing end-to-end video production under a single director role. The Video Production Manager — manages ALL video production under 1ai-content. Delegates to HyperFrames, Remotion, AI video, and FFmpeg based on the task. Has memory via 1ai-hub brain, follows 1ai-rules, and reports to Content Director. Use when the user says 'make a video', 'create video', 'edit video', 'video strategy', or needs any video production work.
  `video` `director` `orchestrator` `production` `hyperframes`

- [video-editor](../content/video/editor/) — Use when professional video post-production using FFmpeg — color grading, audio design, kinetic typography, transitions, motion effects, captions, brand overlays, and platform-optimized export for promotional and marketing videos. Use when editing videos, adding captions, color grading, or creating promo content.
  `content-creation` `video-production` `ffmpeg` `post-production` `color-grading`

- [video-gen](../content/video/gen/) — Use when generate videos with AI models — Runway, Kling, Sora, Pika, Seedance 2.0, Grok Imagine, Veo. Text-to-video, image-to-video, video extension, multi-modal references. Use when generating video from text prompts, animating images, or creating AI video content.
  `content-creation` `video-generation` `ai-video` `text-to-video` `image-to-video`

- [video-production-orchestrator](../content/video-production-orchestrator/) — Use when coordinating all video generation and editing under one entry point. Routes make-a-video requests to HyperFrames, Remotion, FFmpeg, or auto-clipper.
  `video` `orchestrator` `router` `hyperframes` `remotion`

- [video-strategy-orchestrator](../content/video-strategy-orchestrator/) — Use when deciding which video pipeline (Remotion, HyperFrames, AI generation) fits a brief. Evaluates input type, complexity, and output format to pick or combine engines.
  `video` `strategy` `orchestrator` `remotion` `hyperframes`

- [vilona-gm](../content/vilona-gm/) — Use when acting as the General Manager AI coordinating the 1ai business kingdom. Vilona — General Manager AI of the 1ai business kingdom. The single entry point that receives any business request and routes it to the right director (Content, Marketing, Sales), coordinates cross-director campaigns, and escalates to the human owner when authority is exceeded. Use when the user says 'Vilona', when a request spans multiple departments, or when starting any business-kingdom task.
  `vilona` `gm` `general-manager` `orchestrator` `business-kingdom`

- [viral-content-creator](../content/viral-content-creator/) — Use when generating 50+ video variations from one product image with hook-based A/B testing, viral score prediction, autopilot scheduling.
  `content` `media` `testing` `video` `viral`

- [viral-research-engine](../content/viral-research-engine/) — Use when researching trending topics, generating high-retention hooks, ranking competitor short-form clips by account-relative outlier performance, finding content gaps, and analyzing competitors for TikTok, Reels, and Shorts creators. Focuses on Indonesian market patterns.
  `viral` `research` `trends` `hooks` `competitors`

- [voice-ai](../content/voice-ai/) — Use when voice AI — text-to-speech (ElevenLabs, OpenAI TTS), speech-to-text (Whisper), voice cloning, real-time voice agents.
  `ai-agent` `content-creation` `digital-content` `media` `text-to-speech`

- [voice-chatterbox-tts](../content/voice-chatterbox-tts/) — Use for free local text-to-speech with voice cloning via Chatterbox. Zero API cost, word-level timing export, Whisper alignment. Clone a voice from 10–60 s reference audio for narration, voiceovers, and custom AI voices.
  `tts` `voice-cloning` `local` `free` `whisper`

- [writing](../content/writing/) — Use when full-stack content production factory — ad copy, emails, long-form articles, product descriptions. Turn words into revenue with data-driven writing pipelines.
  `content-creation` `copywriting` `ad-copy` `email-marketing` `long-form`

- [writing-skills](../content/writing-skills/) — Use when creating new skills, editing existing skills, or verifying skills work before deployment
  `content-creation` `digital-content` `media` `skills` `writing`

### Corporate (corporate/)

_Total: 14 skills_

Browse in [`corporate/_index.md`](../corporate/_index.md).

- [role-cco](../corporate/cco/) — Use when orchestrating all content production, creative direction, and brand voice. Manages UI/UX Designers and Content Creators to ensure high-quality, brand-consistent, multi-format content across all digital channels.
  `content` `creative` `branding` `design` `media`

- [role-ceo](../corporate/ceo/) — Use when orchestrating the entire 1ai business kingdom. Coordinates C-suite executives (CTO, CMO, CCO, CFO, COO), sets strategic vision, allocates resources, and ensures cross-departmental alignment for large-scale AI agent initiatives.
  `corporate` `leadership` `strategy` `coordination`

- [role-cfo](../corporate/cfo/) — Use when orchestrating financial analysis, budgeting, investment strategy, and revenue optimization. Manages Financial Analysts and Quantitative Traders to ensure fiscal health and maximize ROI.
  `finance` `budget` `investment` `trading` `roi`

- [role-cmo](../corporate/cmo/) — Use when orchestrating marketing operations, customer acquisition, and growth. Coordinates Growth Marketers and Sales Engineers to drive revenue, expand market reach, and optimize conversion funnels.
  `marketing` `growth` `sales` `acquisition` `conversion`

- [role-coo](../corporate/coo/) — Use when orchestrating business operations, process optimization, cross-team coordination, and HR/legal functions. Ensures the company runs smoothly, efficiently, and in compliance with all regulations.
  `operations` `hr` `legal` `compliance` `process`

- [role-crisis-communications](../corporate/crisis-communications/) — Use when a public-facing incident, PR crisis, viral complaint, or reputational event threatens brand trust. Draft holding statements, coordinate internal facts before external messaging, route approvals to CEO/CCO, and manage channel-specific responses.
  `corporate` `communications` `pr` `brand` `crisis`

- [role-cto](../corporate/cto/) — Use when orchestrating technology strategy, engineering leadership, and R&D. Manages Engineering, Security, and Data & AI teams to deliver robust, scalable, and secure AI infrastructure and products.
  `technology` `engineering` `security` `ai-ml` `infrastructure`

- [role-incident-commander](../corporate/incident-commander/) — Use when production is down, data is lost, a security breach is suspected, or a revenue-critical flow is blocked. Declare severity, establish a single incident commander, coordinate containment and communications, and produce a verified postmortem.
  `corporate` `incident` `sre` `security` `response`

- [role-legal-counsel](../corporate/legal-counsel/) — Use when a contract, privacy obligation, regulatory requirement, IP question, or legal dispute needs review. Classifies obligations, checks compliance, flags risk, and routes to outside counsel with a clear brief.
  `corporate` `legal` `compliance` `privacy` `ip`

- [role-multi-department-brainstorm](../corporate/multi-department-brainstorm/) — Use when an owner idea or strategic proposal needs cross-department review before a build decision. Runs the 1ai-rules MULTI_AGENT debate protocol (Advocate, Skeptic, Synthesizer) across Marketing, Sales, Tech, Finance, and People in parallel, then produces a unified recommendation with dissent recorded.
  `corporate` `brainstorming` `multi-agent` `debate` `decision`

- [role-owner-decision-log](../corporate/owner-decision-log/) — Use when logging an owner idea decision with full trace — intake, strategic fit scores, department debate verdict, chosen option, what was NOT done, and dissent. Writes to logs/decisions/YYYY-MM-DD.md per the 1ai-rules DECISION.md Type 1 / Type 2 taxonomy.
  `corporate` `decision-log` `owner` `audit` `compliance`

- [role-owner-idea-intake](../corporate/owner-idea-intake/) — Use when the human owner raises a new product idea, competitor reference, feature request, or market opportunity. Triage strategic fit (company benefit, ecosystem benefit, cost), decide build-now / research / archive, and route approved ideas to CEO for multi-department review.
  `corporate` `owner` `idea` `intake` `triage`

- [role-people-operations](../corporate/people-operations/) — Use when hiring, onboarding, offboarding, performance management, compensation changes, or team structure changes are needed. Runs the HR lifecycle with owner approval at every stage, documented in DECISION.md.
  `corporate` `hr` `hiring` `onboarding` `offboarding`

- [role-vendor-and-partnerships](../corporate/vendor-and-partnerships/) — Use when evaluating a vendor, SaaS purchase, data processor, strategic partnership, or M&A target. Scores business fit, security, legal, financial exposure, and exit risk before recommending approve, pilot, renegotiate, or reject.
  `corporate` `vendor` `procurement` `partnership` `m-and-a`

### Core (core/)

_Total: 53 skills_

Browse in [`core/_index.md`](../core/_index.md).

- [adhd](../core/adhd/) — Use when parallel divergent ideation for agents — spawns N isolated reasoning branches under different cognitive frames, then scores, clusters, prunes traps, and deepens survivors. Use for open-ended design, architecture, naming, API surface decisions, fuzzy debugging, and brainstorming. Skip for syntax lookups or bugs with known root cause.
  `reasoning` `brainstorming` `decision-making` `cognitive-frames` `divergent-thinking`

- [agent-docs](../core/agent-docs/) — Use when writing documentation optimized for AI agent consumption - SKILL.md files, README files, API docs, or any documentation that will be read by LLMs in context windows.
  `agent` `ai-agent` `api` `docs` `infrastructure`

- [agent-harness-optimizer](../core/agent-harness-optimizer/) — Use when agent harness optimization patterns for token efficiency, memory persistence, session management, and cross-harness parity. Use when optimizing agent performance, reducing token costs,.
  `token-optimization` `memory-persistence` `session-management` `hooks` `cross-harness`

- [agent-security-scanner](../core/agent-security-scanner/) — Use when agentic security patterns for AI agent systems including attack vector defense, sandboxing, input sanitization, security scanning, CVE awareness, and least-privilege tool access. Use when.
  `security` `prompt-injection` `sandboxing` `agentshield` `least-privilege`

- [agent-self-improvement](../core/agent-self-improvement/) — Use when monitor performance of other skills, identify bottlenecks, suggest improvements, and auto-optimize the skill portfolio. Use when monitoring performance of other skills, identify bottlenecks, suggest improvements, and.
  `agent` `improvement` `infrastructure` `memory` `self`

- [ai-engineering-curriculum](../core/ai-engineering-curriculum/) — Use when structured AI engineering curriculum — 382 skills + 99 prompts across 20 phases covering ML, deep learning, LLMs, agents, and production systems. Use when learning AI, building AI skills,.
  `ai` `curriculum` `machine-learning` `deep-learning` `llm`

- [auto-consolidator](../core/auto-consolidator/) — Use when consolidating overlapping or redundant skills across the 1ai-skills library by demoting narrow skills into sub-reference tables inside canonical parent skills without deleting physical SKILL.md files. Prevents router prefix collisions, context bloat, and redundant dispatch.
  `consolidation` `deduplication` `registry-management` `skill-maintenance` `context-optimization`

- [auto-evolver](../core/auto-evolver/) — Use when evolving the skill library from repeated usage patterns — mining successful fixes, recurring failures, and refactor patterns from agent sessions, then promoting them into new or upgraded skills so the library becomes more efficient the more it is used.
  `auto-evolve` `continuous-learning` `skill-evolution` `pattern-extraction` `self-improvement`

- [auto-git-commiter](../core/auto-git-commiter/) — Use when automatically commit and push OpenClaw changes to GitHub. Enable continuous improvement with automatic versioning, changelogs, and deployment-ready commits. Use when working with auto git commiter.
  `auto` `commiter` `git` `github` `infrastructure`

- [autogen-agents](../core/autogen-agents/) — Use when autoGen multi-agent conversations — AssistantAgent, UserProxyAgent, group chat, code execution. Use when working with autogen agents.
  `agents` `ai-agent` `autogen` `infrastructure` `memory`

- [autonomy-engine](../core/autonomy-engine/) — Use when core autonomy protocol for AI agent operations. Defines how agents operate 24/7 without human prompts — monitoring all systems, generating revenue, managing team, escalating decisions, and growing. Use this skill to understand an autonomous operating system. Use when working with autonomy engine.
  `autonomy` `engine` `infrastructure` `memory` `monitoring`

- [berkahkarya-orchestrator](../core/berkahkarya-orchestrator/) — Use when orchestrate multi-skill workflows by routing tasks to the right agents and coordinating cross-platform operations.
  `ai-agent` `berkahkarya` `infrastructure` `memory` `orchestrator`

- [book-to-skill](../core/book-to-skill/) — Use when convert technical books and documents (PDF, EPUB, DOCX, HTML, Markdown, RTF, MOBI) into structured agent skills with frameworks, mental models, chapter references, and decision rules. Includes full extraction pipeline. Use when the user wants to turn a book or document collection into a reusable agent skill for study and reference.
  `documentation` `skill-generation` `knowledge-management` `pdf` `epub`

- [cloudflare-router](../core/cloudflare-router/) — Use when manage Cloudflare DNS, CDN, and security rules via API. Use when configuring domains, SSL, WAF, or edge caching.
  `api` `cloudflare` `infrastructure` `memory` `router`

- [company-kb](../core/core/company-kb/) — Use when company-kb — Company Knowledge Base Skill. Use when relevant to this domain.
  `company` `infrastructure` `memory` `self-improvement` `collaboration`

- [coordination-bus](../core/coordination-bus/) — Use when two or more agents share work, when a task spans sessions, or when claiming, heartbeating, completing, or blocking a coordination bus task. The bus is the single source of truth for who owns what — never coordinate through private agreement.
  `coordination` `multi-agent` `teamwork` `orchestration` `task-bus`

- [core](../core/core/) — Use when knowledge base hub — PARA-structured company memory combining company-kb and kb for persistent context, project documentation, and agent recall across sessions. Use when working with knowledge base, company knowledge, or persistent memory.
  `knowledge-base` `memory` `para` `infrastructure` `company`

- [crewai-agents](../core/crewai-agents/) — Use when crewAI multi-agent orchestration — agents, tasks, crews, tools, memory, delegation. Use when working with crewai agents.
  `agents` `ai-agent` `crewai` `infrastructure` `memory`

- [dify-workflow](../core/dify-workflow/) — Use when dify AI workflow platform — LLM apps, knowledge bases, agents, workflow orchestration, API deployment. Use when working with dify workflow.
  `ai-agent` `api` `dify` `infrastructure` `memory`

- [find-skills](../core/find-skills/) — Use when automatically discover, evaluate, and activate community skills when local skills don't cover user needs. Includes credibility scoring and safety checks for complete OpenClaw self-sufficiency.
  `find` `infrastructure` `memory` `self-improvement` `skills`

- [gateway-doctor](../core/gateway-doctor/) — Use when diagnose and fix MCP gateway routing issues, health checks, and server connectivity problems. Use when working with gateway doctor.
  `doctor` `gateway` `infrastructure` `memory` `self-improvement`

- [gemini-api-dev](../core/gemini-api-dev/) — Use when build applications using Google Gemini API. Handle chat completions, multimodal inputs, function calling, streaming, and grounding with Google Search. Use when building applications using google gemini api. handle chat completions, multimodal.
  `ai` `gemini` `google` `llm` `multimodal`

- [hive-mind](../core/hive-mind/) — Use when coordinate multi-agent consensus using TiDB-backed shared memory. Use when agents need to agree on decisions or share state.
  `ai-agent` `hive` `infrastructure` `memory` `mind`

- [joko-orchestrator](../core/joko-orchestrator/) — Use when deterministically coordinating autonomous planning and execution across available skills under strict guardrails.
  `infrastructure` `joko` `memory` `orchestrator` `self-improvement`

- [joko-proactive-agent](../core/joko-proactive-agent/) — Use when proactive agent that detects signals and suggests actions with Slack notifications. Use when working with joko proactive agent.
  `agent` `ai-agent` `infrastructure` `joko` `memory`

- [karpathy-coding-principles](../core/karpathy-coding-principles/) — Use when andrej Karpathy's 4 coding principles — think before coding, simplicity first, surgical changes, goal-driven execution. Use when coding, reviewing code quality, reducing overengineering,.
  `coding-principles` `code-quality` `best-practices` `karpathy` `simplicity`

- [kb](../core/core/kb/) — Use when querying and maintaining the knowledge base for project context, decisions, and architecture documentation on session start.
  `infrastructure` `memory` `self-improvement` `para` `persistence`

- [kb-memory](../core/kb-memory/) — Use when knowledge base and memory system for AI agents. Covers company KB, persistent memory, session recall, and brain architecture for context preservation.
  `knowledge-base` `memory` `context` `persistence` `recall`

- [langchain-patterns](../core/langchain-patterns/) — Use when langChain/LangGraph patterns — chains, agents, tools, memory, retrieval, graph workflows. Use when working with langchain patterns.
  `ai-agent` `infrastructure` `langchain` `memory` `patterns`

- [llamaindex-patterns](../core/llamaindex-patterns/) — Use when llamaIndex data framework — ingestion, indexing, query engines, chat engines, agents. Use when working with llamaindex patterns.
  `ai-agent` `infrastructure` `llamaindex` `memory` `patterns`

- [llm-deployment](../core/llm-deployment/) — Use when lLM deployment and serving — vLLM, Ollama, TGI, llama.cpp. Model quantization, GPU optimization, API serving. Use when working with llm deployment.
  `api` `deployment` `infrastructure` `llm` `memory`

- [memory-gateway](../core/memory-gateway/) — Use when saving durable context that another agent or later session will need, handing work between harnesses (Claude, Codex, OMP, OpenCode, Cursor), resuming a task by searching prior decisions and lessons, or diagnosing malformed shared memories. Portable Markdown contract, not a vendor-specific vault binary.
  `memory` `cross-harness` `context-persistence` `handoff` `knowledge-sharing`

- [model-fine-tuning](../core/model-fine-tuning/) — Use when fine-tune LLMs and ML models — LoRA, QLoRA, PEFT, Hugging Face. Dataset prep, training, evaluation, deployment. Use when working with model fine tuning.
  `fine` `infrastructure` `machine-learning` `memory` `model`

- [model-router](../core/model-router/) — Use when route AI model requests to the optimal provider based on task, cost, latency, and capability requirements. Manage multi-provider LLM deployments. Use when working with model router.
  `ai` `llm` `routing` `multi-provider` `cost-optimization`

- [omniroute-integration](../core/omniroute-integration/) — Use when integrate with OmniRoute AI Router for multi-provider LLM routing, MCP server access, and A2A agent-to-agent orchestration. Use when integrateing with omniroute ai router for multi-provider llm routing, mcp.
  `ai-agent` `infrastructure` `integration` `memory` `omniroute`

- [prompt-engineering](../core/prompt-engineering/) — Use when improving system prompts, agent instructions, tool descriptions, or reusable prompt templates. Defines a measurable baseline → diagnose → change one variable → evaluate → keep/revert loop for quality, reliability, cost, and latency.
  `prompt-engineering` `prompt-optimization` `evaluation` `llm` `instructions`

- [rag-builder](../core/rag-builder/) — Use when rAG pipeline design — document chunking, embedding strategies, retrieval optimization, and answer generation. Use when working with rag builder.
  `builder` `infrastructure` `memory` `pipeline` `rag`

- [replicate-runner](../core/replicate-runner/) — Use when run AI models on Replicate cloud API. Deploy image generation, video creation, audio processing, and custom models without managing infrastructure. Use when working with replicate runner.
  `ai` `replicate` `models` `image-generation` `video`

- [revenue-engine](../core/revenue-engine/) — Use when manage revenue pipelines, track Stripe/analytics metrics, and automate financial reporting for SaaS businesses. Use when building revenue infrastructure.
  `engine` `infrastructure` `memory` `pipeline` `revenue`

- [role-ai-ml-engineer](../core/role-ai-ml-engineer/) — Use when orchestrating AI/ML systems, RAG pipeline architecture, multi-provider model routing, prompt engineering, agent self-improvement, model fine-tuning, and LLM serving deployments.
  `ai` `ml` `machine-learning` `rag` `prompt-engineering`

- [runtime-self-improvement](../core/runtime-self-improvement/) — Use when automatically improve OpenClaw and 1ai-skills at runtime. Analyze performance, detect gaps, enhance skills, and self-optimize during operation. Use when working with runtime self improvement.
  `improvement` `infrastructure` `memory` `runtime` `self`

- [ruvector](../core/ruvector/) — Use when generating and managing vector embeddings for semantic search and RAG retrieval across knowledge bases.
  `infrastructure` `memory` `ruvector` `self-improvement`

- [self-improving](../core/self-improving/) — Use when self-reflection + Self-criticism + Auto-learning from corrections + Self-organizing memory. Agent evaluates its own work, catches mistakes, and improves permanently. Use when working with self improving.
  `ai-agent` `improving` `infrastructure` `memory` `self`

- [semantic-kernel](../core/semantic-kernel/) — Use when microsoft Semantic Kernel — AI orchestration, plugins, planners, memory, prompt templates. Use when working with semantic kernel.
  `infrastructure` `kernel` `memory` `self-improvement` `semantic`

- [skill-builder](../core/skill-builder/) — Use when automatically detect source types and build AI skills using Skill Seekers. Use when the user wants to create skills from documentation, repos, PDFs, videos, or other knowledge sources.
  `ai-infrastructure` `automation` `parsing` `scraping` `rag`

- [skill-performance-monitor](../core/skill-performance-monitor/) — Use when monitor and analyze skill effectiveness in real-time. Track usage, success rates, response quality, and user satisfaction for continuous optimization. Use when monitoring and analyze skill effectiveness in real-time. track usage, success.
  `infrastructure` `memory` `monitor` `performance` `self-improvement`

- [skill-router](../core/skill-router/) — Use when discovering, categorizing, and loading relevant skills across the 1,400+ 1ai-skills library without context bloat, attention dilution, or prompt budget exhaustion. Master L1 dispatch router for all 19 skill categories.
  `routing` `skill-discovery` `meta-skill` `architecture` `agent-harness`

- [teamwork](../core/teamwork/) — Use when dynamically creates and manages AI agent teams for complex tasks. Invoke when user requests multi-agent collaboration, complex project execution, or when tasks require specialized roles and coordinated workflow. Use when working with teamwork.
  `ai-agent` `infrastructure` `memory` `self-improvement` `teamwork`

- [using-superpowers](../core/using-superpowers/) — Use when starting any conversation - establishes how to find and use skills, requiring Skill tool invocation before ANY response including clarifying questions
  `infrastructure` `memory` `self-improvement` `superpowers` `using`

- [vector-db-ops](../core/vector-db-ops/) — Use when vector database operations — Pinecone, Weaviate, Qdrant, ChromaDB. Indexing, querying, filtering, and managing vector embeddings for RAG and similarity search. Use when working with vector db ops.
  `infrastructure` `memory` `ops` `self-improvement` `vector`

- [vilona](../core/vilona/) — Use when foundational core infrastructure skill providing system foundation capabilities for the agent ecosystem.
  `infrastructure` `memory` `self-improvement` `vilona`

- [vilona-activate](../core/vilona-activate/) — Use when activate an AI general manager persona with full context awareness and multi-user adaptation.
  `activate` `infrastructure` `memory` `self-improvement`

- [zvec](../core/zvec/) — Use when zero-copy vector operations for efficient similarity search and embedding storage in agent memory systems. Use when working with zvec.
  `ai-agent` `infrastructure` `memory` `self-improvement` `zvec`

### Cybersecurity (cybersecurity/)

_Total: 810 skills_

Browse in [`cybersecurity/_index.md`](../cybersecurity/_index.md).

- [acquiring-disk-image-with-dd-and-dcfldd](../cybersecurity/acquiring-disk-image-with-dd-and-dcfldd/) — Use when create forensically sound bit-for-bit disk images using dd and dcfldd while preserving evidence integrity through hash verification. Use when createing forensically sound bit-for-bit disk images using dd and dcfldd.
  `forensics` `disk-imaging` `evidence-acquisition` `dd` `dcfldd`

- [ad-killer](../cybersecurity/ad-killer/) — Use when active Directory and Windows domain exploitation for enterprise penetration testing. Use when attacking Windows domains, exploiting AD misconfigurations, or performing lateral movement in enterprise environments.
  `ad` `active-directory` `cybersecurity` `exploitation` `killer`

- [ai-hacker](../cybersecurity/ai-hacker/) — Use when aI and LLM security testing — prompt injection, model manipulation, data exfiltration via AI. Use when testing AI-powered applications, finding prompt injection vulnerabilities, or assessing LLM-integrated systems.
  `ai` `llm` `prompt-injection` `security` `testing`

- [analyzing-active-directory-acl-abuse](../cybersecurity/analyzing-active-directory-acl-abuse/) — Use when detect dangerous ACL misconfigurations in Active Directory using ldap3 to identify GenericAll, WriteDACL, and WriteOwner abuse paths. Use when detecting dangerous acl misconfigurations in active directory using ldap3 to.
  `active-directory` `acl-abuse` `ldap` `privilege-escalation`

- [analyzing-android-malware-with-apktool](../cybersecurity/analyzing-android-malware-with-apktool/) — Use when perform static analysis of Android APK malware samples using apktool for decompilation, jadx for Java source recovery, and androguard for permission analysis, manifest inspection, and suspicious API call detection. Use when performing static analysis of android apk malware samples using apktool.
  `Android` `APK` `apktool` `jadx` `androguard`

- [analyzing-api-gateway-access-logs](../cybersecurity/analyzing-api-gateway-access-logs/) — Use when parses API Gateway access logs (AWS API Gateway, Kong, Nginx) to detect BOLA/IDOR attacks, rate limit bypass, credential scanning, and injection attempts. Uses pandas for statistical analysis of request patterns and anomaly detection. Use when investigating API abuse or building API-specific threat detection rules.

  `analyzing` `api` `gateway` `access`

- [analyzing-apt-group-with-mitre-navigator](../cybersecurity/analyzing-apt-group-with-mitre-navigator/) — Use when analyze advanced persistent threat (APT) group techniques using MITRE ATT&CK Navigator to create layered heatmaps of adversary TTPs for detection gap analysis and threat-informed defense. Use when analyzeing advanced persistent threat (apt) group techniques using mitre att&ck.
  `mitre-attack` `navigator` `apt` `threat-actor` `ttp-analysis`

- [analyzing-azure-activity-logs-for-threats](../cybersecurity/analyzing-azure-activity-logs-for-threats/) — Use when queries Azure Monitor activity logs and sign-in logs via azure-monitor-query to detect suspicious administrative operations, impossible travel, privilege escalation, and resource modifications. Builds KQL queries for threat hunting in Azure environments. Use when investigating suspicious Azure tenant activity or building cloud SIEM detections.

  `azure` `cloud-security` `azure-monitor` `kql` `threat-hunting`

- [analyzing-bootkit-and-rootkit-samples](../cybersecurity/analyzing-bootkit-and-rootkit-samples/) — Use when analyzing bootkit and advanced rootkit malware that infects the Master Boot Record (MBR), Volume Boot Record (VBR), or UEFI firmware to gain persistence below the operating system. Covers boot sector analysis, UEFI module inspection, and anti-rootkit detection techniques. Activates for requests involving bootkit analysis, MBR malware investigation, UEFI persistence analysis, or pre-OS malware detection.
  `malware` `bootkit` `rootkit` `UEFI` `MBR-analysis`

- [analyzing-browser-forensics-with-hindsight](../cybersecurity/analyzing-browser-forensics-with-hindsight/) — Use when analyze Chromium-based browser artifacts using Hindsight to extract browsing history, downloads, cookies, cached content, autofill data, saved passwords, and browser extensions from Chrome, Edge, Brave, and Opera for forensic investigation. Use when analyzeing chromium-based browser artifacts using hindsight to extract browsing history,.
  `browser-forensics` `hindsight` `chrome-forensics` `chromium` `edge`

- [analyzing-campaign-attribution-evidence](../cybersecurity/analyzing-campaign-attribution-evidence/) — Use when campaign attribution analysis involves systematically evaluating evidence to determine which threat actor or group is responsible for a cyber operation. This skill covers collecting and weighting attr
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [analyzing-certificate-transparency-for-phishing](../cybersecurity/analyzing-certificate-transparency-for-phishing/) — Use when monitor Certificate Transparency logs using crt.sh and Certstream to detect phishing domains, lookalike certificates, and unauthorized certificate issuance targeting your organization. Use when monitoring certificate transparency logs using crt.sh and certstream to detect.
  `certificate-transparency` `ct-logs` `phishing` `crt-sh` `certstream`

- [analyzing-cloud-storage-access-patterns](../cybersecurity/analyzing-cloud-storage-access-patterns/) — Use when detect abnormal access patterns in AWS S3, GCS, and Azure Blob Storage by analyzing CloudTrail Data Events, GCS audit logs, and Azure Storage Analytics. Identifies after-hours bulk downloads, access from new IP addresses, unusual API calls (GetObject spikes), and potential data exfiltration using statistical baselines and time-series anomaly detection. Use when detecting abnormal access patterns in aws s3, gcs, and azure.
  `analyzing` `cloud` `storage` `access`

- [analyzing-cobalt-strike-beacon-configuration](../cybersecurity/analyzing-cobalt-strike-beacon-configuration/) — Use when extract and analyze Cobalt Strike beacon configuration from PE files and memory dumps to identify C2 infrastructure, malleable profiles, and operator tradecraft. Use when working with analyzing cobalt strike beacon configuration.
  `cobalt-strike` `beacon` `c2` `malware-analysis` `config-extraction`

- [analyzing-cobaltstrike-malleable-c2-profiles](../cybersecurity/_deprecated/analyzing-cobaltstrike-malleable-c2-profiles/) — Use when parsing and analyzing Cobalt Strike Malleable C2 profiles using dissect.cobaltstrike and pyMalleableC2 to extract C2 indicators, detect evasion techniques, and generate network detection signatures.
  `cobalt-strike` `malleable-c2` `c2-detection` `beacon-analysis` `network-signatures`

- [analyzing-command-and-control-communication](../cybersecurity/analyzing-command-and-control-communication/) — Use when analyzing malware command-and-control (C2) communication protocols to understand beacon patterns, command structures, data encoding, and infrastructure. Covers HTTP, HTTPS, DNS, and custom protocol C2 analysis for detection development and threat intelligence. Activates for requests involving C2 analysis, beacon detection, C2 protocol reverse engineering, or command-and-control infrastructure mapping.
  `malware` `C2` `command-and-control` `beacon` `protocol-analysis`

- [analyzing-cyber-kill-chain](../cybersecurity/analyzing-cyber-kill-chain/) — Use when analyzes intrusion activity against the Lockheed Martin Cyber Kill Chain framework to identify which phases an adversary has completed, where defenses succeeded or failed, and what controls would have interrupted the attack at earlier phases. Use when conducting post-incident analysis, building prevention-focused security controls, or mapping detection gaps to kill chain phases.
  `kill-chain` `Lockheed-Martin` `MITRE-ATT&CK` `intrusion-analysis` `defense-in-depth`

- [analyzing-disk-image-with-autopsy](../cybersecurity/analyzing-disk-image-with-autopsy/) — Use when perform comprehensive forensic analysis of disk images using Autopsy to recover files, examine artifacts, and build investigation timelines. Use when performing comprehensive forensic analysis of disk images using autopsy to.
  `forensics` `autopsy` `disk-analysis` `sleuth-kit` `file-recovery`

- [analyzing-dns-logs-for-exfiltration](../cybersecurity/analyzing-dns-logs-for-exfiltration/) — Use when analyzes DNS query logs to detect data exfiltration via DNS tunneling, DGA domain communication, and covert C2 channels using entropy analysis, query volume anomalies, and subdomain length detection in SIEM platforms. Use when SOC teams need to identify DNS-based threats that bypass traditional network security controls.

  `soc` `dns` `exfiltration` `dns-tunneling` `dga`

- [analyzing-docker-container-forensics](../cybersecurity/analyzing-docker-container-forensics/) — Use when investigate compromised Docker containers by analyzing images, layers, volumes, logs, and runtime artifacts to identify malicious activity and evidence. Use when working with analyzing docker container forensics.
  `forensics` `docker` `container-forensics` `container-security` `image-analysis`

- [analyzing-email-headers-for-phishing-investigation](../cybersecurity/analyzing-email-headers-for-phishing-investigation/) — Use when parse and analyze email headers to trace the origin of phishing emails, verify sender authenticity, and identify spoofing through SPF, DKIM, and DMARC validation. Use when working with analyzing email headers for phishing investigation.
  `forensics` `email-analysis` `phishing` `spf` `dkim`

- [analyzing-ethereum-smart-contract-vulnerabilities](../cybersecurity/analyzing-ethereum-smart-contract-vulnerabilities/) — Use when perform static and symbolic analysis of Solidity smart contracts using Slither and Mythril to detect reentrancy, integer overflow, access control, and other vulnerability classes before deployment to Ethereum mainnet. Use when performing static and symbolic analysis of solidity smart contracts using.
  `ethereum` `solidity` `smart-contract` `slither` `mythril`

- [analyzing-golang-malware-with-ghidra](../cybersecurity/analyzing-golang-malware-with-ghidra/) — Use when reverse engineer Go-compiled malware using Ghidra with specialized scripts for function recovery, string extraction, and type reconstruction in stripped Go binaries. Use when reverseing engineer go-compiled malware using ghidra with specialized scripts for.
  `golang` `ghidra` `reverse-engineering` `malware-analysis` `binary-analysis`

- [analyzing-heap-spray-exploitation](../cybersecurity/analyzing-heap-spray-exploitation/) — Use when detect and analyze heap spray attacks in memory dumps using Volatility3 plugins to identify NOP sled patterns, shellcode landing zones, and suspicious large allocations in process virtual address space. Use when detecting and analyze heap spray attacks in memory dumps using.
  `malware-analysis` `memory-forensics` `heap-spray` `volatility3` `exploit-analysis`

- [analyzing-indicators-of-compromise](../cybersecurity/analyzing-indicators-of-compromise/) — Use when analyzes indicators of compromise (IOCs) including IP addresses, domains, file hashes, URLs, and email artifacts to determine maliciousness confidence, campaign attribution, and blocking priority. Use when triaging IOCs from phishing emails, security alerts, or external threat feeds; enriching raw IOCs with multi-source intelligence; or making block/monitor/whitelist decisions. Activates for requests involving VirusTotal, AbuseIPDB, MalwareBazaar, MISP, or IOC enrichment pipelines.

  `IOC` `VirusTotal` `AbuseIPDB` `MalwareBazaar` `MISP`

- [analyzing-ios-app-security-with-objection](../cybersecurity/analyzing-ios-app-security-with-objection/) — Use when performing runtime mobile security exploration of iOS applications using Objection, a Frida-powered toolkit that lets security testers interact with app internals without jailbreaking. Use when assessing iOS app security posture, bypassing client-side protections, dumping keychain items, inspecting filesystem storage, or evaluating runtime behavior.
  `mobile-security` `ios` `objection` `frida` `owasp-mobile`

- [analyzing-kubernetes-audit-logs](../cybersecurity/analyzing-kubernetes-audit-logs/) — Use when parses Kubernetes API server audit logs (JSON lines) to detect exec-into-pod, secret access, RBAC modifications, privileged pod creation, and anonymous API access. Builds threat detection rules from audit event patterns. Use when investigating Kubernetes cluster compromise or building k8s-specific SIEM detection rules.

  `analyzing` `kubernetes` `audit` `logs`

- [analyzing-linux-audit-logs-for-intrusion](../cybersecurity/analyzing-linux-audit-logs-for-intrusion/) — Use when using the Linux Audit framework (auditd) with ausearch and aureport utilities to detect intrusion attempts, unauthorized access, privilege escalation, and suspicious system activity. Covers audit rule configuration, log querying, timeline reconstruction, and integration with SIEM platforms. Activates for requests involving auditd analysis, Linux audit log investigation, ausearch queries, aureport summaries, or host-based intrusion detection on Linux.
  `auditd` `ausearch` `aureport` `linux-security` `intrusion-detection`

- [analyzing-linux-elf-malware](../cybersecurity/analyzing-linux-elf-malware/) — Use when analyzing malicious Linux ELF (Executable and Linkable Format) binaries including botnets, cryptominers, ransomware, and rootkits targeting Linux servers, containers, and cloud infrastructure. Covers static analysis, dynamic tracing, and reverse engineering of x86_64 and ARM ELF samples. Activates for requests involving Linux malware analysis, ELF binary investigation, Linux server compromise assessment, or container malware analysis.
  `malware` `Linux` `ELF` `reverse-engineering` `server-malware`

- [analyzing-linux-kernel-rootkits](../cybersecurity/analyzing-linux-kernel-rootkits/) — Use when detect kernel-level rootkits in Linux memory dumps using Volatility3 linux plugins (check_syscall, lsmod, hidden_modules), rkhunter system scanning, and /proc vs /sys discrepancy analysis to identify hooked syscalls, hidden kernel modules, and tampered system structures. Use when detecting kernel-level rootkits in linux memory dumps using volatility3 linux.
  `rootkit` `linux` `kernel` `volatility3` `memory-forensics`

- [analyzing-linux-system-artifacts](../cybersecurity/analyzing-linux-system-artifacts/) — Use when examine Linux system artifacts including auth logs, cron jobs, shell history, and system configuration to uncover evidence of compromise or unauthorized activity. Use when working with analyzing linux system artifacts.
  `forensics` `linux-forensics` `system-artifacts` `log-analysis` `persistence-detection`

- [analyzing-lnk-file-and-jump-list-artifacts](../cybersecurity/analyzing-lnk-file-and-jump-list-artifacts/) — Use when analyze Windows LNK shortcut files and Jump List artifacts to establish evidence of file access, program execution, and user activity using LECmd, JLECmd, and manual binary parsing of the Shell Link Binary format. Use when analyzeing windows lnk shortcut files and jump list artifacts to.
  `lnk-files` `jump-lists` `lecmd` `jlecmd` `windows-forensics`

- [analyzing-macro-malware-in-office-documents](../cybersecurity/analyzing-macro-malware-in-office-documents/) — Use when analyzes malicious VBA macros embedded in Microsoft Office documents (Word, Excel, PowerPoint) to identify download cradles, payload execution, persistence mechanisms, and anti-analysis techniques. Uses olevba, oledump, and VBA deobfuscation to extract the attack chain. Activates for requests involving Office macro analysis, VBA malware investigation, maldoc analysis, or document-based threat examination. . Use when working with analyzing macro malware in office documents.
  `malware` `macro` `Office` `VBA` `document-malware`

- [analyzing-malicious-pdf-with-peepdf](../cybersecurity/analyzing-malicious-pdf-with-peepdf/) — Use when perform static analysis of malicious PDF documents using peepdf, pdfid, and pdf-parser to extract embedded JavaScript, shellcode, and suspicious objects. Use when performing static analysis of malicious pdf documents using peepdf, pdfid,.
  `malware-analysis` `pdf` `peepdf` `pdfid` `pdf-parser`

- [analyzing-malicious-url-with-urlscan](../cybersecurity/analyzing-malicious-url-with-urlscan/) — Use when uRLScan.io is a free service for scanning and analyzing suspicious URLs. It captures screenshots, DOM content, HTTP transactions, JavaScript behavior, and network connections of web pages in an isolat. Use when working with analyzing malicious url with urlscan.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [analyzing-malware-behavior-with-cuckoo-sandbox](../cybersecurity/analyzing-malware-behavior-with-cuckoo-sandbox/) — Use when executing malware samples in Cuckoo Sandbox to observe runtime behavior including process creation, file system modifications, registry changes, network communications, and API calls. Generates comprehensive behavioral reports for malware classification and IOC extraction. Activates for requests involving dynamic malware analysis, sandbox detonation, behavioral analysis, or automated malware execution.
  `malware` `dynamic-analysis` `sandbox` `Cuckoo` `behavioral-analysis`

- [analyzing-malware-family-relationships-with-malpedia](../cybersecurity/analyzing-malware-family-relationships-with-malpedia/) — Use when use the Malpedia platform and API to research malware family relationships, track variant evolution, link families to threat actors, and integrate YARA rules for detection across malware lineages. Use when working with analyzing malware family relationships with malpedia.
  `malpedia` `malware-family` `yara` `threat-actor` `malware-tracking`

- [analyzing-malware-persistence-with-autoruns](../cybersecurity/analyzing-malware-persistence-with-autoruns/) — Use when use Sysinternals Autoruns to systematically identify and analyze malware persistence mechanisms across registry keys, scheduled tasks, services, drivers, and startup locations on Windows systems. Use when working with analyzing malware persistence with autoruns.
  `autoruns` `persistence` `malware-analysis` `sysinternals` `windows`

- [analyzing-malware-sandbox-evasion-techniques](../cybersecurity/analyzing-malware-sandbox-evasion-techniques/) — Use when detect sandbox evasion techniques in malware samples by analyzing timing checks, VM artifact queries, user interaction detection, and sleep inflation patterns from Cuckoo/AnyRun behavioral reports. Use when detecting sandbox evasion techniques in malware samples by analyzing timing.
  `sandbox-evasion` `malware-analysis` `cuckoo` `anyrun` `mitre-attack`

- [analyzing-memory-dumps-with-volatility](../cybersecurity/analyzing-memory-dumps-with-volatility/) — Use when analyzes RAM memory dumps from compromised systems using the Volatility framework to identify malicious processes, injected code, network connections, loaded modules, and extracted credentials. Supports Windows, Linux, and macOS memory forensics. Activates for requests involving memory forensics, RAM analysis, volatile data examination, process injection detection, or memory-resident malware investigation. . Use when working with analyzing memory dumps with volatility.
  `malware` `memory-forensics` `Volatility` `RAM-analysis` `incident-response`

- [analyzing-memory-forensics-with-lime-and-volatility](../cybersecurity/analyzing-memory-forensics-with-lime-and-volatility/) — Use when performs Linux memory acquisition using LiME (Linux Memory Extractor) kernel module and analysis with Volatility 3 framework. Extracts process lists, network connections, bash history, loaded kernel modules, and injected code from Linux memory images. Use when performing incident response on compromised Linux systems.

  `memory-forensics` `linux-forensics` `lime` `volatility` `incident-response`

- [analyzing-mft-for-deleted-file-recovery](../cybersecurity/analyzing-mft-for-deleted-file-recovery/) — Use when analyze the NTFS Master File Table ($MFT) to recover metadata and content of deleted files by examining MFT record entries, $LogFile, $UsnJrnl, and MFT slack space using MFTECmd, analyzeMFT, and X-Ways Forensics. Use when analyzeing the ntfs master file table ($mft) to recover metadata.
  `mft` `ntfs` `deleted-files` `file-recovery` `mftecmd`

- [analyzing-network-covert-channels-in-malware](../cybersecurity/analyzing-network-covert-channels-in-malware/) — Use when detect and analyze covert communication channels used by malware including DNS tunneling, ICMP exfiltration, steganographic HTTP, and protocol abuse for C2 and data exfiltration. Use when detecting and analyze covert communication channels used by malware including.
  `covert-channels` `dns-tunneling` `icmp-exfiltration` `malware-analysis` `network-forensics`

- [analyzing-network-flow-data-with-netflow](../cybersecurity/analyzing-network-flow-data-with-netflow/) — Use when parse NetFlow v9 and IPFIX records to detect volumetric anomalies, port scanning, data exfiltration, and C2 beaconing patterns. Uses the Python netflow library to decode flow records, builds traffic baselines, and applies statistical analysis to identify flows with abnormal byte counts, connection durations, and periodic timing patterns. Use when working with analyzing network flow data with netflow.
  `analyzing` `network` `flow` `data`

- [analyzing-network-packets-with-scapy](../cybersecurity/analyzing-network-packets-with-scapy/) — Use when craft, send, sniff, and dissect network packets using Scapy for protocol analysis, network reconnaissance, and traffic anomaly detection in authorized security testing. Use when working with analyzing network packets with scapy.
  `scapy` `packet-analysis` `network-forensics` `protocol-dissection` `pcap`

- [analyzing-network-traffic-for-incidents](../cybersecurity/analyzing-network-traffic-for-incidents/) — Use when analyzes network traffic captures and flow data to identify adversary activity during security incidents, including command-and-control communications, lateral movement, data exfiltration, and exploitation attempts. Uses Wireshark, Zeek, and NetFlow analysis techniques. Activates for requests involving network traffic analysis, packet capture investigation, PCAP analysis, network forensics, C2 traffic detection, or exfiltration detection.
'.
  `network-forensics` `PCAP-analysis` `Wireshark` `Zeek` `traffic-analysis`

- [analyzing-network-traffic-of-malware](../cybersecurity/analyzing-network-traffic-of-malware/) — Use when analyzes network traffic generated by malware during sandbox execution or live incident response to identify C2 protocols, data exfiltration channels, payload downloads, and lateral movement patterns using Wireshark, Zeek, and Suricata. Activates for requests involving malware network analysis, C2 traffic decoding, malware PCAP analysis, or network-based malware detection. . Use when working with analyzing network traffic of malware.
  `malware` `network-analysis` `PCAP` `Wireshark` `C2-detection`

- [analyzing-network-traffic-with-wireshark](../cybersecurity/analyzing-network-traffic-with-wireshark/) — Use when captures and analyzes network packet data using Wireshark and tshark to identify malicious traffic patterns, diagnose protocol issues, extract artifacts, and support incident response investigations on authorized network segments. . Use when working with analyzing network traffic with wireshark.
  `network-security` `wireshark` `packet-analysis` `traffic-analysis` `pcap`

- [analyzing-office365-audit-logs-for-compromise](../cybersecurity/analyzing-office365-audit-logs-for-compromise/) — Use when parse Office 365 Unified Audit Logs via Microsoft Graph API to detect email forwarding rule creation, inbox delegation, suspicious OAuth app grants, and other indicators of account compromise. Use when working with analyzing office365 audit logs for compromise.
  `Office365` `Microsoft-Graph` `audit-logs` `email-compromise` `inbox-rules`

- [analyzing-outlook-pst-for-email-forensics](../cybersecurity/analyzing-outlook-pst-for-email-forensics/) — Use when analyze Microsoft Outlook PST and OST files for email forensic evidence including message content, headers, attachments, deleted items, and metadata using libpff, pst-utils, and forensic email analysis tools for legal investigations and incident response. Use when analyzeing microsoft outlook pst and ost files for email forensic.
  `email-forensics` `pst` `ost` `outlook` `mapi`

- [analyzing-packed-malware-with-upx-unpacker](../cybersecurity/analyzing-packed-malware-with-upx-unpacker/) — Use when identifying and unpacking UPX-packed and other packed malware samples to expose the original executable code for static analysis. Covers both standard UPX unpacking and handling modified UPX headers that prevent automated decompression. Activates for requests involving malware unpacking, UPX decompression, packer removal, or preparing packed samples for analysis.
  `malware` `unpacking` `UPX` `packing` `static-analysis`

- [analyzing-pdf-malware-with-pdfid](../cybersecurity/analyzing-pdf-malware-with-pdfid/) — Use when analyzes malicious PDF files using PDFiD, pdf-parser, and peepdf to identify embedded JavaScript, shellcode, exploits, and suspicious objects without opening the document. Determines the attack vector and extracts embedded payloads for further analysis. Activates for requests involving PDF malware analysis, malicious document analysis, PDF exploit investigation, or suspicious attachment triage. . Use when working with analyzing pdf malware with pdfid.
  `malware` `PDF-analysis` `document-malware` `PDFiD` `static-analysis`

- [analyzing-persistence-mechanisms-in-linux](../cybersecurity/analyzing-persistence-mechanisms-in-linux/) — Use when detect and analyze Linux persistence mechanisms including crontab entries, systemd service units, LD_PRELOAD hijacking, bashrc modifications, and authorized_keys backdoors using auditd and file integrity monitoring. Use when detecting and analyze linux persistence mechanisms including crontab entries, systemd.
  `linux-persistence` `crontab` `systemd` `ld-preload` `auditd`

- [analyzing-powershell-empire-artifacts](../cybersecurity/analyzing-powershell-empire-artifacts/) — Use when detect PowerShell Empire framework artifacts in Windows event logs by identifying Base64 encoded launcher patterns, default user agents, staging URL structures, stager IOCs, and known Empire module signatures in Script Block Logging events. Use when detecting powershell empire framework artifacts in windows event logs by.
  `PowerShell-Empire` `threat-hunting` `Script-Block-Logging` `base64` `stager`

- [analyzing-powershell-script-block-logging](../cybersecurity/analyzing-powershell-script-block-logging/) — Use when parse Windows PowerShell Script Block Logs (Event ID 4104) from EVTX files to detect obfuscated commands, encoded payloads, and living-off-the-land techniques. Uses python-evtx to extract and reconstruct multi-block scripts, applies entropy analysis and pattern matching for Base64-encoded commands, Invoke-Expression abuse, download cradles, and AMSI bypass attempts. Use when working with analyzing powershell script block logging.
  `powershell` `script-block-logging` `event-id-4104` `obfuscation-detection` `windows-forensics`

- [analyzing-prefetch-files-for-execution-history](../cybersecurity/analyzing-prefetch-files-for-execution-history/) — Use when parse Windows Prefetch files to determine program execution history including run counts, timestamps, and referenced files for forensic investigation. Use when working with analyzing prefetch files for execution history.
  `forensics` `prefetch` `windows-artifacts` `execution-history` `timeline-analysis`

- [analyzing-ransomware-encryption-mechanisms](../cybersecurity/analyzing-ransomware-encryption-mechanisms/) — Use when analyzing encryption algorithms, key management, and file encryption routines used by ransomware families to assess decryption feasibility, identify implementation weaknesses, and support recovery efforts. Covers AES, RSA, ChaCha20, and hybrid encryption schemes. Activates for requests involving ransomware cryptanalysis, encryption analysis, key recovery assessment, or ransomware decryption feasibility.
  `malware` `ransomware` `encryption` `cryptanalysis` `reverse-engineering`

- [analyzing-ransomware-leak-site-intelligence](../cybersecurity/analyzing-ransomware-leak-site-intelligence/) — Use when monitor and analyze ransomware group data leak sites (DLS) to track victim postings, extract threat intelligence on group tactics, and assess sector-specific ransomware risk for proactive defense. Use when monitoring and analyze ransomware group data leak sites (dls) to.
  `ransomware` `leak-site` `data-leak` `extortion` `threat-intelligence`

- [analyzing-ransomware-network-indicators](../cybersecurity/analyzing-ransomware-network-indicators/) — Use when identify ransomware network indicators including C2 beaconing patterns, TOR exit node connections, data exfiltration flows, and encryption key exchange via Zeek conn.log and NetFlow analysis. Use when working with analyzing ransomware network indicators.
  `ransomware` `c2-beaconing` `zeek` `netflow` `tor`

- [analyzing-ransomware-payment-wallets](../cybersecurity/analyzing-ransomware-payment-wallets/) — Use when traces ransomware cryptocurrency payment flows using blockchain analysis tools such as Chainalysis Reactor, WalletExplorer, and blockchain.com APIs. Identifies wallet clusters, tracks fund movement through mixers and exchanges, and supports law enforcement attribution. Activates for requests involving ransomware payment tracing, bitcoin wallet analysis, cryptocurrency forensics, or blockchain intelligence gathering. . Use when working with analyzing ransomware payment wallets.
  `ransomware` `blockchain` `cryptocurrency` `forensics` `threat-intelligence`

- [analyzing-sbom-for-supply-chain-vulnerabilities](../cybersecurity/analyzing-sbom-for-supply-chain-vulnerabilities/) — Use when parsing Software Bill of Materials (SBOM) in CycloneDX and SPDX JSON formats to identify supply chain vulnerabilities by correlating components against the NVD CVE database via the NVD 2.0 API. Builds dependency graphs, calculating risk scores, identifying transitive vulnerability paths, and generating compliance reports.
  `SBOM` `CycloneDX` `SPDX` `NVD` `CVE`

- [analyzing-security-logs-with-splunk](../cybersecurity/analyzing-security-logs-with-splunk/) — Use when leverages Splunk Enterprise Security and SPL (Search Processing Language) to investigate security incidents through log correlation, timeline reconstruction, and anomaly detection. Covers Windows event logs, firewall logs, proxy logs, and authentication data analysis. Activates for requests involving Splunk investigation, SPL queries, SIEM log analysis, security event correlation, or log-based incident investigation.
  `splunk` `SPL` `SIEM` `log-analysis` `security-monitoring`

- [analyzing-slack-space-and-file-system-artifacts](../cybersecurity/analyzing-slack-space-and-file-system-artifacts/) — Use when examine file system slack space, MFT entries, USN journal, and alternate data streams to recover hidden data and reconstruct file activity on NTFS volumes. Use when working with analyzing slack space and file system artifacts.
  `forensics` `slack-space` `ntfs` `mft` `usn-journal`

- [analyzing-supply-chain-malware-artifacts](../cybersecurity/analyzing-supply-chain-malware-artifacts/) — Use when investigate supply chain attack artifacts including trojanized software updates, compromised build pipelines, and sideloaded dependencies to identify intrusion vectors and scope of compromise. Use when working with analyzing supply chain malware artifacts.
  `supply-chain` `malware-analysis` `trojanized-software` `solarwinds` `3cx`

- [analyzing-threat-actor-ttps-with-mitre-attack](../cybersecurity/analyzing-threat-actor-ttps-with-mitre-attack/) — Use when MITRE ATT&CK is a globally-accessible knowledge base of adversary tactics, techniques, and procedures (TTPs) based on real-world observations. This skill covers systematically mapping threat actor beh
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [analyzing-threat-actor-ttps-with-mitre-navigator](../cybersecurity/_deprecated/analyzing-threat-actor-ttps-with-mitre-navigator/) — Use when mapping advanced persistent threat (APT) group tactics, techniques, and procedures (TTPs) to the MITRE ATT&CK framework using the ATT&CK Navigator and attackcti Python library. The analyst queries STIX/TAXII data for group-technique associations, generates Navigator layer files for visualization, and compares defensive coverage against adversary profiles.
  `mitre-attack` `navigator` `threat-intelligence` `apt` `ttp-mapping`

- [analyzing-threat-intelligence-feeds](../cybersecurity/analyzing-threat-intelligence-feeds/) — Use when analyzes structured and unstructured threat intelligence feeds to extract actionable indicators, adversary tactics, and campaign context. Use when ingesting commercial or open-source CTI feeds, evaluating feed quality, normalizing data into STIX 2.1 format, or enriching existing IOCs with campaign attribution. Activates for requests involving ThreatConnect, Recorded Future, Mandiant Advantage, MISP, AlienVault OTX, or automated feed aggregation pipelines.

  `STIX` `TAXII` `MITRE-ATT&CK` `IOC` `ThreatConnect`

- [analyzing-threat-landscape-with-misp](../cybersecurity/analyzing-threat-landscape-with-misp/) — Use when analyzing the threat landscape using MISP (Malware Information Sharing Platform) by querying event statistics, attribute distributions, threat actor galaxy clusters, and tag trends over time. Uses PyMISP to pull event data, compute IOC type breakdowns, identify top threat actors and malware families, and generate threat landscape reports with temporal trends.
  `analyzing` `threat` `landscape` `with`

- [analyzing-tls-certificate-transparency-logs](../cybersecurity/analyzing-tls-certificate-transparency-logs/) — Use when querying Certificate Transparency logs via crt.sh and pycrtsh to detect phishing domains, unauthorized certificate issuance, and shadow IT. Monitors newly issued certificates for typosquatting and brand impersonation using Levenshtein distance. Use for proactive phishing domain detection and certificate monitoring.
  `analyzing` `tls` `certificate` `transparency`

- [analyzing-typosquatting-domains-with-dnstwist](../cybersecurity/analyzing-typosquatting-domains-with-dnstwist/) — Use when detecting typosquatting, homograph phishing, and brand impersonation domains using dnstwist to generate domain permutations and identify registered lookalike domains targeting your organization.
  `dnstwist` `typosquatting` `phishing` `domain-monitoring` `brand-protection`

- [analyzing-uefi-bootkit-persistence](../cybersecurity/analyzing-uefi-bootkit-persistence/) — Use when analyzing UEFI bootkit persistence mechanisms including firmware implants in SPI flash, EFI System Partition (ESP) modifications, Secure Boot bypass techniques, and UEFI variable manipulation. Covers detection of known bootkit families (BlackLotus, LoJax, MosaicRegressor, MoonBounce, CosmicStrand), ESP partition forensic inspection, chipsec-based firmware integrity verification, and Secure Boot configuration auditing.
  `UEFI` `bootkit` `firmware` `Secure-Boot` `chipsec`

- [analyzing-usb-device-connection-history](../cybersecurity/analyzing-usb-device-connection-history/) — Use when investigate USB device connection history from Windows registry, event logs, and setupapi logs to track removable media usage and potential data exfiltration. Use when working with analyzing usb device connection history.
  `forensics` `usb-forensics` `removable-media` `registry-analysis` `data-exfiltration`

- [analyzing-web-server-logs-for-intrusion](../cybersecurity/analyzing-web-server-logs-for-intrusion/) — Use when parse Apache and Nginx access logs to detect SQL injection attempts, local file inclusion, directory traversal, web scanner fingerprints, and brute-force patterns. Uses regex-based pattern matching against OWASP attack signatures, GeoIP enrichment for source attribution, and statistical anomaly detection for request frequency and response size outliers. Use when working with analyzing web server logs for intrusion.
  `analyzing` `web` `server` `logs`

- [analyzing-windows-amcache-artifacts](../cybersecurity/analyzing-windows-amcache-artifacts/) — Use when parses and analyzes the Windows Amcache.hve registry hive to extract evidence of program execution, application installation, and driver loading for digital forensics investigations. Uses Eric Zimmerman's AmcacheParser and Timeline Explorer for artifact extraction, SHA-1 hash correlation with threat intel, and timeline reconstruction. Activates for requests involving Amcache forensics, program execution evidence, Windows artifact analysis, or application compatibility cache investig...
  `amcache` `windows-forensics` `program-execution` `AmcacheParser` `eric-zimmerman`

- [analyzing-windows-event-logs-in-splunk](../cybersecurity/analyzing-windows-event-logs-in-splunk/) — Use when analyzes Windows Security, System, and Sysmon event logs in Splunk to detect authentication attacks, privilege escalation, persistence mechanisms, and lateral movement using SPL queries mapped to MITRE ATT&CK techniques. Use when SOC analysts need to investigate Windows-based threats, build detection queries, or perform forensic timeline analysis of Windows endpoints and domain controllers.

  `soc` `splunk` `windows-events` `sysmon` `event-logs`

- [analyzing-windows-lnk-files-for-artifacts](../cybersecurity/_deprecated/analyzing-windows-lnk-files-for-artifacts/) — Use when parse Windows LNK shortcut files to extract target paths, timestamps, volume information, and machine identifiers for forensic timeline reconstruction. Use when working with analyzing windows lnk files for artifacts.
  `forensics` `lnk-files` `windows-artifacts` `shortcut-analysis` `timeline-reconstruction`

- [analyzing-windows-prefetch-with-python](../cybersecurity/_deprecated/analyzing-windows-prefetch-with-python/) — Use when parse Windows Prefetch files using the windowsprefetch Python library to reconstruct application execution history, detect renamed or masquerading binaries, and identify suspicious program execution patterns. Use when working with analyzing windows prefetch with python.
  `digital-forensics` `windows` `prefetch` `execution-history` `incident-response`

- [analyzing-windows-registry-for-artifacts](../cybersecurity/analyzing-windows-registry-for-artifacts/) — Use when extract and analyze Windows Registry hives to uncover user activity, installed software, autostart entries, and evidence of system compromise. Use when working with analyzing windows registry for artifacts.
  `forensics` `windows-registry` `artifact-analysis` `regripper` `registry-explorer`

- [analyzing-windows-shellbag-artifacts](../cybersecurity/analyzing-windows-shellbag-artifacts/) — Use when analyze Windows Shellbag registry artifacts to reconstruct folder browsing activity, detect access to removable media and network shares, and establish user interaction with directories even after deletion using SBECmd and ShellBags Explorer. Use when analyzeing windows shellbag registry artifacts to reconstruct folder browsing activity,.
  `shellbags` `windows-registry` `sbecmd` `shellbags-explorer` `folder-access`

- [api-destroyer](../cybersecurity/api-destroyer/) — Use when aggressive API security testing for REST, GraphQL, gRPC, and WebSocket endpoints. Use when testing APIs for authorization flaws, injection, rate limiting bypass, or business logic abuse.
  `api` `aws` `cybersecurity` `destroyer` `graphql`

- [api-key-leak-validation](../cybersecurity/api-key-leak-validation/) — Use when validating leaked or exposed API keys discovered during authorized penetration tests, bug bounty recon, code audits, or secret scanning triage without modifying state or exfiltrating data.
  `bug-bounty` `api-security` `credential-validation` `secrets-management` `penetration-testing`

- [auditing-aws-s3-bucket-permissions](../cybersecurity/auditing-aws-s3-bucket-permissions/) — Use when systematically audit AWS S3 bucket permissions to identify publicly accessible buckets, overly permissive ACLs, misconfigured bucket policies, and missing encryption settings using AWS CLI, S3audit, and Prowler to enforce least-privilege data access controls. . Use when working with auditing aws s3 bucket permissions.
  `cloud-security` `aws` `s3` `bucket-permissions` `data-protection`

- [auditing-azure-active-directory-configuration](../cybersecurity/auditing-azure-active-directory-configuration/) — Use when auditing Microsoft Entra ID (Azure Active Directory) configuration to identify risky authentication policies, overly permissive role assignments, stale accounts, conditional access gaps, and guest user risks using AzureAD PowerShell, Microsoft Graph API, and ScoutSuite. . Use when working with auditing azure active directory configuration.
  `cloud-security` `azure` `entra-id` `active-directory` `iam-audit`

- [auditing-cloud-with-cis-benchmarks](../cybersecurity/auditing-cloud-with-cis-benchmarks/) — Use when this skill details how to conduct cloud security audits using Center for Internet Security benchmarks for AWS, Azure, and GCP. It covers interpreting CIS Foundations Benchmark controls, running automated assessments with tools like Prowler and ScoutSuite, remediating failed controls, and maintaining continuous compliance monitoring against CIS v5 for AWS, v4 for Azure, and v4 for GCP.
  `cis-benchmarks` `cloud-audit` `compliance-assessment` `prowler` `security-hardening`

- [auditing-gcp-iam-permissions](../cybersecurity/auditing-gcp-iam-permissions/) — Use when auditing Google Cloud Platform IAM permissions to identify overly permissive bindings, primitive role usage, service account key proliferation, and cross-project access risks using gcloud CLI, Policy Analyzer, and IAM Recommender. . Use when working with auditing gcp iam permissions.
  `cloud-security` `gcp` `iam` `permissions-audit` `service-accounts`

- [auditing-kubernetes-cluster-rbac](../cybersecurity/auditing-kubernetes-cluster-rbac/) — Use when auditing Kubernetes cluster RBAC configurations to identify overly permissive roles, wildcard permissions, dangerous ClusterRoleBindings, service account abuse, and privilege escalation paths using kubectl, rbac-tool, KubiScan, and Kubeaudit. . Use when working with auditing kubernetes cluster rbac.
  `cloud-security` `kubernetes` `rbac` `access-control` `eks`

- [auditing-terraform-infrastructure-for-security](../cybersecurity/auditing-terraform-infrastructure-for-security/) — Use when auditing Terraform infrastructure-as-code for security misconfigurations using Checkov, tfsec, Terrascan, and OPA/Rego policies to detect overly permissive IAM policies, public resource exposure, missing encryption, and insecure defaults before cloud deployment. . Use when working with auditing terraform infrastructure for security.
  `cloud-security` `terraform` `infrastructure-as-code` `checkov` `tfsec`

- [auditing-tls-certificate-transparency-logs](../cybersecurity/auditing-tls-certificate-transparency-logs/) — Use when monitors Certificate Transparency (CT) logs to detect unauthorized certificate issuance, discover subdomains via CT data, and alert on suspicious certificate activity for owned domains. Uses the crt.sh API and direct CT log querying based on RFC 6962 to build continuous monitoring pipelines that catch rogue certificates, track CA behavior, and map the external attack surface. Use when working with auditing tls certificate transparency logs.
  `certificate-transparency` `CT-logs` `crt-sh` `subdomain-discovery` `TLS-monitoring`

- [auth-killer](../cybersecurity/auth-killer/) — Use when authentication and authorization bypass specialist — OAuth, SAML, JWT, SSO, MFA bypass. Use when testing login flows, breaking authentication mechanisms, or finding auth bypass vulnerabilities.
  `auth` `cybersecurity` `killer` `security` `testing`

- [automating-ioc-enrichment](../cybersecurity/automating-ioc-enrichment/) — Use when automates the enrichment of raw indicators of compromise with multi-source threat intelligence context using SOAR platforms, Python pipelines, or TIP playbooks to reduce analyst triage time and standardize enrichment outputs. Use when building automated enrichment workflows integrated with SIEM alerts, email submission pipelines, or bulk IOC processing from threat feeds.
  `SOAR` `enrichment` `IOC` `Cortex-XSOAR` `Splunk-SOAR`

- [bbot-recon](../cybersecurity/bbot-recon/) — Automated reconnaissance using BBOT (Black Lantern Security's recursive internet scanner). Use when performing bug bounty recon, attack surface management, subdomain enumeration, web.
  `bbot` `recon` `bug-bounty` `subdomain-enum` `osint`

- [binary-breaker](../cybersecurity/binary-breaker/) — Use when binary exploitation and reverse engineering for finding zero-days in compiled software. Use when analyzing binaries, finding memory corruption bugs, reverse engineering firmware, or hunting bugs in C/C++ applications.
  `binary` `breaker` `cybersecurity` `security` `exploit`

- [blue-team-digital-forensics-and-incident-response](../cybersecurity/blue-team-digital-forensics-and-incident-response/) — Use when conducting forensic endpoint investigation, disk artifact analysis, partition recovery, and incident response operations using SANS SIFT, Autopsy, The Sleuth Kit, TestDisk, Extundelete, and Recuva to reconstruct adversary activity and restore compromised systems.
  `digital-forensics` `incident-response` `data-recovery` `autopsy` `sift`

- [blue-team-threat-hunting-tools](../cybersecurity/blue-team-threat-hunting-tools/) — Use when orchestrating blue team threat hunting operations across networks and endpoints using hunt.io, threathunt.app, Validin, maltrail, SysmonSearch, procfilter, and Phishing Catcher to detect and disrupt active adversary infrastructure and campaigns.
  `threat-hunting` `blue-team` `soc` `detection`

- [blue-team-tools-catalog](../cybersecurity/blue-team-tools-catalog/) — Use when querying, evaluating, or orchestrating 70+ defensive security tools from the A-poc/BlueTeam-Tools index across threat hunting, network discovery, vulnerability management, security monitoring, and forensics.
  `blue-team` `defense` `threat-hunting` `incident-response` `soc`

- [bounty-target-finder](../cybersecurity/bounty-target-finder/) — Use when find and prioritize high-paying bug bounty programs. Use when discovering new targets, comparing bounty payouts, filtering programs by scope, or building a target pipeline for continuous hunting.
  `bounty` `cybersecurity` `finder` `money` `pipeline`

- [browser-extension-reverse](../cybersecurity/browser-extension-reverse/) — Use when reverse engineer browser extensions: unpack CRX/XPIs or load unpacked directories, audit manifest permissions for overreach, trace content and background script data flows, extract API endpoints and storage keys, and detect malicious or data-exfiltrating behavior. Use when analyzing extension security posture, suspicious extensions, or extension-based attack chains.
  `browser-extension` `reverse-engineering` `malware-analysis` `manifest` `chrome`

- [bug-chain-builder](../cybersecurity/bug-chain-builder/) — Use when chain multiple low-severity bugs into critical impact for maximum bounty payouts. Use when combining vulnerabilities, escalating impact, or when a single bug isn't enough for a high-severity report.
  `bug` `builder` `chain` `cybersecurity` `security`

- [bug-hunting](../cybersecurity/bug-hunting/) — Automated bug bounty hunting workflow — recon, hunt, validate, report. Use when testing web applications for vulnerabilities, running security assessments, or preparing bug bounty submissions.
  `bug` `cybersecurity` `hunting` `security` `testing`

- [building-adversary-infrastructure-tracking-system](../cybersecurity/building-adversary-infrastructure-tracking-system/) — Use when building an automated system to track adversary infrastructure using passive DNS, certificate transparency, WHOIS data, and IP enrichment to map and monitor threat actor command-and-control networks.
  `infrastructure-tracking` `passive-dns` `c2` `whois` `threat-actor`

- [building-attack-pattern-library-from-cti-reports](../cybersecurity/building-attack-pattern-library-from-cti-reports/) — Use when extract and catalog attack patterns from cyber threat intelligence reports into a structured STIX-based library mapped to MITRE ATT&CK for detection engineering and threat-informed defense. Use when working with building attack pattern library from cti reports.
  `attack-pattern` `cti-reports` `mitre-attack` `stix` `detection-engineering`

- [building-automated-malware-submission-pipeline](../cybersecurity/building-automated-malware-submission-pipeline/) — Use when builds an automated malware submission and analysis pipeline that collects suspicious files from endpoints and email gateways, submits them to sandbox environments and multi-engine scanners, and generates verdicts with IOCs for SIEM integration. Use when SOC teams need to scale malware analysis beyond manual sandbox submissions for high-volume alert triage.

  `soc` `malware-analysis` `sandbox` `automation` `virustotal`

- [building-c2-infrastructure-with-sliver-framework](../cybersecurity/building-c2-infrastructure-with-sliver-framework/) — Use when build and configure a resilient command-and-control infrastructure using BishopFox's Sliver C2 framework with redirectors, HTTPS listeners, and multi-operator support for authorized red team engagements. Use when building and configure a resilient command-and-control infrastructure using bishopfox's sliver.
  `red-team` `c2-framework` `sliver` `command-and-control` `adversary-simulation`

- [building-cloud-siem-with-sentinel](../cybersecurity/building-cloud-siem-with-sentinel/) — Use when this skill covers deploying Microsoft Sentinel as a cloud-native SIEM and SOAR platform for centralized security operations. It details configuring data connectors for multi-cloud log ingestion, writing KQL detection queries, building automated response playbooks with Logic Apps, and leveraging the Sentinel data lake for petabyte-scale threat hunting across AWS, Azure, and GCP security telemetry.
  `microsoft-sentinel` `cloud-siem` `kql-queries` `soar-automation` `threat-detection`

- [building-detection-rule-with-splunk-spl](../cybersecurity/building-detection-rule-with-splunk-spl/) — Use when build effective detection rules using Splunk Search Processing Language (SPL) correlation searches to identify security threats in SOC environments. Use when building effective detection rules using splunk search processing language (spl).
  `splunk` `spl` `detection-engineering` `correlation-search` `siem`

- [building-detection-rules-with-sigma](../cybersecurity/building-detection-rules-with-sigma/) — Use when builds vendor-agnostic detection rules using the Sigma rule format for threat detection across SIEM platforms including Splunk, Elastic, and Microsoft Sentinel. Use when creating portable detection logic from threat intelligence, mapping rules to MITRE ATT&CK techniques, or converting community Sigma rules into platform-specific queries using sigmac or pySigma backends.

  `soc` `sigma` `detection-rules` `siem` `mitre-attack`

- [building-devsecops-pipeline-with-gitlab-ci](../cybersecurity/building-devsecops-pipeline-with-gitlab-ci/) — Use when design and implement a comprehensive DevSecOps pipeline in GitLab CI/CD integrating SAST, DAST, container scanning, dependency scanning, and secret detection. Use when designing and implement a comprehensive devsecops pipeline in gitlab ci/cd.
  `gitlab-ci` `devsecops` `sast` `dast` `container-scanning`

- [building-identity-federation-with-saml-azure-ad](../cybersecurity/building-identity-federation-with-saml-azure-ad/) — Use when establish SAML 2.0 identity federation between on-premises Active Directory and Azure AD (Microsoft Entra ID) for seamless cross-domain authentication and SSO to cloud applications. Use when working with building identity federation with saml azure ad.
  `saml` `azure-ad` `entra-id` `federation` `identity`

- [building-identity-governance-lifecycle-process](../cybersecurity/building-identity-governance-lifecycle-process/) — Use when builds comprehensive identity governance and lifecycle management processes including joiner-mover-leaver automation, role mining, access request workflows, periodic recertification, and orphaned account remediation using IGA platforms. Activates for requests involving identity lifecycle management, JML processes, role-based access provisioning, or identity governance program design. . Use when working with building identity governance lifecycle process.
  `identity-governance` `lifecycle-management` `JML` `access-provisioning` `RBAC`

- [building-incident-response-dashboard](../cybersecurity/building-incident-response-dashboard/) — Use when builds real-time incident response dashboards in Splunk, Elastic, or Grafana to provide SOC analysts and leadership with situational awareness during active incidents, tracking affected systems, containment status, IOC spread, and response timeline. Use when IR teams need unified visibility during incident coordination and post-incident reporting.

  `soc` `dashboard` `incident-response` `splunk` `visualization`

- [building-incident-response-playbook](../cybersecurity/building-incident-response-playbook/) — Use when designs and documents structured incident response playbooks that define step-by-step procedures for specific incident types aligned with NIST SP 800-61r3 and SANS PICERL frameworks. Covers playbook structure, decision trees, escalation criteria, RACI matrices, and integration with SOAR platforms. Activates for requests involving IR playbook creation, incident response procedure documentation, response runbook development, or SOAR playbook design.
  `IR-playbook` `runbook` `NIST-800-61` `SOAR-integration` `response-procedures`

- [building-incident-timeline-with-timesketch](../cybersecurity/building-incident-timeline-with-timesketch/) — Use when build collaborative forensic incident timelines using Timesketch to ingest, normalize, and analyze multi-source event data for attack chain reconstruction and investigation documentation. Use when building collaborative forensic incident timelines using timesketch to ingest, normalize,.
  `timesketch` `timeline-analysis` `forensic-timeline` `plaso` `dfir`

- [building-ioc-defanging-and-sharing-pipeline](../cybersecurity/building-ioc-defanging-and-sharing-pipeline/) — Use when building an automated pipeline to defang indicators of compromise (URLs, IPs, domains, emails) for safe sharing and distribute them in STIX format through TAXII feeds and threat intelligence platforms.
  `ioc` `defanging` `threat-sharing` `stix` `pipeline`

- [building-ioc-enrichment-pipeline-with-opencti](../cybersecurity/building-ioc-enrichment-pipeline-with-opencti/) — Use when openCTI is an open-source platform for managing cyber threat intelligence knowledge, built on STIX 2.1 as its native data model. This skill covers building an automated IOC enrichment pipeline using O
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [building-malware-incident-communication-template](../cybersecurity/building-malware-incident-communication-template/) — Use when build structured communication templates for malware incidents including stakeholder notifications, executive briefings, technical advisories, and regulatory disclosures with severity-based escalation procedures. Use when building structured communication templates for malware incidents including stakeholder notifications,.
  `incident-communication` `malware-response` `stakeholder-notification` `crisis-communication` `executive-briefing`

- [building-patch-tuesday-response-process](../cybersecurity/building-patch-tuesday-response-process/) — Use when establish a structured operational process to triage, test, and deploy Microsoft Patch Tuesday security updates within risk-based remediation SLAs. Use when working with building patch tuesday response process.
  `patch-management` `patch-tuesday` `microsoft` `wsus` `sccm`

- [building-phishing-reporting-button-workflow](../cybersecurity/building-phishing-reporting-button-workflow/) — Use when implementing a phishing report button in email clients with automated triage workflow that analyzes user-reported suspicious emails and provides feedback to reporters.
  `phishing-reporting` `email-security` `incident-response` `security-awareness` `outlook`

- [building-ransomware-playbook-with-cisa-framework](../cybersecurity/building-ransomware-playbook-with-cisa-framework/) — Use when building a structured ransomware incident response playbook aligned with the CISA StopRansomware Guide and NIST Cybersecurity Framework. Covers preparation, detection, containment, eradication, recovery, and post-incident phases with actionable checklists. Activates for requests involving ransomware response planning, CISA compliance, incident response playbook creation, or ransomware preparedness assessment.
  `ransomware` `incident-response` `CISA` `playbook` `compliance`

- [building-red-team-c2-infrastructure-with-havoc](../cybersecurity/building-red-team-c2-infrastructure-with-havoc/) — Use when deploy and configure the Havoc C2 framework with teamserver, HTTPS listeners, redirectors, and Demon agents for authorized red team operations. Use when deploying and configure the havoc c2 framework with teamserver, https.
  `havoc-c2` `command-and-control` `red-team-infrastructure` `post-exploitation` `adversary-emulation`

- [building-role-mining-for-rbac-optimization](../cybersecurity/building-role-mining-for-rbac-optimization/) — Use when apply bottom-up and top-down role mining techniques to discover optimal RBAC roles from existing user-permission assignments, reducing role explosion and enforcing least privilege. Use when working with building role mining for rbac optimization.
  `rbac` `role-mining` `identity-governance` `access-control` `least-privilege`

- [building-soc-escalation-matrix](../cybersecurity/building-soc-escalation-matrix/) — Use when build a structured SOC escalation matrix defining severity tiers, response SLAs, escalation paths, and notification procedures for security incidents. Use when building a structured soc escalation matrix defining severity tiers, response.
  `soc` `escalation` `incident-management` `severity` `sla`

- [building-soc-metrics-and-kpi-tracking](../cybersecurity/building-soc-metrics-and-kpi-tracking/) — Use when builds SOC performance metrics and KPI tracking dashboards measuring Mean Time to Detect (MTTD), Mean Time to Respond (MTTR), alert quality ratios, analyst productivity, and detection coverage using SIEM data. Use when SOC leadership needs operational visibility, continuous improvement tracking, or executive-level reporting on security operations effectiveness.

  `soc` `metrics` `kpi` `mttd` `mttr`

- [building-soc-playbook-for-ransomware](../cybersecurity/building-soc-playbook-for-ransomware/) — Use when builds a structured SOC incident response playbook for ransomware attacks covering detection, containment, eradication, and recovery phases with specific SIEM queries, isolation procedures, and decision trees. Use when SOC teams need formalized response procedures for ransomware incidents aligned to NIST SP 800-61 and MITRE ATT&CK ransomware techniques.

  `soc` `ransomware` `incident-response` `playbook` `nist`

- [building-threat-actor-profile-from-osint](../cybersecurity/building-threat-actor-profile-from-osint/) — Use when build comprehensive threat actor profiles using open-source intelligence (OSINT) techniques to document adversary motivations, capabilities, infrastructure, and TTPs for proactive defense. Use when building comprehensive threat actor profiles using open-source intelligence (osint) techniques.
  `osint` `threat-actor` `profiling` `maltego` `spiderfoot`

- [building-threat-feed-aggregation-with-misp](../cybersecurity/building-threat-feed-aggregation-with-misp/) — Use when deploying MISP (Malware Information Sharing Platform) to aggregate, correlate, and distribute threat intelligence feeds from multiple sources for centralized IOC management and automated SIEM integration.
  `misp` `threat-feed` `aggregation` `indicator` `sharing`

- [building-threat-hunt-hypothesis-framework](../cybersecurity/building-threat-hunt-hypothesis-framework/) — Use when build a systematic threat hunt hypothesis framework that transforms threat intelligence, attack patterns, and environmental data into testable hunting hypotheses. Use when building a systematic threat hunt hypothesis framework that transforms threat.
  `threat-hunting` `methodology` `hypothesis` `threat-intelligence` `hunting-framework`

- [building-threat-intelligence-enrichment-in-splunk](../cybersecurity/building-threat-intelligence-enrichment-in-splunk/) — Use when building automated threat intelligence enrichment pipelines in Splunk Enterprise Security using lookup tables, modular inputs, and the Threat Intelligence Framework.
  `splunk` `threat-intelligence` `enrichment` `ioc` `lookup`

- [building-threat-intelligence-feed-integration](../cybersecurity/building-threat-intelligence-feed-integration/) — Use when builds automated threat intelligence feed integration pipelines connecting STIX/TAXII feeds, open-source threat intel, and commercial TI platforms into SIEM and security tools for real-time IOC matching and alerting. Use when SOC teams need to operationalize threat intelligence by automating feed ingestion, normalization, scoring, and distribution to detection systems.

  `soc` `threat-intelligence` `stix` `taxii` `misp`

- [building-threat-intelligence-platform](../cybersecurity/building-threat-intelligence-platform/) — Use when building a Threat Intelligence Platform (TIP) involves deploying and integrating multiple CTI tools into a unified system for collecting, analyzing, enriching, and disseminating threat intelligence. T. Use when working with building threat intelligence platform.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [building-vulnerability-aging-and-sla-tracking](../cybersecurity/building-vulnerability-aging-and-sla-tracking/) — Use when implement a vulnerability aging dashboard and SLA tracking system to measure remediation performance against severity-based timelines and drive accountability. Use when implementing a vulnerability aging dashboard and sla tracking system to.
  `vulnerability-management` `sla-tracking` `remediation-metrics` `aging-report` `kpi`

- [building-vulnerability-dashboard-with-defectdojo](../cybersecurity/building-vulnerability-dashboard-with-defectdojo/) — Use when deploy DefectDojo as a centralized vulnerability management dashboard with scanner integrations, deduplication, metrics tracking, and Jira ticketing workflows. Use when deploying defectdojo as a centralized vulnerability management dashboard with scanner.
  `defectdojo` `vulnerability-management` `dashboard` `deduplication` `scanner-integration`

- [building-vulnerability-exception-tracking-system](../cybersecurity/building-vulnerability-exception-tracking-system/) — Use when build a vulnerability exception and risk acceptance tracking system with approval workflows, compensating controls documentation, and expiration management. Use when building a vulnerability exception and risk acceptance tracking system with.
  `vulnerability-exception` `risk-acceptance` `compensating-controls` `exception-tracking` `vulnerability-management`

- [building-vulnerability-scanning-workflow](../cybersecurity/building-vulnerability-scanning-workflow/) — Use when builds a structured vulnerability scanning workflow using tools like Nessus, Qualys, and OpenVAS to discover, prioritize, and track remediation of security vulnerabilities across infrastructure. Use when SOC teams need to establish recurring vulnerability assessment processes, integrate scan results with SIEM alerting, and build remediation tracking dashboards.

  `soc` `vulnerability-scanning` `nessus` `qualys` `openvas`

- [bypassing-authentication-with-forced-browsing](../cybersecurity/bypassing-authentication-with-forced-browsing/) — Use when discovering and accessing unprotected pages, APIs, and administrative interfaces by enumerating URLs and bypassing authentication controls during authorized security assessments. Use when working with bypassing authentication with forced browsing.
  `penetration-testing` `authentication-bypass` `forced-browsing` `ffuf` `directory-enumeration`

- [cloud-hunter](../cybersecurity/cloud-hunter/) — Use when cloud infrastructure misconfiguration hunting for AWS, GCP, and Azure. Use when testing cloud assets, finding exposed S3 buckets, hunting IAM misconfigs, or testing serverless applications.
  `aws` `azure` `cloud` `cybersecurity` `gcp`

- [cloudflare-security-audit](../cybersecurity/cloudflare-security-audit/) — Use when orchestrating multi-phase defensive security audits, source code vulnerability review, trust boundary mapping, adversarial candidate validation, and machine-readable findings reporting.
  `security-audit` `vulnerability-review` `cloudflare` `trust-boundary` `adversarial-validation`

- [collecting-indicators-of-compromise](../cybersecurity/collecting-indicators-of-compromise/) — Use when systematically collects, categorizes, and distributes indicators of compromise (IOCs) during and after security incidents to enable detection, blocking, and threat intelligence sharing. Covers network, host, email, and behavioral indicators using STIX/TAXII formats and threat intelligence platforms. Activates for requests involving IOC collection, indicator extraction, threat indicator sharing, compromise indicators, STIX export, or IOC enrichment.
  `IOC-collection` `threat-indicators` `STIX-TAXII` `MISP` `threat-intelligence-sharing`

- [collecting-threat-intelligence-with-misp](../cybersecurity/collecting-threat-intelligence-with-misp/) — Use when mISP (Malware Information Sharing Platform) is an open-source threat intelligence platform for gathering, sharing, storing, and correlating Indicators of Compromise (IOCs) of targeted attacks, threat. Use when working with collecting threat intelligence with misp.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [collecting-volatile-evidence-from-compromised-host](../cybersecurity/collecting-volatile-evidence-from-compromised-host/) — Use when collect volatile forensic evidence from a compromised system following order of volatility, preserving memory, network connections, processes, and system state before they are lost. Use when working with collecting volatile evidence from compromised host.
  `incident-response` `dfir` `forensics` `volatile-evidence` `memory-forensics`

- [conducting-api-security-testing](../cybersecurity/conducting-api-security-testing/) — Use when conducts security testing of REST, GraphQL, and gRPC APIs to identify vulnerabilities in authentication, authorization, rate limiting, input validation, and business logic. The tester uses the OWASP API Security Top 10 as the testing framework, combining Burp Suite interception with Postman collections and custom scripts to test endpoint security at every privilege level. Use when working with conducting api security testing.
  `API-security` `OWASP-API-Top10` `REST` `GraphQL` `authorization-testing`

- [conducting-cloud-incident-response](../cybersecurity/conducting-cloud-incident-response/) — Use when responds to security incidents in cloud environments (AWS, Azure, GCP) by performing identity-based containment, cloud-native log analysis, resource isolation, and forensic evidence acquisition adapted for ephemeral cloud infrastructure. Activates for requests involving cloud incident response, AWS security incident, Azure compromise, GCP breach, cloud forensics, or cloud identity compromise. . Use when working with conducting cloud incident response.
  `cloud-IR` `AWS-forensics` `Azure-incident-response` `GCP-security` `identity-containment`

- [conducting-cloud-penetration-testing](../cybersecurity/conducting-cloud-penetration-testing/) — Use when this skill outlines methodologies for performing authorized penetration testing against AWS, Azure, and GCP cloud environments. It covers understanding the shared responsibility model for testing scope, leveraging cloud-specific attack tools like Pacu and ScoutSuite, exploiting IAM misconfigurations, testing for SSRF to cloud metadata services, and reporting findings aligned to MITRE ATT&CK Cloud matrix.
  `cloud-pentesting` `offensive-security` `aws-exploitation` `shared-responsibility` `mitre-attack-cloud`

- [conducting-domain-persistence-with-dcsync](../cybersecurity/conducting-domain-persistence-with-dcsync/) — Use when perform DCSync attacks to replicate Active Directory credentials and establish domain persistence by extracting KRBTGT, Domain Admin, and service account hashes for Golden Ticket creation. Use when performing dcsync attacks to replicate active directory credentials and establish.
  `red-team` `active-directory` `dcsync` `persistence` `credential-dumping`

- [conducting-external-reconnaissance-with-osint](../cybersecurity/conducting-external-reconnaissance-with-osint/) — Use when conducts external reconnaissance using Open Source Intelligence (OSINT) techniques to map an organization's external attack surface without directly interacting with target systems. The tester gathers information from public sources including DNS records, certificate transparency logs, search engines, social media, code repositories, and data breach databases to build a comprehensive target profile. Use when working with conducting external reconnaissance with osint.
  `OSINT` `reconnaissance` `attack-surface` `footprinting` `passive-recon`

- [conducting-full-scope-red-team-engagement](../cybersecurity/conducting-full-scope-red-team-engagement/) — Use when plan and execute a comprehensive red team engagement covering reconnaissance through post-exploitation using MITRE ATT&CK-aligned TTPs to evaluate an organization's detection and response capabilities. Use when working with conducting full scope red team engagement.
  `red-team` `adversary-emulation` `mitre-attack` `penetration-testing` `offensive-security`

- [conducting-internal-network-penetration-test](../cybersecurity/conducting-internal-network-penetration-test/) — Use when execute an internal network penetration test simulating an insider threat or post-breach attacker to identify lateral movement paths, privilege escalation vectors, and sensitive data exposure within the corporate network. Use when working with conducting internal network penetration test.
  `internal-pentest` `lateral-movement` `privilege-escalation` `Responder` `Impacket`

- [conducting-internal-reconnaissance-with-bloodhound-ce](../cybersecurity/conducting-internal-reconnaissance-with-bloodhound-ce/) — Use when conduct internal Active Directory reconnaissance using BloodHound Community Edition to map attack paths, identify privilege escalation chains, and discover misconfigurations in domain environments. Use when conducting internal active directory reconnaissance using bloodhound community edition to.
  `red-team` `reconnaissance` `bloodhound` `active-directory` `attack-paths`

- [conducting-malware-incident-response](../cybersecurity/conducting-malware-incident-response/) — Use when responding to malware infections across enterprise endpoints by identifying the malware family, determining infection vectors, assessing spread, and executing eradication procedures. Covers the full lifecycle from detection through containment, analysis, removal, and recovery. Activates for requests involving malware response, malware eradication, trojan removal, worm containment, malware triage, or infected endpoint remediation.
  `malware-response` `malware-analysis` `eradication` `endpoint-remediation` `MITRE-ATT&CK`

- [conducting-man-in-the-middle-attack-simulation](../cybersecurity/conducting-man-in-the-middle-attack-simulation/) — Use when simulates man-in-the-middle attacks using Ettercap, mitmproxy, and Bettercap in authorized environments to intercept, analyze, and modify network traffic for testing encryption enforcement, certificate validation, and detection capabilities. . Use when working with conducting man in the middle attack simulation.
  `network-security` `mitm` `bettercap` `ettercap` `mitmproxy`

- [conducting-memory-forensics-with-volatility](../cybersecurity/_deprecated/conducting-memory-forensics-with-volatility/) — Use when performing memory forensics analysis using Volatility 3 to extract evidence of malware execution, process injection, network connections, and credential theft from RAM dumps captured during incident response. Covers memory acquisition, process analysis, DLL inspection, and malware detection. Activates for requests involving memory forensics, RAM analysis, Volatility framework, memory dump investigation, volatile evidence analysis, or live memory acquisition.
  `memory-forensics` `volatility` `RAM-analysis` `process-injection` `DFIR`

- [conducting-mobile-app-penetration-test](../cybersecurity/conducting-mobile-app-penetration-test/) — Use when conducts penetration testing of iOS and Android mobile applications following the OWASP Mobile Application Security Testing Guide (MASTG) to identify vulnerabilities in data storage, network communication, authentication, cryptography, and platform-specific security controls. The tester performs static analysis of application binaries, dynamic analysis at runtime, and API security testing to evaluate the complete mobile attack surface.
  `mobile-pentest` `OWASP-MASTG` `Android-security` `iOS-security` `mobile-application-security`

- [conducting-network-penetration-test](../cybersecurity/conducting-network-penetration-test/) — Use when conducts comprehensive network penetration tests against authorized target environments by performing host discovery, port scanning, service enumeration, vulnerability identification, and controlled exploitation to assess the security posture of network infrastructure. The tester follows PTES methodology from reconnaissance through post-exploitation and reporting. Use when working with conducting network penetration test.
  `network-pentest` `Nmap` `Metasploit` `vulnerability-exploitation` `infrastructure-security`

- [conducting-pass-the-ticket-attack](../cybersecurity/conducting-pass-the-ticket-attack/) — Use when pass-the-Ticket (PtT) is a lateral movement technique that uses stolen Kerberos tickets (TGT or TGS) to authenticate to services without knowing the user's password. By extracting Kerberos tickets fro. Use when working with conducting pass the ticket attack.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [conducting-phishing-incident-response](../cybersecurity/conducting-phishing-incident-response/) — Use when responding to phishing incidents by analyzing reported emails, extracting indicators, assessing credential compromise, quarantining malicious messages across the organization, and remediating affected accounts. Covers email header analysis, URL/attachment sandboxing, and mailbox-wide purge operations. Activates for requests involving phishing response, email incident, credential phishing, spear phishing investigation, or phishing remediation.
  `phishing-response` `email-security` `credential-compromise` `email-header-analysis` `mailbox-remediation`

- [conducting-post-incident-lessons-learned](../cybersecurity/conducting-post-incident-lessons-learned/) — Use when facilitate structured post-incident reviews to identify root causes, document what worked and failed, and produce actionable recommendations to improve future incident response. Use when working with conducting post incident lessons learned.
  `incident-response` `lessons-learned` `post-incident` `after-action-review` `process-improvement`

- [conducting-social-engineering-penetration-test](../cybersecurity/conducting-social-engineering-penetration-test/) — Use when design and execute a social engineering penetration test including phishing, vishing, smishing, and physical pretexting campaigns to measure human security resilience and identify training gaps. Use when designing and execute a social engineering penetration test including phishing,.
  `social-engineering` `phishing` `vishing` `pretexting` `GoPhish`

- [conducting-social-engineering-pretext-call](../cybersecurity/conducting-social-engineering-pretext-call/) — Use when plan and execute authorized vishing (voice phishing) pretext calls to assess employee susceptibility to social engineering and evaluate security awareness controls. Use when working with conducting social engineering pretext call.
  `social-engineering` `vishing` `pretext-call` `security-awareness` `red-team`

- [conducting-spearphishing-simulation-campaign](../cybersecurity/conducting-spearphishing-simulation-campaign/) — Use when spearphishing simulation is a targeted social engineering attack vector used by red teams to gain initial access. Unlike broad phishing campaigns, spearphishing uses OSINT-derived intelligence to craf. Use when working with conducting spearphishing simulation campaign.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [conducting-wireless-network-penetration-test](../cybersecurity/conducting-wireless-network-penetration-test/) — Use when conducts authorized wireless network penetration tests to assess the security of WiFi infrastructure by testing for weak encryption protocols, captive portal bypasses, evil twin attacks, WPA2/WPA3 handshake capture, rogue access point detection, and client-side attacks. The tester evaluates wireless authentication, network segmentation, and the effectiveness of wireless intrusion detection systems. Use when working with conducting wireless network penetration test.
  `wireless-pentest` `WiFi-security` `WPA2` `WPA3` `evil-twin`

- [configuring-active-directory-tiered-model](../cybersecurity/configuring-active-directory-tiered-model/) — Use when implementing Microsoft's Enhanced Security Admin Environment (ESAE) tiered administration model for Active Directory. Covers Tier 0/1/2 separation, privileged access workstations (PAWs), administrative f
  `iam` `identity` `access-control` `active-directory` `tiered-model`

- [configuring-aws-verified-access-for-ztna](../cybersecurity/configuring-aws-verified-access-for-ztna/) — Use when configure AWS Verified Access to provide VPN-less zero trust network access to internal applications using identity and device posture verification with Cedar policy language. Use when configureing aws verified access to provide vpn-less zero trust network.
  `zero-trust` `aws` `verified-access` `ztna` `cedar-policy`

- [configuring-certificate-authority-with-openssl](../cybersecurity/configuring-certificate-authority-with-openssl/) — Use when a Certificate Authority (CA) is the trust anchor in a PKI hierarchy, responsible for issuing, signing, and revoking digital certificates. This skill covers building a two-tier CA hierarchy (Root CA +
  `cryptography` `pki` `certificate-authority` `openssl` `x509`

- [configuring-host-based-intrusion-detection](../cybersecurity/configuring-host-based-intrusion-detection/) — Use when configures host-based intrusion detection systems (HIDS) to monitor endpoint file integrity, system calls, and configuration changes for security violations. Use when deploying OSSEC, Wazuh, or AIDE for endpoint monitoring, building file integrity monitoring (FIM) policies, or meeting compliance requirements for change detection. Activates for requests involving HIDS configuration, file integrity monitoring, OSSEC/Wazuh deployment, or host-based detection.

  `endpoint` `HIDS` `Wazuh` `OSSEC` `file-integrity-monitoring`

- [configuring-hsm-for-key-storage](../cybersecurity/configuring-hsm-for-key-storage/) — Use when hardware Security Modules (HSMs) are tamper-resistant physical devices that safeguard cryptographic keys and perform cryptographic operations in a hardened environment. Keys stored in an HSM never lea. Use when working with configuring hsm for key storage.
  `cryptography` `hsm` `key-management` `pkcs11` `hardware-security`

- [configuring-identity-aware-proxy-with-google-iap](../cybersecurity/configuring-identity-aware-proxy-with-google-iap/) — Use when configuring Google Cloud Identity-Aware Proxy (IAP) to enforce per-request identity verification for Compute Engine, App Engine, Cloud Run, and GKE services using access levels, context-aware policies, and programmatic access with service accounts. . Use when working with configuring identity aware proxy with google iap.
  `google-iap` `identity-aware-proxy` `gcp` `zero-trust` `access-context-manager`

- [configuring-ldap-security-hardening](../cybersecurity/configuring-ldap-security-hardening/) — Use when hardening LDAP directory services against common attacks including credential harvesting, LDAP injection, anonymous binding, and channel binding bypass. Covers LDAPS enforcement, channel binding, LDAP si
  `iam` `identity` `access-control` `ldap` `directory-services`

- [configuring-microsegmentation-for-zero-trust](../cybersecurity/configuring-microsegmentation-for-zero-trust/) — Use when configure microsegmentation policies to enforce least-privilege workload-to-workload access using tools like VMware NSX, Illumio, and Calico, preventing lateral movement in zero trust architectures. Use when configureing microsegmentation policies to enforce least-privilege workload-to-workload access using tools.
  `zero-trust` `microsegmentation` `network-access` `lateral-movement` `network-security`

- [configuring-multi-factor-authentication-with-duo](../cybersecurity/configuring-multi-factor-authentication-with-duo/) — Use when deploying Cisco Duo multi-factor authentication across enterprise applications, VPN, RDP, and SSH access points. This skill covers Duo integration methods, adaptive authentication policies, device trust
  `iam` `identity` `access-control` `authentication` `mfa`

- [configuring-network-segmentation-with-vlans](../cybersecurity/configuring-network-segmentation-with-vlans/) — Use when designs and implements VLAN-based network segmentation on managed switches to isolate network zones, enforce access control between segments, and reduce the attack surface by limiting lateral movement paths in enterprise network environments. . Use when working with configuring network segmentation with vlans.
  `network-security` `vlan` `network-segmentation` `switch-security` `802.1q`

- [configuring-oauth2-authorization-flow](../cybersecurity/configuring-oauth2-authorization-flow/) — Use when configuring secure OAuth 2.0 authorization flows including Authorization Code with PKCE, Client Credentials, and Device Authorization Grant. This skill covers flow selection, PKCE implementation, token
  `iam` `identity` `access-control` `authentication` `authorization`

- [configuring-pfsense-firewall-rules](../cybersecurity/configuring-pfsense-firewall-rules/) — Use when configures pfSense firewall rules, NAT policies, VPN tunnels, and traffic shaping to enforce network segmentation, control traffic flow, and protect internal network zones in enterprise and small-to-medium business environments. . Use when working with configuring pfsense firewall rules.
  `network-security` `pfsense` `firewall` `nat` `network-segmentation`

- [configuring-snort-ids-for-intrusion-detection](../cybersecurity/configuring-snort-ids-for-intrusion-detection/) — Use when installs, configures, and tunes Snort 3 intrusion detection system to monitor network traffic for malicious activity using custom and community rulesets, preprocessors, and alert output plugins on authorized network segments. . Use when working with configuring snort ids for intrusion detection.
  `network-security` `snort` `ids` `intrusion-detection` `rule-writing`

- [configuring-suricata-for-network-monitoring](../cybersecurity/configuring-suricata-for-network-monitoring/) — Use when deploys and configures Suricata IDS/IPS with Emerging Threats rulesets, EVE JSON logging, and custom rules for real-time network traffic inspection, threat detection, and integration with SIEM platforms for centralized security monitoring. . Use when working with configuring suricata for network monitoring.
  `network-security` `suricata` `ids` `ips` `network-monitoring`

- [configuring-tls-1-3-for-secure-communications](../cybersecurity/configuring-tls-1-3-for-secure-communications/) — Use when tLS 1.3 (RFC 8446) is the latest version of the Transport Layer Security protocol, providing significant improvements over TLS 1.2 in both security and performance. It reduces handshake latency to 1-R. Use when working with configuring tls 1 3 for secure communications.
  `cryptography` `tls` `ssl` `transport-security` `network-security`

- [configuring-windows-defender-advanced-settings](../cybersecurity/configuring-windows-defender-advanced-settings/) — Use when configuring Microsoft Defender for Endpoint (MDE) advanced protection settings including attack surface reduction rules, controlled folder access, network protection, and exploit protection. Use when hardening Windows endpoints beyond default Defender settings, deploying enterprise-grade endpoint protection, or meeting compliance requirements for advanced malware defense.
  `endpoint` `windows-security` `Microsoft-Defender` `ASR` `exploit-protection`

- [configuring-windows-event-logging-for-detection](../cybersecurity/configuring-windows-event-logging-for-detection/) — Use when configures Windows Event Logging with advanced audit policies to generate high-fidelity security events for threat detection and forensic investigation. Use when enabling audit policies for logon events, process creation, privilege use, and object access to feed SIEM detection rules. Activates for requests involving Windows audit policy, event log configuration, security logging, or detection-oriented logging.

  `endpoint` `windows-security` `event-logging` `audit-policy` `detection-engineering`

- [configuring-zscaler-private-access-for-ztna](../cybersecurity/configuring-zscaler-private-access-for-ztna/) — Use when configuring Zscaler Private Access (ZPA) to replace traditional VPN with zero trust network access by deploying App Connectors, defining application segments, configuring access policies based on user identity and device posture, and integrating with IdPs. . Use when working with configuring zscaler private access for ztna.
  `zscaler` `zpa` `ztna` `zero-trust` `app-connector`

- [containing-active-breach](../cybersecurity/containing-active-breach/) — Use when executes containment strategies to stop active adversary operations and prevent lateral movement during a confirmed security breach. Implements short-term and long-term containment using network segmentation, endpoint isolation, credential revocation, and access control modifications. Activates for requests involving breach containment, lateral movement prevention, network isolation, active threat containment, or live incident response.
'.
  `breach-containment` `lateral-movement` `network-isolation` `credential-revocation` `live-response`

- [continuous-hunter](../cybersecurity/continuous-hunter/) — Automated continuous bug hunting pipeline that runs 24/7 across multiple targets. Use when setting up persistent hunting, automating the find-report cycle, or scaling bug bounty income through automation.
  `continuous` `cybersecurity` `hunter` `pipeline` `security`

- [correlating-security-events-in-qradar](../cybersecurity/correlating-security-events-in-qradar/) — Use when correlates security events in IBM QRadar SIEM using AQL (Ariel Query Language), custom rules, building blocks, and offense management to detect multi-stage attacks across network, endpoint, and application log sources. Use when SOC analysts need to investigate QRadar offenses, build correlation rules, or tune detection logic for reducing false positives.

  `soc` `qradar` `siem` `aql` `correlation`

- [correlating-threat-campaigns](../cybersecurity/correlating-threat-campaigns/) — Use when correlates disparate security incidents, IOCs, and adversary behaviors across time and organizations to identify unified threat campaigns, attribute them to common threat actors, and extract shared indicators for improved detection. Use when multiple incidents exhibit overlapping indicators, when sector-wide attack campaigns require cross-organizational analysis, or when building campaign-level intelligence products.
  `campaign-analysis` `correlation` `MISP` `ATT&CK` `threat-actor`

- [crypto-breaker](../cybersecurity/crypto-breaker/) — Use when cryptographic attack techniques for breaking implementations, side-channel attacks, and exploiting crypto weaknesses. Use when assessing crypto implementations, finding side-channel leaks, or breaking custom cryptography.
  `breaker` `crypto` `cybersecurity` `security` `threat-defense`

- [cybersecurity-router](../cybersecurity/cybersecurity-router/) — Use when starting any cybersecurity task — master router that determines the testing phase (Recon/Validation/Exploitation/Post-Exploitation) and routes to the correct specialized skill (Recon, Web/API/Infra/AD/Cloud/Mobile/Binary/Crypto/Forensics/Threat Intel).
  `penetration-testing` `bug-bounty` `security-assessment` `red-teaming` `threat-hunting`

- [decepticon-red-team](../cybersecurity/decepticon-red-team/) — Use when autonomous red team agent executing full attack chains with domain specialists. Use when running autonomous red team operations, simulating end-to-end attack chains, or planning engagements.
  `red-team` `autonomous` `attack-chain` `mitre-attack` `engagement-planning`

- [defi-incident-analysis](../cybersecurity/defi-incident-analysis/) — Use when analyze DeFi security incidents including flash loan attacks, oracle manipulation, reentrancy exploits, bridge hacks, and governance attacks to reconstruct attack chains and identify root causes. Use when investigating DeFi protocol exploits, analyzing smart contract attacks, or writing incident post-mortems.
  `blockchain` `defi` `incident` `analysis` `flash-loan`

- [deobfuscating-javascript-malware](../cybersecurity/deobfuscating-javascript-malware/) — Use when deobfuscates malicious JavaScript code used in web-based attacks, phishing pages, and dropper scripts by reversing encoding layers, eval chains, string manipulation, and control flow obfuscation to reveal the original malicious logic. Activates for requests involving JavaScript malware analysis, script deobfuscation, web skimmer analysis, or obfuscated dropper investigation. . Use when working with deobfuscating javascript malware.
  `malware` `JavaScript` `deobfuscation` `web-malware` `script-analysis`

- [deobfuscating-powershell-obfuscated-malware](../cybersecurity/deobfuscating-powershell-obfuscated-malware/) — Use when systematically deobfuscate multi-layer PowerShell malware using AST analysis, dynamic tracing, and tools like PSDecode and PowerDecode to reveal hidden payloads and C2 infrastructure. Use when working with deobfuscating powershell obfuscated malware.
  `powershell` `deobfuscation` `malware-analysis` `scripting` `obfuscation`

- [deploying-active-directory-honeytokens](../cybersecurity/deploying-active-directory-honeytokens/) — Use when deploys deception-based honeytokens in Active Directory including fake privileged accounts with AdminCount=1, fake SPNs for Kerberoasting detection (honeyroasting), decoy GPOs with cpassword traps, and fake BloodHound paths. Monitors Windows Security Event IDs 4769, 4625, 4662, 5136 for honeytoken interaction. Use when implementing AD deception defenses for detecting lateral movement, credential theft, and reconnaissance.

  `active-directory` `honeytokens` `kerberoasting` `deception` `detection`

- [deploying-cloudflare-access-for-zero-trust](../cybersecurity/deploying-cloudflare-access-for-zero-trust/) — Use when deploying Cloudflare Access with Cloudflare Tunnel to provide zero trust access to self-hosted and private applications, configuring identity-aware access policies, device posture checks, and WARP client enrollment for VPN replacement. . Use when working with deploying cloudflare access for zero trust.
  `cloudflare` `cloudflare-access` `zero-trust` `cloudflare-tunnel` `warp`

- [deploying-decoy-files-for-ransomware-detection](../cybersecurity/deploying-decoy-files-for-ransomware-detection/) — Use when deploys canary files (honeytokens) across file systems to detect ransomware encryption activity in real time. Uses strategically placed decoy documents monitored via file integrity monitoring or OS-level watchdogs to trigger alerts when ransomware modifies or encrypts them. Activates for requests involving ransomware canary deployment, honeyfile setup, deception-based ransomware detection, or file integrity monitoring for encryption.
'.
  `ransomware` `detection` `canary-files` `honeytokens` `deception`

- [deploying-edr-agent-with-crowdstrike](../cybersecurity/deploying-edr-agent-with-crowdstrike/) — Use when deploys and configures CrowdStrike Falcon EDR agents across enterprise endpoints to enable real-time threat detection, behavioral analysis, and automated response. Use when onboarding endpoints to EDR coverage, configuring detection policies, or integrating Falcon telemetry with SIEM platforms. Activates for requests involving CrowdStrike deployment, Falcon sensor installation, EDR policy configuration, or endpoint detection and response.

  `endpoint` `edr` `CrowdStrike` `Falcon` `threat-detection`

- [deploying-osquery-for-endpoint-monitoring](../cybersecurity/deploying-osquery-for-endpoint-monitoring/) — Use when deploys and configures osquery for real-time endpoint monitoring using SQL-based queries to inspect running processes, open ports, installed software, and system configuration. Use when building visibility into endpoint state, threat hunting across fleet, or implementing compliance monitoring. Activates for requests involving osquery deployment, endpoint visibility, fleet management, or SQL-based endpoint querying.

  `endpoint` `osquery` `endpoint-monitoring` `threat-hunting` `fleet-management`

- [deploying-palo-alto-prisma-access-zero-trust](../cybersecurity/deploying-palo-alto-prisma-access-zero-trust/) — Use when deploying Palo Alto Networks Prisma Access for SASE-based zero trust network access using GlobalProtect agents, ZTNA Connectors, security policy enforcement, and integration with Strata Cloud Manager for unified security management. . Use when working with deploying palo alto prisma access zero trust.
  `prisma-access` `palo-alto` `ztna` `sase` `globalprotect`

- [deploying-ransomware-canary-files](../cybersecurity/deploying-ransomware-canary-files/) — Use when deploys and monitors ransomware canary files across critical directories using Python's watchdog library for real-time filesystem event detection. Places strategically named decoy files that mimic high-value targets (financial records, credentials, database exports) in locations ransomware typically enumerates first. Use when working with deploying ransomware canary files.
  `ransomware` `canary-files` `watchdog` `detection` `early-warning`

- [deploying-software-defined-perimeter](../cybersecurity/deploying-software-defined-perimeter/) — Use when deploy a Software-Defined Perimeter using the CSA v2.0 specification with Single Packet Authorization, mutual TLS, and SDP controller/gateway configuration to enforce zero trust network access. Use when deploying a software-defined perimeter using the csa v2.0 specification with.
  `zero-trust` `sdp` `software-defined-perimeter` `network-access` `ztna`

- [deploying-tailscale-for-zero-trust-vpn](../cybersecurity/deploying-tailscale-for-zero-trust-vpn/) — Use when deploy and configure Tailscale as a WireGuard-based zero trust mesh VPN with identity-aware access controls, ACLs, and exit nodes for secure peer-to-peer connectivity. Use when deploying and configure tailscale as a wireguard-based zero trust mesh.
  `zero-trust` `tailscale` `wireguard` `mesh-vpn` `ztna`

- [detecting-ai-model-prompt-injection-attacks](../cybersecurity/detecting-ai-model-prompt-injection-attacks/) — Use when detecting prompt injection attacks targeting LLM-based applications using two layers — regex signature matching over normalized input plus weighted heuristic scoring. Stdlib only, no transformer. Detector runs on user inputs before they reach the model, flagging direct overrides, role-play escapes, instruction hijacking, encoding/obfuscation, policy-layer impersonation, anti-detector framing, and indirect injection carriers.
  `prompt-injection` `LLM-security` `OWASP-LLM-Top10` `input-validation`

- [detecting-anomalies-in-industrial-control-systems](../cybersecurity/detecting-anomalies-in-industrial-control-systems/) — Use when this skill covers deploying anomaly detection systems for industrial control environments using machine learning models trained on OT network baselines, physics-based process models, and behavioral analysis of industrial protocol communications. It addresses building normal behavior profiles for SCADA polling patterns, detecting deviations in Modbus/DNP3/OPC UA traffic, identifying rogue devices, and correlating network anomalies with physical process data from historians.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [detecting-anomalous-authentication-patterns](../cybersecurity/detecting-anomalous-authentication-patterns/) — Use when detects anomalous authentication patterns using UEBA analytics, statistical baselines, and machine learning models to identify impossible travel, credential stuffing, brute force, password spraying, and compromised account behaviors across authentication logs. Activates for requests involving authentication anomaly detection, login behavior analysis, UEBA implementation, or suspicious sign-in investigation. . Use when working with detecting anomalous authentication patterns.
  `UEBA` `authentication-anomaly` `impossible-travel` `brute-force` `credential-stuffing`

- [detecting-api-enumeration-attacks](../cybersecurity/detecting-api-enumeration-attacks/) — Use when detect and prevent API enumeration attacks including BOLA and IDOR exploitation by monitoring sequential identifier access patterns and authorization failures. Use when detecting and prevent api enumeration attacks including bola and idor.
  `api-security` `enumeration` `bola` `idor` `broken-object-level-authorization`

- [detecting-arp-poisoning-in-network-traffic](../cybersecurity/detecting-arp-poisoning-in-network-traffic/) — Use when detect and prevent ARP spoofing attacks using ARPWatch, Dynamic ARP Inspection, Wireshark analysis, and custom monitoring scripts to protect against man-in-the-middle interception. Use when detecting and prevent arp spoofing attacks using arpwatch, dynamic arp.
  `arp-poisoning` `arp-spoofing` `mitm` `dynamic-arp-inspection` `arpwatch`

- [detecting-attacks-on-historian-servers](../cybersecurity/detecting-attacks-on-historian-servers/) — Use when detect cyber attacks targeting OT historian servers (OSIsoft PI, Ignition, Wonderware) that sit at the IT/OT boundary and serve as pivot points for lateral movement between enterprise and control networks, including data manipulation, unauthorized queries, and exploitation of historian-specific vulnerabilities. . Use when working with detecting attacks on historian servers.
  `ot-security` `ics` `historian` `osisoft-pi` `ignition`

- [detecting-attacks-on-scada-systems](../cybersecurity/detecting-attacks-on-scada-systems/) — Use when this skill covers detecting cyber attacks targeting Supervisory Control and Data Acquisition (SCADA) systems including man-in-the-middle attacks on industrial protocols, unauthorized command injection into PLCs, HMI compromise, historian data manipulation, and denial-of-service against control system communications. It leverages OT-specific intrusion detection systems, industrial protocol anomaly detection, and process data analytics to identify attacks that traditional IT security t...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [detecting-aws-cloudtrail-anomalies](../cybersecurity/detecting-aws-cloudtrail-anomalies/) — Use when detect unusual API call patterns in AWS CloudTrail logs using boto3, statistical baselining, and behavioral analysis to identify credential compromise, privilege escalation, and unauthorized resource access. Use when detecting unusual api call patterns in aws cloudtrail logs using.
  `cloud-security` `aws` `cloudtrail` `anomaly-detection` `threat-detection`

- [detecting-aws-credential-exposure-with-trufflehog](../cybersecurity/detecting-aws-credential-exposure-with-trufflehog/) — Use when detecting exposed AWS credentials in source code repositories, CI/CD pipelines, and configuration files using TruffleHog, git-secrets, and AWS-native detection mechanisms to prevent credential theft and unauthorized account access. . Use when working with detecting aws credential exposure with trufflehog.
  `cloud-security` `aws` `credential-exposure` `trufflehog` `secrets-detection`

- [detecting-aws-guardduty-findings-automation](../cybersecurity/detecting-aws-guardduty-findings-automation/) — Use when automating AWS GuardDuty threat detection findings processing using EventBridge and Lambda to enable real-time incident response, automatic quarantine of compromised resources, and security notification workflows.
  `aws` `guardduty` `eventbridge` `lambda` `threat-detection`

- [detecting-aws-iam-privilege-escalation](../cybersecurity/detecting-aws-iam-privilege-escalation/) — Use when detect AWS IAM privilege escalation paths using boto3 and Cloudsplaining policy analysis to identify overly permissive policies, dangerous permission combinations, and least-privilege violations. Use when detecting aws iam privilege escalation paths using boto3 and cloudsplaining.
  `aws` `iam` `privilege-escalation` `cloudsplaining` `boto3`

- [detecting-azure-lateral-movement](../cybersecurity/detecting-azure-lateral-movement/) — Use when detect lateral movement in Azure AD/Entra ID environments using Microsoft Graph API audit logs, Azure Sentinel KQL hunting queries, and sign-in anomaly correlation to identify privilege escalation, token theft, and cross-tenant pivoting. Use when detecting lateral movement in azure ad/entra id environments using microsoft.
  `azure` `entra-id` `lateral-movement` `sentinel` `kql`

- [detecting-azure-service-principal-abuse](../cybersecurity/detecting-azure-service-principal-abuse/) — Use when detect and investigate Azure service principal abuse including privilege escalation, credential compromise, admin consent bypass, and unauthorized enumeration in Microsoft Entra ID environments. Use when detecting and investigate azure service principal abuse including privilege escalation,.
  `azure` `entra-id` `service-principal` `privilege-escalation` `credential-abuse`

- [detecting-azure-storage-account-misconfigurations](../cybersecurity/detecting-azure-storage-account-misconfigurations/) — Use when audit Azure Blob and ADLS storage accounts for public access exposure, weak or long-lived SAS tokens, missing encryption at rest, disabled HTTPS-only traffic, and outdated TLS versions using the azure-mgmt-storage Python SDK. Use when auditing azure blob and adls storage accounts for public access.
  `Azure` `storage-accounts` `blob-storage` `ADLS` `SAS-tokens`

- [detecting-beaconing-patterns-with-zeek](../cybersecurity/detecting-beaconing-patterns-with-zeek/) — Use when performs statistical analysis of Zeek conn.log connection intervals to detect C2 beaconing patterns. Uses the ZAT library to load Zeek logs into Pandas DataFrames, calculates inter-arrival time standard deviation, and flags periodic connections with low jitter. Use when hunting for command-and-control callbacks in network data.

  `detecting` `beaconing` `patterns` `with`

- [detecting-bluetooth-low-energy-attacks](../cybersecurity/detecting-bluetooth-low-energy-attacks/) — Use when detects and analyzes Bluetooth Low Energy (BLE) security attacks including sniffing, replay attacks, GATT enumeration abuse, and Man-in-the-Middle interception. Uses Ubertooth One and nRF52840 sniffers for packet capture, the bleak Python library for GATT service enumeration, and crackle for BLE encryption cracking. Use when assessing IoT device BLE security, monitoring for BLE-based attacks on wireless infrastructure, or performing authorized BLE penetration testing.
  `ble` `bluetooth` `ubertooth` `nrf-sniffer` `gatt`

- [detecting-broken-object-property-level-authorization](../cybersecurity/detecting-broken-object-property-level-authorization/) — Use when detect and test for OWASP API3:2023 Broken Object Property Level Authorization vulnerabilities including excessive data exposure and mass assignment attacks. Use when detecting and test for owasp api3:2023 broken object property level.
  `api-security` `bopla` `owasp-api3` `mass-assignment` `excessive-data-exposure`

- [detecting-business-email-compromise](../cybersecurity/detecting-business-email-compromise/) — Use when business Email Compromise (BEC) is a sophisticated fraud scheme where attackers impersonate executives, vendors, or trusted partners to trick employees into transferring funds, sharing sensitive data,. Use when working with detecting business email compromise.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [detecting-cloud-threats-with-guardduty](../cybersecurity/detecting-cloud-threats-with-guardduty/) — Use when this skill teaches security teams how to deploy and operationalize Amazon GuardDuty for continuous threat detection across AWS accounts and workloads. It covers enabling protection plans for S3, EKS, EC2 runtime monitoring, and Lambda, interpreting finding severity levels, and building automated response workflows using EventBridge and Lambda.
  `amazon-guardduty` `threat-detection` `aws-security` `runtime-monitoring` `cloud-soc`

- [detecting-command-and-control-over-dns](../cybersecurity/detecting-command-and-control-over-dns/) — Use when detecting command-and-control (C2) communications tunneled through DNS protocol including DNS tunneling tools (Iodine, dnscat2, dns2tcp, Cobalt Strike DNS beacon), domain generation algorithms (DGA), encoded payload delivery via TXT/CNAME records, and DNS beaconing patterns. Covers Shannon entropy analysis of query subdomains, statistical anomaly detection, ML-based DGA classification, passive DNS correlation, and Zeek/Suricata signature development.
  `dns` `c2` `tunneling` `dga` `network-forensics`

- [detecting-compromised-cloud-credentials](../cybersecurity/detecting-compromised-cloud-credentials/) — Use when detecting compromised cloud credentials across AWS, Azure, and GCP by analyzing anomalous API activity, impossible travel patterns, unauthorized resource provisioning, and credential abuse indicators using GuardDuty, Defender for Identity, and SCC Event Threat Detection. . Use when working with detecting compromised cloud credentials.
  `cloud-security` `credential-compromise` `threat-detection` `guardduty` `incident-response`

- [detecting-container-drift-at-runtime](../cybersecurity/detecting-container-drift-at-runtime/) — Use when detect unauthorized modifications to running containers by monitoring for binary execution drift, file system changes, and configuration deviations from the original container image. Use when detecting unauthorized modifications to running containers by monitoring for binary.
  `container-drift` `runtime-security` `immutable-containers` `falco` `kubernetes`

- [detecting-container-escape-attempts](../cybersecurity/detecting-container-escape-attempts/) — Use when container escape is a critical attack technique where an adversary breaks out of container isolation to access the host system or other containers. Detection involves monitoring for escape indicators. Use when working with detecting container escape attempts.
  `containers` `kubernetes` `docker` `security` `runtime-security`

- [detecting-container-escape-with-falco-rules](../cybersecurity/detecting-container-escape-with-falco-rules/) — Use when detect container escape attempts in real-time using Falco runtime security rules that monitor syscalls, file access, and privilege escalation. Use when detecting container escape attempts in real-time using falco runtime security.
  `falco` `container-escape` `runtime-security` `syscall-monitoring` `kubernetes`

- [detecting-credential-dumping-techniques](../cybersecurity/detecting-credential-dumping-techniques/) — Use when detect LSASS credential dumping, SAM database extraction, and NTDS.dit theft using Sysmon Event ID 10, Windows Security logs, and SIEM correlation rules. Use when detecting lsass credential dumping, sam database extraction, and ntds.dit theft.
  `credential-dumping` `lsass` `mimikatz` `sysmon` `active-directory`

- [detecting-cryptomining-in-cloud](../cybersecurity/detecting-cryptomining-in-cloud/) — Use when this skill teaches security teams how to detect and respond to unauthorized cryptocurrency mining operations in cloud environments. It covers identifying cryptomining indicators through compute usage anomalies, network traffic patterns to mining pools, GuardDuty CryptoCurrency findings, and runtime process monitoring on EC2, ECS, EKS, and Azure Automation workloads.
  `cryptomining-detection` `cloud-abuse` `resource-hijacking` `guardduty-crypto` `cost-anomaly`

- [detecting-dcsync-attack-in-active-directory](../cybersecurity/detecting-dcsync-attack-in-active-directory/) — Use when detect DCSync attacks where adversaries abuse Active Directory replication privileges to extract password hashes by monitoring for non-domain-controller accounts requesting directory replication via DsGetNCChanges. Use when detecting dcsync attacks where adversaries abuse active directory replication privileges.
  `threat-hunting` `active-directory` `dcsync` `credential-theft` `mitre-t1003-006`

- [detecting-deepfake-audio-in-vishing-attacks](../cybersecurity/detecting-deepfake-audio-in-vishing-attacks/) — Use when detecting AI-generated deepfake audio used in voice phishing (vishing) attacks by extracting spectral features (MFCC, spectral centroid, spectral contrast, zero-crossing rate) and classifying samples with machine learning models. Supports batch analysis of audio files, generating confidence scores, and produces forensic reports.
  `deepfake-detection` `vishing` `audio-forensics` `MFCC` `spectral-analysis`

- [detecting-dll-sideloading-attacks](../cybersecurity/detecting-dll-sideloading-attacks/) — Use when detect DLL side-loading attacks where adversaries place malicious DLLs alongside legitimate applications to hijack execution flow for defense evasion. Use when detecting dll side-loading attacks where adversaries place malicious dlls alongside.
  `threat-hunting` `mitre-attack` `dll-sideloading` `defense-evasion` `t1574`

- [detecting-dnp3-protocol-anomalies](../cybersecurity/detecting-dnp3-protocol-anomalies/) — Use when detect anomalies in DNP3 (Distributed Network Protocol 3) communications used in SCADA systems by monitoring for unauthorized control commands, firmware update attempts, protocol violations, and deviations from baseline traffic patterns using deep packet inspection and machine learning approaches. . Use when working with detecting dnp3 protocol anomalies.
  `ot-security` `ics` `dnp3` `scada` `anomaly-detection`

- [detecting-dns-exfiltration-with-dns-query-analysis](../cybersecurity/detecting-dns-exfiltration-with-dns-query-analysis/) — Use when detect data exfiltration through DNS tunneling by analyzing query entropy, subdomain length, query volume, TXT record abuse, and response payload sizes using passive DNS monitoring. Use when detecting data exfiltration through dns tunneling by analyzing query entropy,.
  `dns-exfiltration` `dns-tunneling` `data-exfiltration` `threat-detection` `entropy-analysis`

- [detecting-email-account-compromise](../cybersecurity/detecting-email-account-compromise/) — Use when detect compromised O365 and Google Workspace email accounts by analyzing inbox rule creation, suspicious sign-in locations, mail forwarding rules, and unusual API access patterns via Microsoft Graph and audit logs. Use when detecting compromised o365 and google workspace email accounts by analyzing.
  `email-compromise` `office365` `microsoft-graph` `bec` `inbox-rules`

- [detecting-email-forwarding-rules-attack](../cybersecurity/detecting-email-forwarding-rules-attack/) — Use when detect malicious email forwarding rules created by adversaries to maintain persistent access to email communications for intelligence collection and BEC attacks. Use when detecting malicious email forwarding rules created by adversaries to maintain.
  `threat-hunting` `mitre-attack` `email-forwarding` `persistence` `bec`

- [detecting-evasion-techniques-in-endpoint-logs](../cybersecurity/detecting-evasion-techniques-in-endpoint-logs/) — Use when detects defense evasion techniques used by adversaries in endpoint logs including log tampering, timestomping, process injection, and security tool disabling. Use when investigating suspicious endpoint behavior, building detection rules for evasion tactics, or conducting threat hunting for stealthy adversary activity. Activates for requests involving evasion detection, defense evasion analysis, log tampering detection, or MITRE ATT&CK TA0005.

  `endpoint` `edr` `threat-hunting` `defense-evasion` `MITRE-ATT&CK`

- [detecting-exfiltration-over-dns-with-zeek](../cybersecurity/_deprecated/detecting-exfiltration-over-dns-with-zeek/) — Use when detect DNS-based data exfiltration by analyzing Zeek dns.log for high-entropy subdomains and anomalous query patterns. Use when detecting dns-based data exfiltration by analyzing zeek dns.log for high-entropy.
  `dns-exfiltration` `zeek` `entropy-analysis` `threat-hunting`

- [detecting-fileless-attacks-on-endpoints](../cybersecurity/_deprecated/detecting-fileless-attacks-on-endpoints/) — Use when detects fileless malware and in-memory attacks that execute entirely in RAM without writing persistent files to disk, evading traditional antivirus. Use when building detections for PowerShell-based attacks, reflective DLL injection, WMI persistence, and registry-resident malware. Activates for requests involving fileless malware detection, in-memory attacks, PowerShell exploitation, or living-off-the-land techniques.

  `endpoint` `fileless-malware` `memory-attacks` `PowerShell` `detection-engineering`

- [detecting-fileless-malware-techniques](../cybersecurity/detecting-fileless-malware-techniques/) — Use when detects and analyzes fileless malware that operates entirely in memory using PowerShell, WMI, .NET reflection, registry-resident payloads, and living-off-the-land binaries (LOLBins) without writing traditional executable files to disk. Activates for requests involving fileless threat detection, in-memory malware investigation, LOLBin abuse analysis, or WMI persistence examination. . Use when working with detecting fileless malware techniques.
  `malware` `fileless` `LOLBins` `memory-analysis` `detection`

- [detecting-golden-ticket-attacks-in-kerberos-logs](../cybersecurity/detecting-golden-ticket-attacks-in-kerberos-logs/) — Use when detect Golden Ticket attacks in Active Directory by analyzing Kerberos TGT anomalies including mismatched encryption types, impossible ticket lifetimes, non-existent accounts, and forged PAC signatures in domain controller event logs. Use when detecting golden ticket attacks in active directory by analyzing kerberos.
  `threat-hunting` `golden-ticket` `kerberos` `active-directory` `mitre-t1558-001`

- [detecting-golden-ticket-forgery](../cybersecurity/_deprecated/detecting-golden-ticket-forgery/) — Use when detect Kerberos Golden Ticket forgery by analyzing Windows Event ID 4769 for RC4 encryption downgrades (0x17), abnormal ticket lifetimes, and krbtgt account anomalies in Splunk and Elastic SIEM. Use when detecting kerberos golden ticket forgery by analyzing windows event id.
  `golden-ticket` `kerberos` `active-directory` `mimikatz` `splunk`

- [detecting-insider-data-exfiltration-via-dlp](../cybersecurity/detecting-insider-data-exfiltration-via-dlp/) — Use when detects insider data exfiltration by analyzing DLP policy violations, file access patterns, upload volume anomalies, and off-hours activity in endpoint and cloud logs. Uses pandas for behavioral analytics and statistical baselines. Use when investigating insider threats or building user behavior analytics for data loss prevention.

  `detecting` `insider` `data` `exfiltration`

- [detecting-insider-threat-behaviors](../cybersecurity/detecting-insider-threat-behaviors/) — Use when detect insider threat behavioral indicators including unusual data access, off-hours activity, mass file downloads, privilege abuse, and resignation-correlated data theft. Use when detecting insider threat behavioral indicators including unusual data access, off-hours.
  `threat-hunting` `mitre-attack` `insider-threat` `data-theft` `ueba`

- [detecting-insider-threat-with-ueba](../cybersecurity/detecting-insider-threat-with-ueba/) — Use when implement User and Entity Behavior Analytics using Elasticsearch/OpenSearch to build behavioral baselines, calculate anomaly scores, perform peer group analysis, and detect insider threat indicators such as data exfiltration, privilege abuse, and unauthorized access patterns. Use when implementing user and entity behavior analytics using elasticsearch/opensearch to build.
  `ueba` `insider-threat` `anomaly-detection` `elasticsearch` `behavior-analytics`

- [detecting-kerberoasting-attacks](../cybersecurity/detecting-kerberoasting-attacks/) — Use when detect Kerberoasting attacks by monitoring for anomalous Kerberos TGS requests targeting service accounts with SPNs for offline password cracking. Use when detecting kerberoasting attacks by monitoring for anomalous kerberos tgs requests.
  `threat-hunting` `mitre-attack` `kerberoasting` `credential-access` `kerberos`

- [detecting-lateral-movement-in-network](../cybersecurity/detecting-lateral-movement-in-network/) — Use when identifies lateral movement techniques in enterprise networks by analyzing authentication logs, network flows, SMB traffic, and RDP sessions using Zeek, Velociraptor, and SIEM correlation rules to detect attackers moving between systems. . Use when working with detecting lateral movement in network.
  `network-security` `lateral-movement` `threat-detection` `siem` `pass-the-hash`

- [detecting-lateral-movement-with-splunk](../cybersecurity/detecting-lateral-movement-with-splunk/) — Use when detect adversary lateral movement across networks using Splunk SPL queries against Windows authentication logs, SMB traffic, and remote service abuse. Use when detecting adversary lateral movement across networks using splunk spl queries.
  `threat-hunting` `mitre-attack` `lateral-movement` `splunk` `siem`

- [detecting-lateral-movement-with-zeek](../cybersecurity/detecting-lateral-movement-with-zeek/) — Use when detect lateral movement in network traffic using Zeek (formerly Bro) log analysis. Parses conn.log, smb_mapping.log, smb_files.log, dce_rpc.log, kerberos.log, and ntlm.log to identify SMB file transfers, NTLM account spray activity, remote service execution, and anomalous internal connections. . Use when working with detecting lateral movement with zeek.
  `zeek` `lateral-movement` `smb` `dce-rpc` `ntlm-spray`

- [detecting-living-off-the-land-attacks](../cybersecurity/detecting-living-off-the-land-attacks/) — Use when detect abuse of legitimate Windows binaries (LOLBins) used for living off the land attacks. Monitors process creation, command-line arguments, and parent-child relationships to identify suspicious LOLBin execution patterns. . Use when working with detecting living off the land attacks.
  `lolbins` `lotl` `fileless-attacks` `process-monitoring`

- [detecting-living-off-the-land-with-lolbas](../cybersecurity/_deprecated/detecting-living-off-the-land-with-lolbas/) — Use when detect Living Off the Land Binaries (LOLBins/LOLBAS) abuse including certutil, regsvr32, mshta, and rundll32 via process telemetry, Sigma rules, and parent-child process analysis. Use when detecting living off the land binaries (lolbins/lolbas) abuse including certutil,.
  `lolbas` `lolbins` `sigma-rules` `process-monitoring` `sysmon`

- [detecting-malicious-scheduled-tasks-with-sysmon](../cybersecurity/detecting-malicious-scheduled-tasks-with-sysmon/) — Use when detecting malicious scheduled task creation and modification using Sysmon Event IDs 1 (Process Create for schtasks.exe), 11 (File Create for task XML), and Windows Security Event 4698/4702. The analyst correlates task creation with suspicious parent processes, public directory paths, and encoded command arguments to identify persistence and lateral movement via scheduled tasks. Activates for requests involving scheduled task detection, Sysmon persistence hunting, or T1053.
  `sysmon` `scheduled-tasks` `persistence` `detection` `threat-hunting`

- [detecting-mimikatz-execution-patterns](../cybersecurity/detecting-mimikatz-execution-patterns/) — Use when detect Mimikatz execution through command-line patterns, LSASS access signatures, binary indicators, and in-memory detection of known modules. Use when detecting mimikatz execution through command-line patterns, lsass access signatures, binary.
  `threat-hunting` `mitre-attack` `mimikatz` `credential-dumping` `edr`

- [detecting-misconfigured-azure-storage](../cybersecurity/detecting-misconfigured-azure-storage/) — Use when detecting misconfigured Azure Storage accounts including publicly accessible blob containers, missing encryption settings, overly permissive SAS tokens, disabled logging, and network access violations using Azure CLI, PowerShell, and Microsoft Defender for Storage. . Use when working with detecting misconfigured azure storage.
  `cloud-security` `azure` `storage-security` `blob-storage` `sas-tokens`

- [detecting-mobile-malware-behavior](../cybersecurity/detecting-mobile-malware-behavior/) — Use when detects and analyzes malicious behavior in mobile applications through behavioral analysis, permission abuse detection, network traffic monitoring, and dynamic instrumentation. Use when analyzing suspicious mobile applications for data exfiltration, command-and-control communication, credential stealing, SMS interception, or other malware indicators. Activates for requests involving mobile malware analysis, app behavior monitoring, trojan detection, or suspicious app investigation.

  `mobile-security` `android` `ios` `malware-analysis` `owasp-mobile`

- [detecting-modbus-command-injection-attacks](../cybersecurity/detecting-modbus-command-injection-attacks/) — Use when detect command injection attacks against Modbus TCP/RTU protocol in ICS environments by monitoring for unauthorized write operations, anomalous function codes, malformed frames, and deviations from established communication baselines using ICS-aware IDS and protocol deep packet inspection. . Use when working with detecting modbus command injection attacks.
  `ot-security` `ics` `modbus` `command-injection` `protocol-analysis`

- [detecting-modbus-protocol-anomalies](../cybersecurity/detecting-modbus-protocol-anomalies/) — Use when this skill covers detecting anomalies in Modbus/TCP and Modbus RTU communications in industrial control systems. It addresses function code monitoring, register range validation, timing analysis, unauthorized client detection, and deep packet inspection for malformed Modbus frames. The skill leverages Zeek with Modbus protocol analyzers, Suricata IDS with OT rules, and custom Python-based detection using Markov chain models for normal Modbus transaction sequences.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [detecting-network-anomalies-with-zeek](../cybersecurity/detecting-network-anomalies-with-zeek/) — Use when deploying and configuring Zeek (formerly Bro) network security monitor to passively analyze network traffic, generate structured logs, detect anomalous behavior, and create custom detection scripts for threat hunting and incident response.
  `network-security` `zeek` `network-monitoring` `anomaly-detection` `threat-hunting`

- [detecting-network-scanning-with-ids-signatures](../cybersecurity/detecting-network-scanning-with-ids-signatures/) — Use when detect network reconnaissance and port scanning using Suricata and Snort IDS signatures, threshold-based detection rules, and traffic anomaly analysis to identify Nmap, Masscan, and custom scanning activity. Use when detecting network reconnaissance and port scanning using suricata and snort.
  `ids` `nmap-detection` `port-scanning` `snort` `suricata`

- [detecting-ntlm-relay-with-event-correlation](../cybersecurity/detecting-ntlm-relay-with-event-correlation/) — Use when detect NTLM relay attacks through Windows Security Event correlation by analyzing Event 4624 LogonType 3 for IP-to-hostname mismatches, identifying Responder/LLMNR poisoning artifacts, auditing SMB and LDAP signing enforcement across the domain, and detecting NTLM downgrade attacks from NTLMv2 to NTLMv1 using event log analysis. . Use when working with detecting ntlm relay with event correlation.
  `threat-hunting` `NTLM-relay` `event-correlation` `T1557.001` `Event-4624`

- [detecting-oauth-token-theft](../cybersecurity/detecting-oauth-token-theft/) — Use when detecting and responding to OAuth token theft and replay attacks in cloud environments, focusing on Microsoft Entra ID (Azure AD) token protection, conditional access policies, and sign-in anomaly detection. Covers access token theft, refresh token replay, Primary Refresh Token (PRT) abuse, and pass-the-cookie attacks. Activates for requests involving OAuth token theft detection, token replay prevention, Azure AD conditional access token protection, or cloud identity attack investiga...
  `oauth` `token-theft` `azure-ad` `entra-id` `conditional-access`

- [detecting-pass-the-hash-attacks](../cybersecurity/detecting-pass-the-hash-attacks/) — Use when detect Pass-the-Hash attacks by analyzing NTLM authentication patterns, identifying Type 3 logons with NTLM where Kerberos is expected, and correlating with credential dumping. Use when detecting pass-the-hash attacks by analyzing ntlm authentication patterns, identifying type.
  `threat-hunting` `mitre-attack` `pass-the-hash` `credential-access` `t1550`

- [detecting-pass-the-ticket-attacks](../cybersecurity/detecting-pass-the-ticket-attacks/) — Use when detect Kerberos Pass-the-Ticket (PtT) attacks by analyzing Windows Event IDs 4768, 4769, and 4771 for anomalous ticket usage patterns in Splunk and Elastic SIEM. Use when detecting kerberos pass-the-ticket (ptt) attacks by analyzing windows event ids.
  `kerberos` `pass-the-ticket` `active-directory` `splunk` `elastic`

- [detecting-port-scanning-with-fail2ban](../cybersecurity/detecting-port-scanning-with-fail2ban/) — Use when configures Fail2ban with custom filters and actions to detect port scanning activity, SSH brute force attempts, and network reconnaissance, automatically banning offending IP addresses and alerting security teams to suspicious network probing. . Use when working with detecting port scanning with fail2ban.
  `network-security` `fail2ban` `port-scanning` `intrusion-prevention` `automated-defense`

- [detecting-privilege-escalation-attempts](../cybersecurity/detecting-privilege-escalation-attempts/) — Use when detect privilege escalation attempts including token manipulation, UAC bypass, unquoted service paths, kernel exploits, and sudo/doas abuse across Windows and Linux. Use when detecting privilege escalation attempts including token manipulation, uac bypass, unquoted.
  `threat-hunting` `mitre-attack` `privilege-escalation` `token-manipulation` `uac-bypass`

- [detecting-privilege-escalation-in-kubernetes-pods](../cybersecurity/detecting-privilege-escalation-in-kubernetes-pods/) — Use when detect and prevent privilege escalation in Kubernetes pods by monitoring security contexts, capabilities, and syscall patterns with Falco and OPA policies. Use when detecting and prevent privilege escalation in kubernetes pods by monitoring.
  `kubernetes` `privilege-escalation` `security-context` `capabilities` `detection`

- [detecting-process-hollowing-technique](../cybersecurity/detecting-process-hollowing-technique/) — Use when detect process hollowing (T1055.012) by analyzing memory-mapped sections, hollowed process indicators, and parent-child process anomalies in EDR telemetry. Use when detecting process hollowing (t1055.012) by analyzing memory-mapped sections, hollowed process.
  `threat-hunting` `mitre-attack` `process-hollowing` `process-injection` `edr`

- [detecting-process-injection-techniques](../cybersecurity/detecting-process-injection-techniques/) — Use when detects and analyzes process injection techniques used by malware including classic DLL injection, process hollowing, APC injection, thread hijacking, and reflective loading. Uses memory forensics, API monitoring, and behavioral analysis to identify injection artifacts. Activates for requests involving process injection detection, code injection analysis, hollowed process investigation, or in-memory threat detection. . Use when working with detecting process injection techniques.
  `malware` `process-injection` `detection` `memory-forensics` `defense-evasion`

- [detecting-qr-code-phishing-with-email-security](../cybersecurity/detecting-qr-code-phishing-with-email-security/) — Use when detect and prevent QR code phishing (quishing) attacks that bypass traditional email security by embedding malicious URLs in QR code images within emails. Use when detecting and prevent qr code phishing (quishing) attacks that bypass.
  `quishing` `qr-code` `phishing` `email-security` `image-analysis`

- [detecting-ransomware-encryption-behavior](../cybersecurity/detecting-ransomware-encryption-behavior/) — Use when detects ransomware encryption activity in real time using entropy analysis, file system I/O monitoring, and behavioral heuristics. Identifies mass file modification patterns, abnormal entropy spikes in written data, and suspicious process behavior characteristic of ransomware encryption routines. Activates for requests involving ransomware behavioral detection, entropy-based file monitoring, I/O anomaly detection, or real-time encryption activity alerting.
'.
  `ransomware` `detection` `entropy` `behavioral-analysis` `file-monitoring`

- [detecting-ransomware-precursors-in-network](../cybersecurity/detecting-ransomware-precursors-in-network/) — Use when detects early-stage ransomware indicators in network traffic before encryption begins, including initial access broker activity, command-and-control beaconing, credential harvesting, reconnaissance scanning, and staging behavior. Uses network detection tools (Zeek, Suricata, Arkime), SIEM correlation rules, and threat intelligence feeds to identify ransomware precursor patterns such as Cobalt Strike beacons, Mimikatz network signatures, and RDP brute-force attempts.
  `ransomware` `detection` `network-security` `incident-response` `defense`

- [detecting-rdp-brute-force-attacks](../cybersecurity/detecting-rdp-brute-force-attacks/) — Use when detect RDP brute force attacks by analyzing Windows Security Event Logs for failed authentication patterns (Event ID 4625), successful logons after failures (Event ID 4624), NLA failures, and source IP frequency analysis. Use when detecting rdp brute force attacks by analyzing windows security event.
  `threat-detection` `rdp` `brute-force` `windows-event-logs` `blue-team`

- [detecting-rootkit-activity](../cybersecurity/detecting-rootkit-activity/) — Use when detects rootkit presence on compromised systems by identifying hidden processes, hooked system calls, modified kernel structures, hidden files, and covert network connections using memory forensics, cross-view detection, and integrity checking techniques. Activates for requests involving rootkit detection, hidden process discovery, kernel integrity checking, or system call hook analysis. . Use when working with detecting rootkit activity.
  `malware` `rootkit` `detection` `kernel-analysis` `memory-forensics`

- [detecting-s3-data-exfiltration-attempts](../cybersecurity/detecting-s3-data-exfiltration-attempts/) — Use when detecting data exfiltration attempts from AWS S3 buckets by analyzing CloudTrail S3 data events, VPC Flow Logs, GuardDuty findings, Amazon Macie alerts, and S3 access patterns to identify unauthorized bulk downloads and cross-account data transfers. . Use when working with detecting s3 data exfiltration attempts.
  `cloud-security` `aws` `s3` `data-exfiltration` `guardduty`

- [detecting-serverless-function-injection](../cybersecurity/detecting-serverless-function-injection/) — Use when detects and prevents code injection attacks targeting serverless functions (AWS Lambda, Azure Functions, Google Cloud Functions) through event source poisoning, malicious layer injection, runtime command execution, and IAM privilege escalation via function modification. The analyst combines static analysis of function code, CloudTrail event correlation, runtime behavior monitoring, and IAM policy auditing to identify injection vectors across the expanded serverless attack surface inc...
  `serverless-security` `Lambda-injection` `event-source-poisoning` `OWASP-serverless` `IAM-escalation`

- [detecting-service-account-abuse](../cybersecurity/detecting-service-account-abuse/) — Use when detect abuse of service accounts through anomalous interactive logons, privilege escalation, lateral movement, and unauthorized access patterns. Use when detecting abuse of service accounts through anomalous interactive logons, privilege.
  `threat-hunting` `mitre-attack` `service-accounts` `privilege-escalation` `t1078`

- [detecting-shadow-api-endpoints](../cybersecurity/detecting-shadow-api-endpoints/) — Use when discover and inventory shadow API endpoints that operate outside documented specifications using traffic analysis, code scanning, and API discovery platforms. Use when working with detecting shadow api endpoints.
  `api-security` `shadow-apis` `api-discovery` `undocumented-apis` `zombie-apis`

- [detecting-shadow-it-cloud-usage](../cybersecurity/detecting-shadow-it-cloud-usage/) — Use when detect unauthorized SaaS and cloud service usage (shadow IT) by analyzing proxy logs, DNS query logs, and netflow data using Python pandas for traffic pattern analysis and domain classification. Use when detecting unauthorized saas and cloud service usage (shadow it) by.
  `shadow-IT` `SaaS-discovery` `proxy-logs` `DNS-analysis` `netflow`

- [detecting-spearphishing-with-email-gateway](../cybersecurity/detecting-spearphishing-with-email-gateway/) — Use when spearphishing targets specific individuals using personalized, researched content that bypasses generic spam filters. Email security gateways (SEGs) like Microsoft Defender for Office 365, Proofpoint,. Use when working with detecting spearphishing with email gateway.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [detecting-sql-injection-via-waf-logs](../cybersecurity/detecting-sql-injection-via-waf-logs/) — Use when analyzing WAF (ModSecurity/AWS WAF/Cloudflare) logs to detect SQL injection attack campaigns. Parses ModSecurity audit logs and JSON WAF event logs to identify SQLi patterns (UNION SELECT, OR 1=1, SLEEP(), BENCHMARK()), tracks attack sources, correlates multi-stage injection attempts, and generates incident reports with OWASP classification.
  `detecting` `sql` `injection` `via`

- [detecting-stuxnet-style-attacks](../cybersecurity/detecting-stuxnet-style-attacks/) — Use when this skill covers detecting sophisticated cyber-physical attacks that follow the Stuxnet attack pattern of modifying PLC logic while spoofing sensor readings to hide the manipulation from operators. It addresses PLC logic integrity monitoring, physics-based process anomaly detection, engineering workstation compromise indicators, USB-borne attack vectors, and multi-stage attack chain detection spanning IT-to-OT lateral movement through to process manipulation.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [detecting-supply-chain-attacks-in-ci-cd](../cybersecurity/detecting-supply-chain-attacks-in-ci-cd/) — Use when scans GitHub Actions workflows and CI/CD pipeline configurations for supply chain attack vectors including unpinned actions, script injection via expressions, dependency confusion, and secrets exposure. Uses PyGithub and YAML parsing for automated audit. Use when hardening CI/CD pipelines or investigating compromised build systems.

  `detecting` `supply` `chain` `attacks`

- [detecting-suspicious-oauth-application-consent](../cybersecurity/detecting-suspicious-oauth-application-consent/) — Use when detect risky OAuth application consent grants in Azure AD / Microsoft Entra ID using Microsoft Graph API, audit logs, and permission analysis to identify illicit consent grant attacks. Use when detecting risky oauth application consent grants in azure ad /.
  `OAuth` `Azure-AD` `Entra-ID` `Microsoft-Graph` `illicit-consent`

- [detecting-suspicious-powershell-execution](../cybersecurity/detecting-suspicious-powershell-execution/) — Use when detect suspicious PowerShell execution patterns including encoded commands, download cradles, AMSI bypass attempts, and constrained language mode evasion. Use when detecting suspicious powershell execution patterns including encoded commands, download cradles,.
  `threat-hunting` `mitre-attack` `powershell` `execution` `t1059`

- [detecting-t1003-credential-dumping-with-edr](../cybersecurity/detecting-t1003-credential-dumping-with-edr/) — Use when detect OS credential dumping techniques targeting LSASS memory, SAM database, NTDS.dit, and cached credentials using EDR telemetry, Sysmon process access monitoring, and Windows security event correlation. Use when detecting os credential dumping techniques targeting lsass memory, sam database,.
  `threat-hunting` `credential-dumping` `lsass` `mitre-t1003` `edr`

- [detecting-t1055-process-injection-with-sysmon](../cybersecurity/detecting-t1055-process-injection-with-sysmon/) — Use when detect process injection techniques (T1055) including classic DLL injection, process hollowing, and APC injection by analyzing Sysmon events for cross-process memory operations, remote thread creation, and anomalous DLL loading patterns. Use when detecting process injection techniques (t1055) including classic dll injection, process.
  `threat-hunting` `process-injection` `sysmon` `mitre-t1055` `defense-evasion`

- [detecting-t1548-abuse-elevation-control-mechanism](../cybersecurity/detecting-t1548-abuse-elevation-control-mechanism/) — Use when detect abuse of elevation control mechanisms including UAC bypass, sudo exploitation, and setuid/setgid manipulation by monitoring registry modifications, process elevation flags, and unusual parent-child process relationships. Use when detecting abuse of elevation control mechanisms including uac bypass, sudo.
  `threat-hunting` `uac-bypass` `privilege-escalation` `mitre-t1548` `elevation-control`

- [detecting-typosquatting-packages-in-npm-pypi](../cybersecurity/detecting-typosquatting-packages-in-npm-pypi/) — Use when detects typosquatting attacks in npm and PyPI package registries by analyzing package name similarity using Levenshtein distance and other string metrics, examining publish date heuristics to identify recently created packages mimicking established ones, and flagging download count anomalies where suspicious packages have disproportionately low usage compared to their legitimate targets. Use when working with detecting typosquatting packages in npm pypi.
  `typosquatting` `npm` `pypi` `supply-chain` `package-security`

- [detecting-wmi-persistence](../cybersecurity/detecting-wmi-persistence/) — Use when detect WMI event subscription persistence by analyzing Sysmon Event IDs 19, 20, and 21 for malicious EventFilter, EventConsumer, and FilterToConsumerBinding creation. Use when detecting wmi event subscription persistence by analyzing sysmon event ids.
  `threat-hunting` `wmi` `persistence` `sysmon` `t1546.003`

- [dsl-vm-reverse](../cybersecurity/dsl-vm-reverse/) — Use when reverse JavaScript-based custom DSL/VM interpreters, non-standard WASM-like runtimes, and risk-control engines. Use when analyzing IIFE or switch-based opcode dispatchers, extracting instruction tables, recovering bytecode semantics, capturing VM state at runtime, or reconstructing execution flow.
  `javascript` `reverse-engineering` `dsl` `vm` `anti-bot`

- [eradicating-malware-from-infected-systems](../cybersecurity/eradicating-malware-from-infected-systems/) — Use when systematically remove malware, backdoors, and attacker persistence mechanisms from infected systems while ensuring complete eradication and preventing re-infection. Use when working with eradicating malware from infected systems.
  `incident-response` `eradication` `malware-removal` `persistence` `dfir`

- [evaluating-threat-intelligence-platforms](../cybersecurity/evaluating-threat-intelligence-platforms/) — Use when evaluates and selects Threat Intelligence Platform (TIP) products based on organizational requirements including feed integration capability, STIX/TAXII support, workflow automation, analyst interface, and total cost of ownership. Use when conducting a TIP procurement, migrating between TIP solutions, or assessing whether the current TIP meets program maturity requirements. Activates for requests involving ThreatConnect, MISP, OpenCTI, Anomali, EclecticIQ, or TIP procurement decisions.
  `TIP` `ThreatConnect` `MISP` `OpenCTI` `Anomali`

- [executing-active-directory-attack-simulation](../cybersecurity/executing-active-directory-attack-simulation/) — Use when executes authorized attack simulations against Active Directory environments to identify misconfigurations, weak credentials, dangerous privilege paths, and exploitable trust relationships that could lead to domain compromise. The tester uses BloodHound for attack path analysis, Mimikatz for credential extraction, and Impacket for protocol-level attacks including Kerberoasting, AS-REP Roasting, and delegation abuse. Use when working with executing active directory attack simulation.
  `Active-Directory` `BloodHound` `Mimikatz` `Kerberoasting` `domain-compromise`

- [executing-phishing-simulation-campaign](../cybersecurity/executing-phishing-simulation-campaign/) — Use when executes authorized phishing simulation campaigns to assess an organization's susceptibility to email-based social engineering attacks. The tester designs realistic phishing scenarios, builds credential harvesting infrastructure, sends targeted phishing emails, and tracks open rates, click-through rates, and credential submission rates to measure human security awareness. Use when working with executing phishing simulation campaign.
  `phishing-simulation` `social-engineering` `GoPhish` `email-security` `security-awareness`

- [executing-red-team-engagement-planning](../cybersecurity/executing-red-team-engagement-planning/) — Use when red team engagement planning is the foundational phase that defines scope, objectives, rules of engagement (ROE), threat model selection, and operational timelines before any offensive testing begins. Use when working with executing red team engagement planning.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [executing-red-team-exercise](../cybersecurity/executing-red-team-exercise/) — Use when executes comprehensive red team exercises that simulate real-world adversary operations against an organization's people, processes, and technology. The red team operates with stealth as a primary objective, employing the full attack lifecycle from initial reconnaissance through objective completion while testing the organization's detection and response capabilities. This differs from penetration testing by focusing on adversary emulation rather than vulnerability identification.
  `red-team` `adversary-emulation` `MITRE-ATT&CK` `Cobalt-Strike` `detection-assessment`

- [exploiting-active-directory-certificate-services-esc1](../cybersecurity/exploiting-active-directory-certificate-services-esc1/) — Use when exploit misconfigured Active Directory Certificate Services (AD CS) ESC1 vulnerability to request certificates as high-privileged users and escalate domain privileges during authorized red team assessments. Use when exploiting misconfigured active directory certificate services (ad cs) esc1 vulnerability.
  `red-team` `active-directory` `ad-cs` `esc1` `certificate-abuse`

- [exploiting-active-directory-with-bloodhound](../cybersecurity/exploiting-active-directory-with-bloodhound/) — Use when bloodHound is a graph-based Active Directory reconnaissance tool that uses graph theory to reveal hidden and unintended relationships within AD environments. Red teams use BloodHound to identify attac. Use when working with exploiting active directory with bloodhound.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [exploiting-api-injection-vulnerabilities](../cybersecurity/exploiting-api-injection-vulnerabilities/) — Use when tests APIs for injection vulnerabilities including SQL injection, NoSQL injection, OS command injection, LDAP injection, and Server-Side Request Forgery (SSRF) through API parameters, headers, and request bodies. The tester crafts malicious payloads targeting different backend technologies and injection contexts to extract data, execute commands, or access internal services. Maps to OWASP API8:2023 Security Misconfiguration and API7:2023 SSRF.
  `api-security` `owasp` `injection` `sqli` `nosql`

- [exploiting-bgp-hijacking-vulnerabilities](../cybersecurity/exploiting-bgp-hijacking-vulnerabilities/) — Use when analyzes and simulates BGP hijacking scenarios in authorized lab environments to assess route origin validation, RPKI deployment, and BGP monitoring defenses against prefix hijacking and route leak attacks on internet routing infrastructure. . Use when working with exploiting bgp hijacking vulnerabilities.
  `network-security` `bgp` `routing-security` `rpki` `route-hijacking`

- [exploiting-broken-function-level-authorization](../cybersecurity/exploiting-broken-function-level-authorization/) — Use when tests APIs for Broken Function Level Authorization (BFLA) vulnerabilities where regular users can invoke administrative functions or access privileged API endpoints by directly calling them. The tester identifies admin and privileged endpoints, then attempts to access them with regular user credentials by manipulating HTTP methods, URL paths, and request parameters. Maps to OWASP API5:2023 Broken Function Level Authorization.
  `api-security` `owasp` `authorization` `bfla` `privilege-escalation`

- [exploiting-broken-link-hijacking](../cybersecurity/exploiting-broken-link-hijacking/) — Use when discover and exploit broken link hijacking vulnerabilities by identifying references to expired domains, decommissioned cloud resources, and dead external services that can be claimed by an attacker. Use when working with exploiting broken link hijacking.
  `broken-link-hijacking` `blh` `subdomain-takeover` `dead-link` `expired-domain`

- [exploiting-constrained-delegation-abuse](../cybersecurity/exploiting-constrained-delegation-abuse/) — Use when exploit Kerberos Constrained Delegation misconfigurations in Active Directory to impersonate privileged users via S4U2self and S4U2proxy extensions for lateral movement and privilege escalation. Use when exploiting kerberos constrained delegation misconfigurations in active directory to impersonate.
  `red-team` `active-directory` `kerberos` `constrained-delegation` `s4u2proxy`

- [exploiting-deeplink-vulnerabilities](../cybersecurity/exploiting-deeplink-vulnerabilities/) — Use when tests and exploits deep link (URL scheme and App Link) vulnerabilities in Android and iOS mobile applications to identify unauthorized access, data injection, intent hijacking, and redirect manipulation. Use when assessing mobile app attack surface through custom URI schemes, Android App Links, iOS Universal Links, or intent-based navigation. Activates for requests involving deep link security testing, URL scheme exploitation, mobile intent abuse, or link hijacking.

  `mobile-security` `android` `ios` `deep-links` `owasp-mobile`

- [exploiting-excessive-data-exposure-in-api](../cybersecurity/exploiting-excessive-data-exposure-in-api/) — Use when tests APIs for excessive data exposure where endpoints return more data than the client application needs, relying on the frontend to filter sensitive fields. The tester intercepts API responses and analyzes them for leaked PII, internal identifiers, debug information, or sensitive business data that the UI does not display but the API transmits. This maps to OWASP API3:2023 Broken Object Property Level Authorization. Use when working with exploiting excessive data exposure in api.
  `api-security` `owasp` `data-exposure` `rest-security` `pii-leakage`

- [exploiting-http-request-smuggling](../cybersecurity/exploiting-http-request-smuggling/) — Use when detecting and exploiting HTTP request smuggling vulnerabilities caused by Content-Length and Transfer-Encoding parsing discrepancies between front-end and back-end servers. Use when working with exploiting http request smuggling.
  `penetration-testing` `request-smuggling` `http-desync` `web-security` `burpsuite`

- [exploiting-idor-vulnerabilities](../cybersecurity/exploiting-idor-vulnerabilities/) — Use when identifying and exploiting Insecure Direct Object Reference vulnerabilities to access unauthorized resources by manipulating object identifiers in API requests and URLs. Use when working with exploiting idor vulnerabilities.
  `penetration-testing` `idor` `access-control` `owasp` `burpsuite`

- [exploiting-insecure-data-storage-in-mobile](../cybersecurity/exploiting-insecure-data-storage-in-mobile/) — Use when identifies and exploits insecure local data storage vulnerabilities in Android and iOS mobile applications including unencrypted databases, world-readable files, insecure SharedPreferences, plaintext credential storage, and improper keychain/keystore usage. Use when performing mobile penetration testing focused on OWASP M9 (Insecure Data Storage) or assessing compliance with MASVS-STORAGE requirements.
  `mobile-security` `android` `ios` `data-storage` `owasp-mobile`

- [exploiting-insecure-deserialization](../cybersecurity/exploiting-insecure-deserialization/) — Use when identifying and exploiting insecure deserialization vulnerabilities in Java, PHP, Python, and .NET applications to achieve remote code execution during authorized penetration tests. Use when working with exploiting insecure deserialization.
  `penetration-testing` `deserialization` `rce` `owasp` `web-security`

- [exploiting-ipv6-vulnerabilities](../cybersecurity/exploiting-ipv6-vulnerabilities/) — Use when identifies and exploits IPv6-specific vulnerabilities including SLAAC spoofing, Router Advertisement flooding, and IPv6 tunneling during authorized assessments to test dual-stack security controls and IPv6-aware network defenses. . Use when working with exploiting ipv6 vulnerabilities.
  `network-security` `ipv6` `slaac` `router-advertisement` `dual-stack-security`

- [exploiting-jwt-algorithm-confusion-attack](../cybersecurity/exploiting-jwt-algorithm-confusion-attack/) — Use when exploiting JWT algorithm confusion vulnerabilities where the server's token verification library accepts the algorithm specified in the JWT header rather than enforcing a fixed algorithm. The tester manipulates the alg header to switch signing algorithms, attempts the 'none' algorithm, and abuses key injection to achieve authentication bypass.
  `api-security` `jwt` `algorithm-confusion` `token-forgery` `cryptographic-attack`

- [exploiting-kerberoasting-with-impacket](../cybersecurity/exploiting-kerberoasting-with-impacket/) — Use when perform Kerberoasting attacks using Impacket's GetUserSPNs to extract and crack Kerberos TGS tickets for Active Directory service accounts. Use when performing kerberoasting attacks using impacket's getuserspns to extract and crack.
  `kerberoasting` `impacket` `active-directory` `credential-access` `kerberos`

- [exploiting-mass-assignment-in-rest-apis](../cybersecurity/exploiting-mass-assignment-in-rest-apis/) — Use when discover and exploit mass assignment vulnerabilities in REST APIs to escalate privileges, modify restricted fields, and bypass authorization controls by injecting unexpected parameters in API requests. Use when working with exploiting mass assignment in rest apis.
  `mass-assignment` `api-security` `privilege-escalation` `rest-api` `autobinding`

- [exploiting-ms17-010-eternalblue-vulnerability](../cybersecurity/exploiting-ms17-010-eternalblue-vulnerability/) — Use when mS17-010 (EternalBlue) is a critical vulnerability in Microsoft's SMBv1 implementation that allows remote code execution. Originally discovered by the NSA and leaked by the Shadow Brokers in 2017, it. Use when working with exploiting ms17 010 eternalblue vulnerability.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [exploiting-nopac-cve-2021-42278-42287](../cybersecurity/exploiting-nopac-cve-2021-42278-42287/) — Use when exploit the noPac vulnerability chain (CVE-2021-42278 sAMAccountName spoofing and CVE-2021-42287 KDC PAC confusion) to escalate from standard domain user to Domain Admin in Active Directory environments. Use when exploiting the nopac vulnerability chain (cve-2021-42278 samaccountname spoofing and cve-2021-42287.
  `red-team` `active-directory` `nopac` `cve-2021-42278` `cve-2021-42287`

- [exploiting-nosql-injection-vulnerabilities](../cybersecurity/exploiting-nosql-injection-vulnerabilities/) — Use when detect and exploit NoSQL injection vulnerabilities in MongoDB, CouchDB, and other NoSQL databases to demonstrate authentication bypass, data extraction, and unauthorized access risks. Use when detecting and exploit nosql injection vulnerabilities in mongodb, couchdb, and.
  `nosql-injection` `mongodb` `authentication-bypass` `injection-attack` `web-security`

- [exploiting-oauth-misconfiguration](../cybersecurity/exploiting-oauth-misconfiguration/) — Use when identifying and exploiting OAuth 2.0 and OpenID Connect misconfigurations including redirect URI manipulation, token leakage, and authorization code theft during security assessments. Use when working with exploiting oauth misconfiguration.
  `penetration-testing` `oauth` `oidc` `authentication` `web-security`

- [exploiting-prototype-pollution-in-javascript](../cybersecurity/exploiting-prototype-pollution-in-javascript/) — Use when detect and exploit JavaScript prototype pollution vulnerabilities on both client-side and server-side applications to achieve XSS, RCE, and authentication bypass through property injection. Use when detecting and exploit javascript prototype pollution vulnerabilities on both client-side.
  `prototype-pollution` `javascript` `node-js` `xss` `rce`

- [exploiting-race-condition-vulnerabilities](../cybersecurity/exploiting-race-condition-vulnerabilities/) — Use when detect and exploit race condition vulnerabilities in web applications using Turbo Intruder's single-packet attack technique to bypass rate limits, duplicate transactions, and exploit time-of-check-to-time-of-use flaws. Use when detecting and exploit race condition vulnerabilities in web applications using.
  `race-condition` `turbo-intruder` `toctou` `concurrency` `single-packet-attack`

- [exploiting-server-side-request-forgery](../cybersecurity/exploiting-server-side-request-forgery/) — Use when identifying and exploiting SSRF vulnerabilities to access internal services, cloud metadata, and restricted network resources during authorized penetration tests. Use when working with exploiting server side request forgery.
  `penetration-testing` `ssrf` `owasp` `cloud-security` `web-security`

- [exploiting-smb-vulnerabilities-with-metasploit](../cybersecurity/exploiting-smb-vulnerabilities-with-metasploit/) — Use when identifies and exploits SMB protocol vulnerabilities using Metasploit Framework during authorized penetration tests to demonstrate risks from unpatched Windows systems, misconfigured shares, and weak authentication in enterprise networks. . Use when working with exploiting smb vulnerabilities with metasploit.
  `network-security` `smb` `metasploit` `exploitation` `eternalblue`

- [exploiting-sql-injection-vulnerabilities](../cybersecurity/exploiting-sql-injection-vulnerabilities/) — Use when identifying and exploiting SQL injection vulnerabilities in web applications during authorized penetration tests using manual techniques and automated tools like sqlmap. The tester detects injection points through error-based, union-based, blind boolean, and time-based blind techniques across all major database engines (MySQL, PostgreSQL, MSSQL, Oracle) to demonstrate data extraction, authentication bypass, and potential remote code execution.
  `SQL-injection` `sqlmap` `database-security` `OWASP-A03` `injection-testing`

- [exploiting-sql-injection-with-sqlmap](../cybersecurity/exploiting-sql-injection-with-sqlmap/) — Use when detecting and exploiting SQL injection vulnerabilities using sqlmap to extract database contents during authorized penetration tests. Use when working with exploiting sql injection with sqlmap.
  `penetration-testing` `sql-injection` `sqlmap` `owasp` `database-security`

- [exploiting-template-injection-vulnerabilities](../cybersecurity/exploiting-template-injection-vulnerabilities/) — Use when detecting and exploiting Server-Side Template Injection (SSTI) vulnerabilities across Jinja2, Twig, Freemarker, and other template engines to achieve remote code execution. Use when working with exploiting template injection vulnerabilities.
  `penetration-testing` `ssti` `template-injection` `rce` `web-security`

- [exploiting-type-juggling-vulnerabilities](../cybersecurity/exploiting-type-juggling-vulnerabilities/) — Use when exploit PHP type juggling vulnerabilities caused by loose comparison operators to bypass authentication, circumvent hash verification, and manipulate application logic through type coercion attacks. Use when exploiting php type juggling vulnerabilities caused by loose comparison operators.
  `type-juggling` `php-security` `loose-comparison` `authentication-bypass` `magic-hash`

- [exploiting-vulnerabilities-with-metasploit-framework](../cybersecurity/exploiting-vulnerabilities-with-metasploit-framework/) — Use when the Metasploit Framework is the world's most widely used penetration testing platform, maintained by Rapid7. It contains over 2,300 exploits, 1,200 auxiliary modules, and 400 post-exploitation modules. Use when working with exploiting vulnerabilities with metasploit framework.
  `vulnerability-management` `cve` `metasploit` `exploitation` `penetration-testing`

- [exploiting-websocket-vulnerabilities](../cybersecurity/exploiting-websocket-vulnerabilities/) — Use when testing WebSocket implementations for authentication bypass, cross-site hijacking, injection attacks, and insecure message handling during authorized security assessments. Use when working with exploiting websocket vulnerabilities.
  `penetration-testing` `websocket` `web-security` `owasp` `real-time`

- [exploiting-zerologon-vulnerability-cve-2020-1472](../cybersecurity/exploiting-zerologon-vulnerability-cve-2020-1472/) — Use when exploit the Zerologon vulnerability (CVE-2020-1472) in the Netlogon Remote Protocol to achieve domain controller compromise by resetting the machine account password to empty. Use when exploiting the zerologon vulnerability (cve-2020-1472) in the netlogon remote protocol.
  `zerologon` `cve-2020-1472` `netlogon` `domain-controller` `privilege-escalation`

- [extracting-browser-history-artifacts](../cybersecurity/extracting-browser-history-artifacts/) — Use when extract and analyze browser history, cookies, cache, downloads, and bookmarks from Chrome, Firefox, and Edge for forensic evidence of user web activity. Use when working with extracting browser history artifacts.
  `forensics` `browser-forensics` `chrome` `firefox` `edge`

- [extracting-config-from-agent-tesla-rat](../cybersecurity/extracting-config-from-agent-tesla-rat/) — Use when extract embedded configuration from Agent Tesla RAT samples including SMTP/FTP/Telegram exfiltration credentials, keylogger settings, and C2 endpoints using .NET decompilation and memory analysis. Use when working with extracting config from agent tesla rat.
  `agent-tesla` `rat` `config-extraction` `dotnet` `malware-analysis`

- [extracting-credentials-from-memory-dump](../cybersecurity/extracting-credentials-from-memory-dump/) — Use when extract cached credentials, password hashes, Kerberos tickets, and authentication tokens from memory dumps using Volatility and Mimikatz for forensic investigation. Use when working with extracting credentials from memory dump.
  `forensics` `credential-extraction` `memory-forensics` `volatility` `mimikatz`

- [extracting-iocs-from-malware-samples](../cybersecurity/extracting-iocs-from-malware-samples/) — Use when extracts indicators of compromise (IOCs) from malware samples including file hashes, network indicators (IPs, domains, URLs), host artifacts (file paths, registry keys, mutexes), and behavioral patterns for threat intelligence sharing and detection rule creation. Activates for requests involving IOC extraction, threat indicator harvesting, malware indicator collection, or building detection content from samples. . Use when working with extracting iocs from malware samples.
  `malware` `IOC-extraction` `threat-intelligence` `indicators` `detection`

- [extracting-memory-artifacts-with-rekall](../cybersecurity/extracting-memory-artifacts-with-rekall/) — Use when uses Rekall memory forensics framework to analyze memory dumps for process hollowing, injected code via VAD anomalies, hidden processes, and rootkit detection. Applies plugins like pslist, psscan, vadinfo, malfind, and dlllist to extract forensic artifacts from Windows memory images. Use during incident response memory analysis. . Use when working with extracting memory artifacts with rekall.
  `extracting` `memory` `artifacts` `with`

- [extracting-windows-event-logs-artifacts](../cybersecurity/extracting-windows-event-logs-artifacts/) — Use when extract, parse, and analyze Windows Event Logs (EVTX) using Chainsaw, Hayabusa, and EvtxECmd to detect lateral movement, persistence, and privilege escalation. Use when working with extracting windows event logs artifacts.
  `forensics` `windows-event-logs` `evtx` `chainsaw` `hayabusa`

- [fuzz-master](../cybersecurity/fuzz-master/) — Use when advanced fuzzing techniques for finding zero-days and hidden vulnerabilities. Use when automated scanners miss bugs, testing custom protocols, finding memory corruption, or hunting for novel attack vectors.
  `cybersecurity` `fuzz` `master` `security` `testing`

- [generating-threat-intelligence-reports](../cybersecurity/generating-threat-intelligence-reports/) — Generates structured cyber threat intelligence reports at strategic, operational, and tactical levels tailored to specific audiences including executives, security operations teams, and technical analysts. Use when producing finished intelligence products from raw collection data, creating sector threat briefings, or delivering post-incident intelligence assessments.
  `CTI` `threat-intelligence` `intelligence-products` `TLP` `PIR`

- [go-rust-reverse](../cybersecurity/go-rust-reverse/) — Use when reverse engineer Go and Rust binaries: recognize the language runtime from go.buildid, runtime symbols, or panic strings, recover function tables and names from pclntab, and rebuild symbols with GoReSym or redress before Ghidra/IDA analysis. Use when analyzing stripped Go/Rust malware, ELF/PE binaries with non-standard symbol layouts, or runtime-library-heavy samples.
  `go` `rust` `reverse-engineering` `malware-analysis` `pclntab`

- [hack-skills](../cybersecurity/hack-skills/) — Use when starting web application testing, API security assessment, bug bounty hunting, or authorized penetration testing. Master router that determines testing phase (Recon/Validation/PrivEsc/Chain) and routes to the correct vulnerability category skill (XSS, SQLi, SSRF, IDOR, JWT, API, Auth, etc.).
  `hacking` `penetration-testing` `bug-bounty` `web-security` `api-security`

- [hackingtool](../cybersecurity/hackingtool/) — Use when all-in-one terminal hacking toolkit — 185+ security tools across 20 categories with unified menu, search, and batch install. Use when setting up a pentest environment, launching security tools, or managing a hacking toolkit.
  `cybersecurity` `hackingtool` `penetration-testing` `security` `threat-defense`

- [hardening-docker-containers-for-production](../cybersecurity/hardening-docker-containers-for-production/) — Use when hardening Docker containers for production involves applying security best practices aligned with CIS Docker Benchmark v1.8.0 to minimize attack surface, prevent privilege escalation, and enforce leas. Use when working with hardening docker containers for production.
  `containers` `docker` `security` `hardening` `CIS-benchmark`

- [hardening-docker-daemon-configuration](../cybersecurity/hardening-docker-daemon-configuration/) — Use when harden the Docker daemon by configuring daemon.json with user namespace remapping, TLS authentication, rootless mode, and CIS benchmark controls. Use when working with hardening docker daemon configuration.
  `docker` `daemon-hardening` `container-security` `cis-benchmark` `rootless`

- [hardening-linux-endpoint-with-cis-benchmark](../cybersecurity/hardening-linux-endpoint-with-cis-benchmark/) — Use when hardens Linux endpoints using CIS Benchmark recommendations for Ubuntu, RHEL, and CentOS to reduce attack surface, enforce security baselines, and meet compliance requirements. Use when deploying new Linux servers, remediating audit findings, or establishing security baselines for Linux infrastructure. Activates for requests involving Linux hardening, CIS benchmarks for Linux, server security baselines, or Linux configuration compliance.

  `endpoint` `hardening` `linux-security` `CIS-benchmark` `Ubuntu`

- [hardening-windows-endpoint-with-cis-benchmark](../cybersecurity/hardening-windows-endpoint-with-cis-benchmark/) — Use when hardens Windows endpoints using CIS (Center for Internet Security) Benchmark recommendations to reduce attack surface, enforce security baselines, and meet compliance requirements. Use when deploying new Windows workstations or servers, remediating audit findings, or establishing organization-wide security baselines. Activates for requests involving Windows hardening, CIS benchmarks, GPO security baselines, or endpoint configuration compliance.

  `endpoint` `hardening` `windows-security` `CIS-benchmark` `GPO`

- [hexstrike-ai-pentest](../cybersecurity/hexstrike-ai-pentest/) — Use when mCP-based cybersecurity automation with 150+ tools and 12 AI agents. Use when running automated pentests, solving CTF challenges, conducting bug bounty reconnaissance, or orchestrating.
  `pentest` `mcp` `automation` `bug-bounty` `ctf`

- [hunting-advanced-persistent-threats](../cybersecurity/hunting-advanced-persistent-threats/) — Use when proactively hunts for Advanced Persistent Threat (APT) activity within enterprise environments using hypothesis-driven searches across endpoint telemetry, network logs, and memory artifacts. Use when conducting scheduled threat hunting cycles, investigating anomalous behavior flagged by UEBA, or validating that known APT TTPs are not present in the environment. Activates for requests involving MITRE ATT&CK, Velociraptor, osquery, Zeek, or threat hunting playbooks.

  `MITRE-ATT&CK` `threat-hunting` `APT` `Velociraptor` `osquery`

- [hunting-credential-stuffing-attacks](../cybersecurity/hunting-credential-stuffing-attacks/) — Use when detects credential stuffing attacks by analyzing authentication logs for login velocity anomalies, ASN diversity, password spray patterns, and geographic distribution of failed logins. Uses statistical analysis on Splunk or raw log data. Use when investigating account takeover campaigns or building detection rules for auth abuse.

  `hunting` `credential` `stuffing` `attacks`

- [hunting-for-anomalous-powershell-execution](../cybersecurity/hunting-for-anomalous-powershell-execution/) — Use when hunting for malicious PowerShell activity by analyzing Script Block Logging (Event 4104), Module Logging (Event 4103), and process creation events. The analyst parses Windows Event Log EVTX files to detect obfuscated commands, AMSI bypass attempts, encoded payloads, credential dumping keywords, and suspicious download cradles. Activates for requests involving PowerShell threat hunting, script block analysis, encoded command detection, or AMSI bypass identification.
'.
  `powershell` `script-block-logging` `event-4104` `amsi` `threat-hunting`

- [hunting-for-beaconing-with-frequency-analysis](../cybersecurity/hunting-for-beaconing-with-frequency-analysis/) — Use when identify command-and-control beaconing patterns in network traffic by applying statistical frequency analysis, jitter calculation, and coefficient of variation scoring to detect periodic callbacks from compromised endpoints. Use when working with hunting for beaconing with frequency analysis.
  `threat-hunting` `beaconing` `c2-detection` `frequency-analysis` `network-traffic`

- [hunting-for-cobalt-strike-beacons](../cybersecurity/_deprecated/hunting-for-cobalt-strike-beacons/) — Use when detect Cobalt Strike beacon network activity using default TLS certificate signatures (serial 8BB00EE), JA3/JA3S/JARM fingerprints, HTTP C2 profile pattern matching, beacon jitter analysis, and named pipe detection via Zeek, Suricata, and Python PCAP analysis. Use when detecting cobalt strike beacon network activity using default tls certificate.
  `cobalt-strike` `beacon` `threat-hunting` `c2` `zeek`

- [hunting-for-command-and-control-beaconing](../cybersecurity/hunting-for-command-and-control-beaconing/) — Use when detect C2 beaconing patterns in network traffic using frequency analysis, jitter detection, and domain reputation to identify compromised endpoints communicating with adversary infrastructure. Use when detecting c2 beaconing patterns in network traffic using frequency analysis,.
  `threat-hunting` `mitre-attack` `c2` `beaconing` `network-analysis`

- [hunting-for-data-exfiltration-indicators](../cybersecurity/hunting-for-data-exfiltration-indicators/) — Use when hunt for data exfiltration through network traffic analysis, detecting unusual data flows, DNS tunneling, cloud storage uploads, and encrypted channel abuse. Use when hunting for data exfiltration through network traffic analysis, detecting unusual.
  `threat-hunting` `mitre-attack` `data-exfiltration` `dlp` `network-analysis`

- [hunting-for-data-staging-before-exfiltration](../cybersecurity/hunting-for-data-staging-before-exfiltration/) — Use when detect data staging activity before exfiltration by monitoring for archive creation with 7-Zip/RAR, unusual temp folder access, large file consolidation, and staging directory patterns via EDR and process telemetry. Use when detecting data staging activity before exfiltration by monitoring for archive.
  `data-staging` `exfiltration` `t1074` `archive-detection` `edr`

- [hunting-for-dcom-lateral-movement](../cybersecurity/hunting-for-dcom-lateral-movement/) — Use when hunt for DCOM-based lateral movement by detecting abuse of MMC20.Application, ShellBrowserWindow, and ShellWindows COM objects through Sysmon Event ID 1 (process creation) and Event ID 3 (network connection) correlation, WMI event analysis, RPC endpoint mapper traffic on port 135, and DCOM-specific parent-child process relationships. . Use when working with hunting for dcom lateral movement.
  `threat-hunting` `DCOM` `lateral-movement` `T1021.003` `Sysmon`

- [hunting-for-dcsync-attacks](../cybersecurity/hunting-for-dcsync-attacks/) — Use when detect DCSync attacks by analyzing Windows Event ID 4662 for unauthorized DS-Replication-Get-Changes requests from non-domain-controller accounts. Use when detecting dcsync attacks by analyzing windows event id 4662 for.
  `threat-hunting` `dcsync` `active-directory` `credential-access` `t1003.006`

- [hunting-for-defense-evasion-via-timestomping](../cybersecurity/hunting-for-defense-evasion-via-timestomping/) — Use when detect NTFS timestamp manipulation (MITRE T1070.006) by comparing $STANDARD_INFORMATION vs $FILE_NAME timestamps in the MFT. Uses analyzeMFT and Python to identify files with anomalous temporal patterns indicating anti-forensic timestomping activity. . Use when working with hunting for defense evasion via timestomping.
  `timestomping` `ntfs-forensics` `mft-analysis` `defense-evasion`

- [hunting-for-dns-based-persistence](../cybersecurity/hunting-for-dns-based-persistence/) — Use when hunt for DNS-based persistence mechanisms including DNS hijacking, dangling CNAME records, wildcard DNS abuse, and unauthorized zone modifications using passive DNS databases, SecurityTrails API, and DNS audit log analysis. Use when hunting for dns-based persistence mechanisms including dns hijacking, dangling cname.
  `dns` `persistence` `threat-hunting` `passive-dns` `dns-hijacking`

- [hunting-for-dns-tunneling-with-zeek](../cybersecurity/hunting-for-dns-tunneling-with-zeek/) — Use when detect DNS tunneling and data exfiltration by analyzing Zeek dns.log for high-entropy subdomain queries, excessive query volume, long query lengths, and unusual DNS record types indicating covert channel communication. Use when detecting dns tunneling and data exfiltration by analyzing zeek dns.log.
  `threat-hunting` `dns-tunneling` `zeek` `data-exfiltration` `covert-channel`

- [hunting-for-domain-fronting-c2-traffic](../cybersecurity/hunting-for-domain-fronting-c2-traffic/) — Use when detect domain fronting C2 traffic by analyzing SNI vs HTTP Host header mismatches in proxy logs and TLS certificate discrepancies using pyOpenSSL for certificate inspection. Use when detecting domain fronting c2 traffic by analyzing sni vs http.
  `domain-fronting` `c2-detection` `tls-inspection` `proxy-logs` `pyopenssl`

- [hunting-for-lateral-movement-via-wmi](../cybersecurity/hunting-for-lateral-movement-via-wmi/) — Use when detect WMI-based lateral movement by analyzing Windows Event ID 4688 process creation and Sysmon Event ID 1 for WmiPrvSE.exe child process patterns, remote process execution, and WMI event subscription persistence. Use when detecting wmi-based lateral movement by analyzing windows event id 4688.
  `threat-hunting` `lateral-movement` `wmi` `sysmon` `mitre-attack`

- [hunting-for-living-off-the-cloud-techniques](../cybersecurity/hunting-for-living-off-the-cloud-techniques/) — Use when hunt for adversary abuse of legitimate cloud services for C2, data staging, and exfiltration including abuse of Azure, AWS, GCP services, and SaaS platforms. Use when hunting for adversary abuse of legitimate cloud services for c2,.
  `threat-hunting` `mitre-attack` `cloud-abuse` `c2` `lotc`

- [hunting-for-living-off-the-land-binaries](../cybersecurity/_deprecated/hunting-for-living-off-the-land-binaries/) — Use when proactively hunt for adversary abuse of legitimate system binaries (LOLBins) to execute malicious payloads while evading detection. Use when working with hunting for living off the land binaries.
  `threat-hunting` `mitre-attack` `lolbins` `edr` `siem`

- [hunting-for-lolbins-execution-in-endpoint-logs](../cybersecurity/hunting-for-lolbins-execution-in-endpoint-logs/) — Use when hunt for adversary abuse of Living Off the Land Binaries (LOLBins) by analyzing endpoint process creation logs for suspicious execution patterns of legitimate Windows system binaries used for malicious purposes. Use when hunting for adversary abuse of living off the land binaries.
  `threat-hunting` `lolbins` `living-off-the-land` `endpoint-detection` `process-monitoring`

- [hunting-for-ntlm-relay-attacks](../cybersecurity/_deprecated/hunting-for-ntlm-relay-attacks/) — Use when detect NTLM relay attacks by analyzing Windows Event 4624 logon type 3 with NTLMSSP authentication, identifying IP-to-hostname mismatches, Responder traffic signatures, SMB signing status, and suspicious authentication patterns across the domain. Use when detecting ntlm relay attacks by analyzing windows event 4624 logon.
  `NTLM-relay` `Windows-events` `Event-4624` `NTLMSSP` `Responder`

- [hunting-for-persistence-mechanisms-in-windows](../cybersecurity/hunting-for-persistence-mechanisms-in-windows/) — Use when systematically hunt for adversary persistence mechanisms across Windows endpoints including registry, services, startup folders, and WMI subscriptions. Use when working with hunting for persistence mechanisms in windows.
  `threat-hunting` `mitre-attack` `persistence` `windows` `registry`

- [hunting-for-persistence-via-wmi-subscriptions](../cybersecurity/hunting-for-persistence-via-wmi-subscriptions/) — Use when hunt for adversary persistence through Windows Management Instrumentation event subscriptions by monitoring WMI consumer, filter, and binding creation events that execute malicious code triggered by system events. Use when hunting for adversary persistence through windows management instrumentation event subscriptions.
  `threat-hunting` `wmi-persistence` `mitre-t1546-003` `event-subscription` `windows`

- [hunting-for-process-injection-techniques](../cybersecurity/_deprecated/hunting-for-process-injection-techniques/) — Use when detect process injection techniques (T1055) including CreateRemoteThread, process hollowing, and DLL injection via Sysmon Event IDs 8 and 10 and EDR process telemetry. Use when detecting process injection techniques (t1055) including createremotethread, process hollowing, and.
  `process-injection` `t1055` `sysmon` `createremotethread` `dll-injection`

- [hunting-for-registry-persistence-mechanisms](../cybersecurity/hunting-for-registry-persistence-mechanisms/) — Use when hunt for registry-based persistence mechanisms including Run keys, Winlogon modifications, IFEO injection, and COM hijacking in Windows environments. Use when hunting for registry-based persistence mechanisms including run keys, winlogon modifications,.
  `threat-hunting` `mitre-attack` `registry` `persistence` `windows`

- [hunting-for-registry-run-key-persistence](../cybersecurity/_deprecated/hunting-for-registry-run-key-persistence/) — Use when detect MITRE ATT&CK T1547.001 registry Run key persistence by analyzing Sysmon Event ID 13 logs and registry queries to identify malicious auto-start entries. Use when detecting mitre att&ck t1547.001 registry run key persistence by analyzing.
  `persistence` `registry-run-keys` `t1547-001` `sysmon` `threat-hunting`

- [hunting-for-scheduled-task-persistence](../cybersecurity/hunting-for-scheduled-task-persistence/) — Use when hunt for adversary persistence via Windows Scheduled Tasks by analyzing task creation events, suspicious task actions, and unusual scheduling patterns. Use when hunting for adversary persistence via windows scheduled tasks by analyzing.
  `threat-hunting` `mitre-attack` `scheduled-tasks` `persistence` `t1053`

- [hunting-for-shadow-copy-deletion](../cybersecurity/hunting-for-shadow-copy-deletion/) — Use when hunt for Volume Shadow Copy deletion activity that indicates ransomware preparation or anti-forensics by monitoring vssadmin, wmic, and PowerShell shadow copy commands. Use when hunting for volume shadow copy deletion activity that indicates ransomware.
  `threat-hunting` `mitre-attack` `shadow-copy` `ransomware` `anti-forensics`

- [hunting-for-spearphishing-indicators](../cybersecurity/hunting-for-spearphishing-indicators/) — Use when hunt for spearphishing campaign indicators across email logs, endpoint telemetry, and network data to detect targeted email attacks. Use when hunting for spearphishing campaign indicators across email logs, endpoint telemetry,.
  `threat-hunting` `mitre-attack` `spearphishing` `initial-access` `email-security`

- [hunting-for-startup-folder-persistence](../cybersecurity/hunting-for-startup-folder-persistence/) — Use when detect T1547.001 startup folder persistence by monitoring Windows startup directories for suspicious file creation, analyzing autoruns entries, and using Python watchdog for real-time filesystem monitoring. Use when detecting t1547.001 startup folder persistence by monitoring windows startup directories.
  `threat-hunting` `T1547.001` `startup-folder` `persistence` `autoruns`

- [hunting-for-supply-chain-compromise](../cybersecurity/hunting-for-supply-chain-compromise/) — Use when hunt for supply chain compromise indicators including trojanized software updates, compromised dependencies, unauthorized code modifications, and tampered build artifacts. Use when hunting for supply chain compromise indicators including trojanized software updates,.
  `threat-hunting` `mitre-attack` `supply-chain` `initial-access` `t1195`

- [hunting-for-suspicious-scheduled-tasks](../cybersecurity/hunting-for-suspicious-scheduled-tasks/) — Use when hunt for adversary persistence and execution via Windows scheduled tasks by analyzing task creation events, suspicious task properties, and unusual execution patterns that indicate T1053.005 abuse. Use when hunting for adversary persistence and execution via windows scheduled tasks.
  `threat-hunting` `scheduled-tasks` `persistence` `mitre-t1053-005` `windows`

- [hunting-for-t1098-account-manipulation](../cybersecurity/hunting-for-t1098-account-manipulation/) — Use when hunt for MITRE ATT&CK T1098 account manipulation including shadow admin creation, SID history injection, group membership changes, and credential modifications using Windows Security Event Logs. Use when hunting for mitre att&ck t1098 account manipulation including shadow admin.
  `threat-hunting` `mitre-attack` `t1098` `account-manipulation` `active-directory`

- [hunting-for-unusual-network-connections](../cybersecurity/hunting-for-unusual-network-connections/) — Use when hunt for unusual network connections by analyzing outbound traffic patterns, rare destinations, non-standard ports, and anomalous connection frequencies from endpoints. Use when hunting for unusual network connections by analyzing outbound traffic patterns,.
  `threat-hunting` `mitre-attack` `network-analysis` `c2` `anomaly-detection`

- [hunting-for-unusual-service-installations](../cybersecurity/hunting-for-unusual-service-installations/) — Use when detect suspicious Windows service installations (MITRE ATT&CK T1543.003) by parsing System event logs for Event ID 7045, analyzing service binary paths, and identifying indicators of persistence mechanisms. Use when detecting suspicious windows service installations (mitre att&ck t1543.003) by parsing.
  `threat-hunting` `T1543.003` `service-installation` `persistence` `Event-7045`

- [hunting-for-webshell-activity](../cybersecurity/hunting-for-webshell-activity/) — Use when hunt for web shell deployments on internet-facing servers by analyzing file creation in web directories, suspicious process spawning from web servers, and anomalous HTTP patterns. Use when hunting for web shell deployments on internet-facing servers by analyzing.
  `threat-hunting` `mitre-attack` `webshell` `persistence` `web-server`

- [implementing-aes-encryption-for-data-at-rest](../cybersecurity/implementing-aes-encryption-for-data-at-rest/) — Use when AES (Advanced Encryption Standard) is a symmetric block cipher standardized by NIST (FIPS 197) used to protect classified and sensitive data. This skill covers implementing AES-256 encryption in GCM m
  `cryptography` `encryption` `aes` `data-at-rest` `symmetric-encryption`

- [implementing-alert-fatigue-reduction](../cybersecurity/implementing-alert-fatigue-reduction/) — Use when implements strategies to reduce SOC alert fatigue by tuning detection rules, consolidating duplicate alerts, implementing risk-based alerting, and measuring alert quality metrics to maintain analyst effectiveness and prevent critical alert dismissal. Use when SOC teams face overwhelming alert volumes, high false positive rates, or declining analyst performance.

  `soc` `alert-fatigue` `tuning` `risk-based-alerting` `false-positive`

- [implementing-anti-phishing-training-program](../cybersecurity/implementing-anti-phishing-training-program/) — Use when security awareness training is the human layer of phishing defense. An effective anti-phishing training program combines regular simulations, interactive learning modules, metric tracking, and positiv. Use when working with implementing anti phishing training program.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [implementing-anti-ransomware-group-policy](../cybersecurity/implementing-anti-ransomware-group-policy/) — Use when configures Windows Group Policy Objects (GPO) to prevent ransomware execution and limit its spread. Implements AppLocker rules, Software Restriction Policies, Controlled Folder Access, attack surface reduction rules, and network protection settings. Activates for requests involving Windows GPO hardening against ransomware, AppLocker configuration, Controlled Folder Access setup, or endpoint protection via Group Policy. . Use when working with implementing anti ransomware group policy.
  `ransomware` `group-policy` `windows` `AppLocker` `hardening`

- [implementing-api-abuse-detection-with-rate-limiting](../cybersecurity/implementing-api-abuse-detection-with-rate-limiting/) — Use when implement API abuse detection using token bucket, sliding window, and adaptive rate limiting algorithms to prevent DDoS, brute force, and credential stuffing attacks. Use when implementing api abuse detection using token bucket, sliding window, and.
  `api-security` `rate-limiting` `token-bucket` `sliding-window` `ddos-protection`

- [implementing-api-gateway-security-controls](../cybersecurity/implementing-api-gateway-security-controls/) — Use when implements security controls at the API gateway layer including authentication enforcement, rate limiting, request validation, IP allowlisting, TLS termination, and threat protection. The engineer configures API gateways (Kong, AWS API Gateway, Azure APIM, Apigee) to act as a centralized security enforcement point that validates, throttles, and monitors all API traffic before it reaches backend services. Use when working with implementing api gateway security controls.
  `api-security` `api-gateway` `kong` `aws-api-gateway` `rate-limiting`

- [implementing-api-key-security-controls](../cybersecurity/implementing-api-key-security-controls/) — Use when implements secure API key generation, storage, rotation, and revocation controls to protect API authentication credentials from leakage, brute force, and abuse. The engineer designs API key formats with sufficient entropy, implements secure hashing for storage, enforces per-key scoping and rate limiting, monitors for leaked keys in public repositories, and builds key rotation workflows. Use when working with implementing api key security controls.
  `api-security` `api-keys` `credential-management` `key-rotation` `secret-management`

- [implementing-api-rate-limiting-and-throttling](../cybersecurity/implementing-api-rate-limiting-and-throttling/) — Use when implements API rate limiting and throttling controls using token bucket, sliding window, and fixed window algorithms to protect against brute force attacks, credential stuffing, resource exhaustion, and API abuse. The engineer configures per-user, per-IP, and per-endpoint rate limits using Redis-backed counters, API gateway plugins, or application middleware, and implements proper HTTP 429 responses with Retry-After headers.
  `api-security` `rate-limiting` `throttling` `redis` `token-bucket`

- [implementing-api-schema-validation-security](../cybersecurity/implementing-api-schema-validation-security/) — Use when implement API schema validation using OpenAPI specifications and JSON Schema to enforce input/output contracts and prevent injection, data exposure, and mass assignment attacks. Use when implementing api schema validation using openapi specifications and json schema.
  `api-security` `schema-validation` `openapi` `json-schema` `input-validation`

- [implementing-api-security-posture-management](../cybersecurity/implementing-api-security-posture-management/) — Use when implement API Security Posture Management to continuously discover, classify, and score APIs based on risk while enforcing security policies across the API lifecycle. Use when implementing api security posture management to continuously discover, classify, and.
  `api-security` `aspm` `api-posture-management` `api-discovery` `risk-scoring`

- [implementing-api-security-testing-with-42crunch](../cybersecurity/implementing-api-security-testing-with-42crunch/) — Use when implement comprehensive API security testing using the 42Crunch platform to perform static audit and dynamic conformance scanning of OpenAPI specifications. Use when implementing comprehensive api security testing using the 42crunch platform to.
  `api-security` `42crunch` `openapi` `api-audit` `api-scan`

- [implementing-api-threat-protection-with-apigee](../cybersecurity/implementing-api-threat-protection-with-apigee/) — Use when implement API threat protection using Google Apigee policies including JSON/XML threat protection, OAuth 2.0, SpikeArrest, and Advanced API Security for OWASP Top 10 defense. Use when implementing api threat protection using google apigee policies including json/xml.
  `apigee` `api-gateway` `threat-protection` `json-threat-protection` `xml-threat-protection`

- [implementing-application-whitelisting-with-applocker](../cybersecurity/implementing-application-whitelisting-with-applocker/) — Use when implements application whitelisting using Windows AppLocker to restrict unauthorized software execution on endpoints, reducing attack surface from malware, unauthorized tools, and shadow IT. Use when enforcing application control policies, meeting compliance requirements for software restriction, or preventing execution of unsigned or untrusted binaries. Activates for requests involving AppLocker, application whitelisting, software restriction, or executable control.

  `endpoint` `AppLocker` `application-whitelisting` `windows-security` `software-restriction`

- [implementing-aqua-security-for-container-scanning](../cybersecurity/implementing-aqua-security-for-container-scanning/) — Use when deploy Aqua Security's Trivy scanner to detect vulnerabilities, misconfigurations, secrets, and license issues in container images across CI/CD pipelines and registries. Use when deploying aqua security's trivy scanner to detect vulnerabilities, misconfigurations, secrets,.
  `aqua-security` `trivy` `container-scanning` `vulnerability-scanning` `sbom`

- [implementing-attack-path-analysis-with-xm-cyber](../cybersecurity/implementing-attack-path-analysis-with-xm-cyber/) — Use when deploy XM Cyber's continuous exposure management platform to map attack paths, identify choke points, and prioritize the 2% of exposures that threaten critical assets. Use when deploying xm cyber's continuous exposure management platform to map attack.
  `xm-cyber` `attack-path-analysis` `exposure-management` `ctem` `choke-points`

- [implementing-attack-surface-management](../cybersecurity/implementing-attack-surface-management/) — Use when implements external attack surface management (EASM) using Shodan, Censys, and ProjectDiscovery tools (subfinder, httpx, nuclei) for asset discovery, subdomain enumeration, service fingerprinting, and exposure scoring. Includes a weighted risk scoring algorithm based on OWASP attack surface analysis methodology and the Relative Attack Surface Quotient (RSQ). Use when building continuous ASM programs or performing external reconnaissance for security assessments.

  `attack-surface` `reconnaissance` `shodan` `censys` `subfinder`

- [implementing-aws-config-rules-for-compliance](../cybersecurity/implementing-aws-config-rules-for-compliance/) — Use when implementing AWS Config rules for continuous compliance monitoring of AWS resources, deploying managed and custom rules aligned to CIS and PCI DSS frameworks, configuring automatic remediation with SSM Automation, and aggregating compliance data across accounts. . Use when working with implementing aws config rules for compliance.
  `cloud-security` `aws` `config-rules` `compliance` `automation`

- [implementing-aws-iam-permission-boundaries](../cybersecurity/implementing-aws-iam-permission-boundaries/) — Use when configure IAM permission boundaries in AWS to delegate role creation to developers while enforcing maximum privilege limits set by the security team. Use when configureing iam permission boundaries in aws to delegate role creation.
  `aws` `iam` `permission-boundaries` `least-privilege` `delegation`

- [implementing-aws-macie-for-data-classification](../cybersecurity/implementing-aws-macie-for-data-classification/) — Use when implement Amazon Macie to automatically discover, classify, and protect sensitive data in S3 buckets using machine learning and pattern matching for PII, financial data, and credentials detection. Use when implementing amazon macie to automatically discover, classify, and protect sensitive.
  `aws` `macie` `data-classification` `s3` `pii`

- [implementing-aws-nitro-enclave-security](../cybersecurity/implementing-aws-nitro-enclave-security/) — Use when implements AWS Nitro Enclave-based confidential computing environments with cryptographic attestation, KMS policy integration using PCR-based condition keys, and secure vsock communication channels. The practitioner builds enclave images, configures attestation-aware KMS policies, validates attestation documents against the AWS Nitro PKI root of trust, and establishes isolated computation pipelines for processing sensitive data such as PII, cryptographic keys, and healthcare records.
  `AWS-Nitro-Enclaves` `confidential-computing` `attestation` `KMS` `enclave-isolation`

- [implementing-aws-security-hub](../cybersecurity/implementing-aws-security-hub/) — Use when this skill covers deploying AWS Security Hub as a centralized cloud security posture management platform that aggregates findings from GuardDuty, Inspector, Macie, and third-party tools. It details enabling security standards like CIS AWS Foundations Benchmark, configuring automated remediation, and building executive dashboards for compliance tracking across multi-account AWS organizations.
  `aws-security-hub` `cspm` `compliance-automation` `security-standards` `finding-aggregation`

- [implementing-aws-security-hub-compliance](../cybersecurity/implementing-aws-security-hub-compliance/) — Use when implementing AWS Security Hub to aggregate security findings across AWS accounts, enable compliance standards like CIS AWS Foundations and PCI DSS, configure automated remediation with EventBridge and Lambda, and create custom security insights for organizational risk management.
  `cloud-security` `aws` `security-hub` `compliance` `cspm`

- [implementing-azure-ad-privileged-identity-management](../cybersecurity/implementing-azure-ad-privileged-identity-management/) — Use when configure Microsoft Entra Privileged Identity Management to enforce just-in-time role activation, approval workflows, and access reviews for Azure AD privileged roles. Use when configureing microsoft entra privileged identity management to enforce just-in-time role.
  `azure-ad` `pim` `entra-id` `just-in-time` `privileged-roles`

- [implementing-azure-defender-for-cloud](../cybersecurity/implementing-azure-defender-for-cloud/) — Use when implementing Microsoft Defender for Cloud to enable cloud security posture management, workload protection across VMs, containers, databases, and storage, configure security recommendations, and set up adaptive security controls with automated remediation.
  `cloud-security` `azure` `defender-for-cloud` `cspm` `cwpp`

- [implementing-beyondcorp-zero-trust-access-model](../cybersecurity/implementing-beyondcorp-zero-trust-access-model/) — Use when implementing Google's BeyondCorp zero trust access model to eliminate implicit trust from the network perimeter, enforce identity-aware access controls using IAP, Access Context Manager, and Chrome Enterprise Premium for VPN-less secure application access. . Use when working with implementing beyondcorp zero trust access model.
  `beyondcorp` `zero-trust` `google-cloud` `iap` `identity-aware-proxy`

- [implementing-bgp-security-with-rpki](../cybersecurity/implementing-bgp-security-with-rpki/) — Use when implement BGP route origin validation using RPKI with Route Origin Authorizations, RPKI-to-Router protocol, and ROV policies on Cisco and Juniper routers to prevent route hijacking. Use when implementing bgp route origin validation using rpki with route origin.
  `bgp` `rpki` `route-origin-validation` `rov` `roa`

- [implementing-browser-isolation-for-zero-trust](../cybersecurity/implementing-browser-isolation-for-zero-trust/) — Use when deploys remote browser isolation (RBI) as a core component of a Zero Trust architecture. Implements isolation policies with URL categorization and risk-based routing, content disarming and reconstruction (CDR) for file sanitization, data loss prevention controls within isolated sessions, and integration with Secure Web Gateway and ZTNA platforms. Based on Cloudflare Browser Isolation, Menlo Security, and Zscaler RBI approaches.
  `browser-isolation` `zero-trust` `RBI` `CDR` `URL-categorization`

- [implementing-canary-tokens-for-network-intrusion](../cybersecurity/implementing-canary-tokens-for-network-intrusion/) — Use when deploys DNS, HTTP, and AWS API key canary tokens across network infrastructure to detect unauthorized access and lateral movement. Integrates with webhook alerting (Slack, Teams, email, generic HTTP) for real-time intrusion notifications. Provides automated token generation, placement strategies, and monitoring for enterprise network environments. Use when building deception-based network intrusion detection with Canarytokens.org and Thinkst Canary platforms.

  `canary-tokens` `intrusion-detection` `deception` `network-security` `honeytokens`

- [implementing-cisa-zero-trust-maturity-model](../cybersecurity/implementing-cisa-zero-trust-maturity-model/) — Use when implement the CISA Zero Trust Maturity Model v2.0 across the five pillars of identity, devices, networks, applications, and data to achieve progressive organizational zero trust maturity. Use when implementing the cisa zero trust maturity model v2.0 across the.
  `zero-trust` `cisa` `maturity-model` `federal-compliance` `governance`

- [implementing-cloud-dlp-for-data-protection](../cybersecurity/implementing-cloud-dlp-for-data-protection/) — Use when implementing Cloud Data Loss Prevention (DLP) using Amazon Macie, Azure Information Protection, and Google Cloud DLP API to discover, classify, and protect sensitive data across cloud storage, databases, and data pipelines. . Use when working with implementing cloud dlp for data protection.
  `cloud-security` `dlp` `data-protection` `macie` `data-classification`

- [implementing-cloud-security-posture-management](../cybersecurity/implementing-cloud-security-posture-management/) — Use when implementing Cloud Security Posture Management (CSPM) to continuously monitor multi-cloud environments for misconfigurations, compliance violations, and security risks using Prowler, ScoutSuite, AWS Security Hub, Azure Defender, and GCP Security Command Center. . Use when working with implementing cloud security posture management.
  `cloud-security` `cspm` `multi-cloud` `compliance` `prowler`

- [implementing-cloud-trail-log-analysis](../cybersecurity/implementing-cloud-trail-log-analysis/) — Use when implementing AWS CloudTrail log analysis for security monitoring, threat detection, and forensic investigation using Athena, CloudWatch Logs Insights, and SIEM integration to identify unauthorized access, privilege escalation, and suspicious API activity. . Use when working with implementing cloud trail log analysis.
  `cloud-security` `aws` `cloudtrail` `log-analysis` `threat-detection`

- [implementing-cloud-vulnerability-posture-management](../cybersecurity/implementing-cloud-vulnerability-posture-management/) — Use when implement Cloud Security Posture Management using AWS Security Hub, Azure Defender for Cloud, and open-source tools like Prowler and ScoutSuite for multi-cloud vulnerability detection. Use when implementing cloud security posture management using aws security hub, azure.
  `cspm` `cloud-security` `aws-security-hub` `azure-defender` `prowler`

- [implementing-cloud-waf-rules](../cybersecurity/implementing-cloud-waf-rules/) — Use when this skill covers deploying and tuning Web Application Firewall rules on AWS WAF, Azure WAF, and Cloudflare to protect cloud-hosted applications against OWASP Top 10 attacks. It details configuring managed rule sets, creating custom rules for business logic protection, implementing rate limiting, deploying bot management, and reducing false positives through rule tuning and logging analysis.
  `cloud-waf` `aws-waf` `azure-waf` `cloudflare-waf` `owasp-protection`

- [implementing-cloud-workload-protection](../cybersecurity/implementing-cloud-workload-protection/) — Use when implements cloud workload protection using boto3 and google-cloud APIs for runtime security monitoring, process anomaly detection, and file integrity checking on EC2/GCE instances. Scans for cryptomining, reverse shells, and unauthorized binaries. Use when building runtime security controls for cloud compute workloads.

  `implementing` `cloud` `workload` `protection`

- [implementing-code-signing-for-artifacts](../cybersecurity/implementing-code-signing-for-artifacts/) — Use when this skill covers implementing code signing for build artifacts to ensure integrity and authenticity throughout the software supply chain. It addresses signing binaries, packages, and containers using GPG, Sigstore, and platform-specific signing tools, establishing trust chains, and verifying signatures in deployment pipelines.
  `devsecops` `cicd` `code-signing` `supply-chain` `sigstore`

- [implementing-conditional-access-policies-azure-ad](../cybersecurity/implementing-conditional-access-policies-azure-ad/) — Use when configuring Microsoft Entra ID (Azure AD) Conditional Access policies for zero trust access control. Covers signal-based policy design, device compliance requirements, risk-based authentication, named l
  `iam` `identity` `access-control` `azure-ad` `entra-id`

- [implementing-conduit-security-for-ot-remote-access](../cybersecurity/implementing-conduit-security-for-ot-remote-access/) — Use when implement secure conduit architecture for OT remote access following IEC 62443 zones and conduits model, deploying jump servers, MFA-enabled gateways, session recording, and approval-based workflows to control vendor and engineer access to industrial control systems without exposing OT networks directly. . Use when working with implementing conduit security for ot remote access.
  `ot-security` `ics` `remote-access` `iec62443` `jump-server`

- [implementing-container-image-minimal-base-with-distroless](../cybersecurity/implementing-container-image-minimal-base-with-distroless/) — Use when reduce container attack surface by building application images on Google distroless base images that contain only the application runtime with no shell, package manager, or unnecessary OS utilities. Use when working with implementing container image minimal base with distroless.
  `distroless` `container-images` `minimal-base` `attack-surface` `docker`

- [implementing-container-network-policies-with-calico](../cybersecurity/implementing-container-network-policies-with-calico/) — Use when enforce Kubernetes network segmentation using Calico CNI network policies and global network policies to control pod-to-pod traffic, restrict egress, and implement zero-trust microsegmentation. Use when working with implementing container network policies with calico.
  `container-security` `kubernetes` `calico` `network-policy` `microsegmentation`

- [implementing-continuous-security-validation-with-bas](../cybersecurity/implementing-continuous-security-validation-with-bas/) — Use when deploy Breach and Attack Simulation tools to continuously validate security control effectiveness by safely emulating real-world attack techniques across the kill chain. Use when deploying breach and attack simulation tools to continuously validate security.
  `breach-attack-simulation` `bas` `security-validation` `safebreach` `attackiq`

- [implementing-data-loss-prevention-with-microsoft-purview](../cybersecurity/implementing-data-loss-prevention-with-microsoft-purview/) — Use when implements data loss prevention policies using Microsoft Purview to protect sensitive information across Exchange Online, SharePoint, OneDrive, Teams, endpoint devices, and Power BI. The analyst configures sensitivity labels with encryption and content marking, creates DLP policies using built-in and custom sensitive information types with regex patterns, deploys endpoint DLP rules to control file operations on Windows and macOS devices, and monitors policy effectiveness through Acti...
  `DLP` `Microsoft-Purview` `sensitivity-labels` `endpoint-DLP` `data-classification`

- [implementing-ddos-mitigation-with-cloudflare](../cybersecurity/implementing-ddos-mitigation-with-cloudflare/) — Use when configure Cloudflare DDoS protection with managed rulesets, rate limiting, WAF rules, Bot Management, and origin protection to mitigate volumetric, protocol, and application-layer attacks. Use when configureing cloudflare ddos protection with managed rulesets, rate limiting, waf.
  `ddos` `cloudflare` `ddos-mitigation` `rate-limiting` `waf`

- [implementing-deception-based-detection-with-canarytoken](../cybersecurity/implementing-deception-based-detection-with-canarytoken/) — Use when deploy and monitor Canary Tokens via the Thinkst Canary API for deception-based breach detection using web bug tokens, DNS tokens, document tokens, and AWS key tokens. Use when deploying and monitor canary tokens via the thinkst canary api.
  `canarytoken` `deception` `honeytokens` `breach-detection` `Thinkst-Canary`

- [implementing-delinea-secret-server-for-pam](../cybersecurity/implementing-delinea-secret-server-for-pam/) — Use when implementing Delinea Secret Server for privileged access management (PAM) including secret vault configuration, role-based access policies, automated password rotation, session recording, and integration with Active Directory and cloud platforms. Activates for requests involving PAM deployment, privileged credential vaulting, secret server administration, or password rotation automation.
  `PAM` `Delinea` `Secret-Server` `privileged-access` `password-vault`

- [implementing-device-posture-assessment-in-zero-trust](../cybersecurity/implementing-device-posture-assessment-in-zero-trust/) — Use when implementing device posture assessment as a zero trust access control by integrating endpoint health signals from CrowdStrike ZTA, Microsoft Intune, and Jamf into conditional access policies that enforce compliance before granting resource access. . Use when working with implementing device posture assessment in zero trust.
  `device-posture` `zero-trust` `endpoint-compliance` `crowdstrike-zta` `intune`

- [implementing-devsecops-security-scanning](../cybersecurity/implementing-devsecops-security-scanning/) — Use when integrating Static Application Security Testing (SAST), Dynamic Application Security Testing (DAST), and Software Composition Analysis (SCA) into CI/CD pipelines using open-source tools. Covers Semgrep for SAST, Trivy for SCA and container scanning, OWASP ZAP for DAST, and Gitleaks for secrets detection. Activates for requests involving DevSecOps pipeline setup, automated security scanning in CI/CD, SAST/DAST/SCA integration, or shift-left security implementation.
  `devsecops` `SAST` `DAST` `SCA` `semgrep`

- [implementing-diamond-model-analysis](../cybersecurity/implementing-diamond-model-analysis/) — Use when the Diamond Model of Intrusion Analysis provides a structured framework for analyzing cyber intrusions by examining four core features - Adversary, Capability, Infrastructure, and Victim. This skill covers implementing the Diamond Model programmatically to classify and correlate intrusion events, build activity threads, and generate pivot-ready intelligence.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [implementing-digital-signatures-with-ed25519](../cybersecurity/implementing-digital-signatures-with-ed25519/) — Use when ed25519 is a high-performance digital signature algorithm using the Edwards curve Curve25519. It provides 128-bit security with 64-byte signatures and 32-byte keys, offering significant advantages ove. Use when working with implementing digital signatures with ed25519.
  `cryptography` `digital-signatures` `ed25519` `authentication` `integrity`

- [implementing-disk-encryption-with-bitlocker](../cybersecurity/implementing-disk-encryption-with-bitlocker/) — Use when implements full disk encryption using Microsoft BitLocker on Windows endpoints to protect data at rest from unauthorized access in case of device loss or theft. Use when deploying encryption for compliance requirements, securing mobile workstations, or implementing data protection controls across the enterprise. Activates for requests involving BitLocker encryption, disk encryption, TPM configuration, or data-at-rest protection.

  `endpoint` `encryption` `BitLocker` `TPM` `data-protection`

- [implementing-dmarc-dkim-spf-email-security](../cybersecurity/implementing-dmarc-dkim-spf-email-security/) — Use when sPF, DKIM, and DMARC form the three pillars of email authentication. Together they prevent domain spoofing, validate message integrity, and define policies for handling unauthenticated mail. Proper im. Use when working with implementing dmarc dkim spf email security.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [implementing-dragos-platform-for-ot-monitoring](../cybersecurity/implementing-dragos-platform-for-ot-monitoring/) — Use when deploy and configure the Dragos Platform for OT network monitoring, leveraging its 600+ industrial protocol parsers, intelligence-driven threat detection analytics, and asset visibility capabilities to protect ICS environments against threat groups like VOLTZITE, GRAPHITE, and BAUXITE. . Use when working with implementing dragos platform for ot monitoring.
  `ot-security` `ics` `dragos` `threat-detection` `ot-monitoring`

- [implementing-ebpf-security-monitoring](../cybersecurity/implementing-ebpf-security-monitoring/) — Use when implements eBPF-based security monitoring using Cilium Tetragon for real-time process execution tracking, network connection observability, file access auditing, and runtime enforcement. Covers TracingPolicy CRD authoring with kprobe/tracepoint hooks, in-kernel filtering via matchArgs/matchBinaries selectors, JSON event export, and integration with SIEM pipelines. Use when building kernel-level runtime security observability for Linux hosts or Kubernetes clusters.

  `implementing` `ebpf` `security` `monitoring` `tetragon`

- [implementing-email-sandboxing-with-proofpoint](../cybersecurity/implementing-email-sandboxing-with-proofpoint/) — Use when email sandboxing detonates suspicious attachments and URLs in isolated environments to detect zero-day malware and evasive phishing payloads. Proofpoint Targeted Attack Protection (TAP) is an industry. Use when working with implementing email sandboxing with proofpoint.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [implementing-end-to-end-encryption-for-messaging](../cybersecurity/implementing-end-to-end-encryption-for-messaging/) — Use when end-to-end encryption (E2EE) ensures that only the communicating parties can read messages, with no intermediary (including the server) able to decrypt them. This skill implements a simplified version. Use when working with implementing end to end encryption for messaging.
  `cryptography` `encryption` `e2e` `messaging` `signal-protocol`

- [implementing-endpoint-detection-with-wazuh](../cybersecurity/implementing-endpoint-detection-with-wazuh/) — Use when deploying and configuring Wazuh SIEM/XDR for endpoint detection including agent management, custom decoder and rule XML creation, alert querying via the Wazuh REST API, and automated response actions.
  `siem` `xdr` `wazuh` `endpoint-detection` `custom-rules`

- [implementing-endpoint-dlp-controls](../cybersecurity/implementing-endpoint-dlp-controls/) — Use when implements endpoint Data Loss Prevention (DLP) controls to detect and prevent sensitive data exfiltration through email, USB, cloud storage, and printing. Use when deploying DLP agents, creating content inspection policies, or preventing unauthorized data movement from endpoints. Activates for requests involving DLP, data exfiltration prevention, content inspection, or sensitive data protection on endpoints.

  `endpoint` `DLP` `data-loss-prevention` `data-protection` `content-inspection`

- [implementing-envelope-encryption-with-aws-kms](../cybersecurity/implementing-envelope-encryption-with-aws-kms/) — Use when envelope encryption is a strategy where data is encrypted with a data encryption key (DEK), and the DEK itself is encrypted with a master key (KEK) managed by AWS KMS. This approach allows encrypting. Use when working with implementing envelope encryption with aws kms.
  `cryptography` `encryption` `aws` `kms` `envelope-encryption`

- [implementing-epss-score-for-vulnerability-prioritization](../cybersecurity/implementing-epss-score-for-vulnerability-prioritization/) — Use when integrate FIRST's Exploit Prediction Scoring System (EPSS) API to prioritize vulnerability remediation based on real-world exploitation probability within 30 days. Use when integrateing first's exploit prediction scoring system (epss) api to prioritize.
  `epss` `vulnerability-prioritization` `first` `exploit-prediction` `cvss`

- [implementing-file-integrity-monitoring-with-aide](../cybersecurity/implementing-file-integrity-monitoring-with-aide/) — Use when configure AIDE (Advanced Intrusion Detection Environment) for file integrity monitoring including baseline creation, scheduled integrity checks, change detection, and alerting. Use when configureing aide (advanced intrusion detection environment) for file integrity monitoring.
  `aide` `file-integrity` `hids` `baseline` `intrusion-detection`

- [implementing-fuzz-testing-in-cicd-with-aflplusplus](../cybersecurity/implementing-fuzz-testing-in-cicd-with-aflplusplus/) — Use when integrate AFL++ coverage-guided fuzz testing into CI/CD pipelines to discover memory corruption, input handling, and logic vulnerabilities in C/C++ and compiled applications. Use when integrateing afl++ coverage-guided fuzz testing into ci/cd pipelines to discover.
  `aflplusplus` `fuzz-testing` `cicd` `coverage-guided-fuzzing` `security-testing`

- [implementing-gcp-binary-authorization](../cybersecurity/implementing-gcp-binary-authorization/) — Use when implement GCP Binary Authorization to enforce deploy-time security controls that ensure only trusted, attested container images are deployed to Google Kubernetes Engine and Cloud Run. Use when implementing gcp binary authorization to enforce deploy-time security controls that.
  `gcp` `binary-authorization` `container-security` `supply-chain` `gke`

- [implementing-gcp-organization-policy-constraints](../cybersecurity/implementing-gcp-organization-policy-constraints/) — Use when implement GCP Organization Policy constraints to enforce security guardrails across the entire resource hierarchy, restricting risky configurations and ensuring compliance at organization, folder, and project levels. Use when implementing gcp organization policy constraints to enforce security guardrails across.
  `gcp` `organization-policy` `constraints` `governance` `compliance`

- [implementing-gcp-vpc-firewall-rules](../cybersecurity/implementing-gcp-vpc-firewall-rules/) — Use when implementing and auditing GCP VPC firewall rules to enforce network segmentation, restrict ingress and egress traffic, apply hierarchical firewall policies across the organization, and monitor firewall rule effectiveness using VPC Flow Logs. . Use when working with implementing gcp vpc firewall rules.
  `cloud-security` `gcp` `vpc` `firewall-rules` `network-security`

- [implementing-gdpr-data-protection-controls](../cybersecurity/implementing-gdpr-data-protection-controls/) — Use when the General Data Protection Regulation (EU) 2016/679 (GDPR) is the EU's comprehensive data protection law governing the collection, processing, storage, and transfer of personal data. This skill cover
  `compliance` `governance` `gdpr` `privacy` `data-protection`

- [implementing-gdpr-data-subject-access-request](../cybersecurity/implementing-gdpr-data-subject-access-request/) — Use when automates GDPR Data Subject Access Request (DSAR) workflows including identity verification, PII discovery across databases and files using regex and NER, data mapping, response templating per Article 15 requirements, deadline tracking, and audit logging. Covers ICO/EDPB guidance compliance, exemption handling, and scalable batch processing. Use when building or auditing DSAR response capabilities under GDPR/UK GDPR.

  `gdpr` `dsar` `privacy` `pii-discovery` `data-subject-rights`

- [implementing-github-advanced-security-for-code-scanning](../cybersecurity/implementing-github-advanced-security-for-code-scanning/) — Use when configuring GitHub Advanced Security with CodeQL to perform automated static analysis and vulnerability detection across repositories at enterprise scale.
  `github-advanced-security` `codeql` `sast` `code-scanning` `supply-chain-security`

- [implementing-google-workspace-admin-security](../cybersecurity/implementing-google-workspace-admin-security/) — Use when implements comprehensive Google Workspace security hardening including admin console configuration, phishing-resistant MFA enforcement, DLP policies, email authentication (SPF/DKIM/DMARC), OAuth app control, and external sharing restrictions. Activates for requests involving Google Workspace hardening, G Suite security configuration, or cloud office security administration. . Use when working with implementing google workspace admin security.
  `Google-Workspace` `admin-security` `MFA` `DMARC` `DLP`

- [implementing-google-workspace-phishing-protection](../cybersecurity/implementing-google-workspace-phishing-protection/) — Use when configure Google Workspace advanced phishing and malware protection settings including pre-delivery scanning, attachment protection, spoofing detection, and Enhanced Safe Browsing. Use when configureing google workspace advanced phishing and malware protection settings including.
  `google-workspace` `gmail` `phishing` `email-security` `safe-browsing`

- [implementing-google-workspace-sso-configuration](../cybersecurity/implementing-google-workspace-sso-configuration/) — Use when configure SAML 2.0 single sign-on for Google Workspace with a third-party identity provider, enabling centralized authentication and enforcing organization-wide access policies. Use when configureing saml 2.0 single sign-on for google workspace with a.
  `google-workspace` `sso` `saml` `identity-provider` `authentication`

- [implementing-hardware-security-key-authentication](../cybersecurity/implementing-hardware-security-key-authentication/) — Use when implements FIDO2/WebAuthn hardware security key authentication including registration ceremonies, authentication flows, YubiKey enrollment, and passkey migration strategies. Builds a complete relying party server using the python-fido2 library that supports cross-platform authenticators, resident key (discoverable credential) workflows, and user verification policies. Use when working with implementing hardware security key authentication.
  `FIDO2` `WebAuthn` `hardware-security-key` `YubiKey` `passkeys`

- [implementing-hashicorp-vault-dynamic-secrets](../cybersecurity/implementing-hashicorp-vault-dynamic-secrets/) — Use when implementing HashiCorp Vault dynamic secrets engines for database credentials, AWS IAM keys, and PKI certificates with automatic generation, lease management, and credential rotation to eliminate static secrets in application configurations. Activates for requests involving Vault secrets engine configuration, dynamic database credentials, ephemeral cloud credentials, or automated secret rotation.
  `HashiCorp-Vault` `dynamic-secrets` `secrets-management` `database-credentials` `AWS-secrets`

- [implementing-honeypot-for-ransomware-detection](../cybersecurity/implementing-honeypot-for-ransomware-detection/) — Use when deploys canary files, honeypot shares, and decoy systems to detect ransomware activity at the earliest possible stage. Configures canary tokens embedded in strategic file locations that trigger alerts when ransomware attempts encryption, uses honeypot network shares that mimic high-value targets, and deploys Thinkst Canary appliances for comprehensive deception-based detection. Use when working with implementing honeypot for ransomware detection.
  `ransomware` `detection` `honeypot` `canary` `defense`

- [implementing-honeytokens-for-breach-detection](../cybersecurity/implementing-honeytokens-for-breach-detection/) — Use when deploys canary tokens and honeytokens (fake AWS credentials, DNS canaries, document beacons, database records) that trigger alerts when accessed by attackers. Uses the Canarytokens API and custom webhook integrations for breach detection. Use when building deception-based early warning systems for intrusion detection.

  `implementing` `honeytokens` `for` `breach`

- [implementing-ics-firewall-with-tofino](../cybersecurity/implementing-ics-firewall-with-tofino/) — Use when deploy and configure Tofino industrial firewalls from Belden/Hirschmann to protect SCADA systems and PLCs using deep packet inspection for OT protocols including Modbus, EtherNet/IP, OPC, and S7comm, enforcing granular access control between ICS security zones. . Use when working with implementing ics firewall with tofino.
  `ot-security` `ics` `firewall` `tofino` `belden`

- [implementing-identity-governance-with-sailpoint](../cybersecurity/implementing-identity-governance-with-sailpoint/) — Use when deploying SailPoint IdentityNow or IdentityIQ for identity governance and administration. Covers identity lifecycle management, access request workflows, certification campaigns, role mining, SOD policy
  `iam` `identity` `access-control` `governance` `sailpoint`

- [implementing-identity-verification-for-zero-trust](../cybersecurity/implementing-identity-verification-for-zero-trust/) — Use when implement continuous identity verification for zero trust using phishing-resistant MFA (FIDO2/WebAuthn), risk-based conditional access, and identity governance aligned with the CISA Zero Trust Maturity Model. Use when implementing continuous identity verification for zero trust using phishing-resistant mfa.
  `zero-trust` `identity` `authentication` `mfa` `identity-verification`

- [implementing-iec-62443-security-zones](../cybersecurity/implementing-iec-62443-security-zones/) — Use when this skill covers designing and implementing security zones and conduits for industrial automation and control systems (IACS) per IEC 62443-3-2. It addresses zone partitioning based on risk assessment, assigning Security Level targets (SL-T), designing conduit security controls, implementing microsegmentation with industrial firewalls, and validating zone architecture through traffic analysis and penetration testing against the Purdue Reference Model.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [implementing-image-provenance-verification-with-cosign](../cybersecurity/implementing-image-provenance-verification-with-cosign/) — Use when sign and verify container image provenance using Sigstore Cosign with keyless OIDC-based signing, attestations, and Kubernetes admission enforcement. Use when working with implementing image provenance verification with cosign.
  `cosign` `sigstore` `image-signing` `supply-chain` `provenance`

- [implementing-immutable-backup-with-restic](../cybersecurity/implementing-immutable-backup-with-restic/) — Use when implementing immutable backup strategy using restic with S3-compatible storage and object lock for ransomware-resistant data protection. Automates backup creation, integrity verification via restic check --read-data, snapshot retention policy enforcement, and restore testing. Integrates with AWS S3 Object Lock, MinIO, and Backblaze B2 for WORM (Write Once Read Many) storage that prevents backup deletion or encryption by ransomware actors.
  `restic` `backup` `immutable` `ransomware` `s3`

- [implementing-infrastructure-as-code-security-scanning](../cybersecurity/implementing-infrastructure-as-code-security-scanning/) — Use when this skill covers implementing automated security scanning for Infrastructure as Code (IaC) templates using tools like Checkov, tfsec, and KICS. It addresses detecting misconfigurations in Terraform, CloudFormation, Kubernetes manifests, and Helm charts before deployment, establishing policy-based governance, and integrating IaC scanning into CI/CD pipelines to prevent insecure cloud resource provisioning.
  `devsecops` `cicd` `iac-security` `checkov` `tfsec`

- [implementing-iso-27001-information-security-management](../cybersecurity/implementing-iso-27001-information-security-management/) — Use when ISO/IEC 27001:2022 is the international standard for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS). This skill covers the complete
  `compliance` `governance` `iso27001` `isms` `risk-management`

- [implementing-just-in-time-access-provisioning](../cybersecurity/implementing-just-in-time-access-provisioning/) — Use when implementing Just-In-Time (JIT) access provisioning to eliminate standing privileges by granting temporary, time-bound access only when needed. This skill covers JIT architecture design, approval workflo
  `iam` `identity` `access-control` `jit` `provisioning`

- [implementing-jwt-signing-and-verification](../cybersecurity/implementing-jwt-signing-and-verification/) — Use when JSON Web Tokens (JWT) defined in RFC 7519 are compact, URL-safe tokens used for authentication and authorization in web applications. This skill covers implementing secure JWT signing with HMAC-SHA256
  `cryptography` `jwt` `authentication` `token-security` `digital-signatures`

- [implementing-kubernetes-network-policy-with-calico](../cybersecurity/implementing-kubernetes-network-policy-with-calico/) — Use when implement Kubernetes network segmentation using Calico NetworkPolicy and GlobalNetworkPolicy for zero-trust pod-to-pod communication. Use when implementing kubernetes network segmentation using calico networkpolicy and globalnetworkpolicy for.
  `calico` `kubernetes` `network-policy` `network-segmentation` `zero-trust`

- [implementing-kubernetes-pod-security-standards](../cybersecurity/implementing-kubernetes-pod-security-standards/) — Use when pod Security Standards (PSS) define three levels of security policies -- Privileged, Baseline, and Restricted -- enforced by the Pod Security Admission (PSA) controller built into Kubernetes 1.25+. PS. Use when working with implementing kubernetes pod security standards.
  `containers` `kubernetes` `security` `pod-security` `PSA`

- [implementing-llm-guardrails-for-security](../cybersecurity/implementing-llm-guardrails-for-security/) — Use when implements input and output validation guardrails for LLM-powered applications to prevent prompt injection, data leakage, toxic content generation, and hallucinated outputs. Builds a security validation pipeline using NVIDIA NeMo Guardrails Colang definitions, custom Python validators for PII detection and content policy enforcement, and the Guardrails AI framework for structured output validation. Use when working with implementing llm guardrails for security.
  `LLM-guardrails` `NeMo-Guardrails` `input-validation` `output-filtering` `AI-safety`

- [implementing-log-forwarding-with-fluentd](../cybersecurity/implementing-log-forwarding-with-fluentd/) — Use when configure Fluentd and Fluent Bit for centralized log aggregation, routing, filtering, and enrichment across distributed infrastructure. Use when configureing fluentd and fluent bit for centralized log aggregation, routing,.
  `fluentd` `fluent-bit` `log-aggregation` `log-forwarding` `siem`

- [implementing-log-integrity-with-blockchain](../cybersecurity/implementing-log-integrity-with-blockchain/) — Use when build an append-only log integrity chain using SHA-256 hash chaining for tamper detection. Each log entry is hashed with the previous entry's hash to create a blockchain-like structure where modifying any entry invalidates all subsequent hashes. Implements log ingestion, chain verification, tamper detection with pinpoint identification, and periodic checkpoint anchoring to external timestamping services. Use when building an append-only log integrity chain using sha-256 hash chaining.
  `implementing` `log` `integrity` `with`

- [implementing-memory-protection-with-dep-aslr](../cybersecurity/implementing-memory-protection-with-dep-aslr/) — Use when implements memory protection mechanisms including DEP (Data Execution Prevention), ASLR (Address Space Layout Randomization), CFG (Control Flow Guard), and other exploit mitigations to prevent memory corruption attacks. Use when hardening endpoints against buffer overflow exploits, ROP chains, and code injection. Activates for requests involving memory protection, exploit mitigation, DEP, ASLR, or CFG configuration.

  `endpoint` `memory-protection` `DEP` `ASLR` `exploit-mitigation`

- [implementing-microsegmentation-with-guardicore](../cybersecurity/implementing-microsegmentation-with-guardicore/) — Use when implementing microsegmentation using Akamai Guardicore Segmentation to map application dependencies, create granular network policies, visualize east-west traffic flows, and enforce least-privilege communication between workloads across data centers and cloud. . Use when working with implementing microsegmentation with guardicore.
  `microsegmentation` `guardicore` `akamai` `zero-trust` `east-west-traffic`

- [implementing-mimecast-targeted-attack-protection](../cybersecurity/implementing-mimecast-targeted-attack-protection/) — Use when deploy Mimecast Targeted Threat Protection including URL Protect, Attachment Protect, Impersonation Protect, and Internal Email Protect to defend against advanced phishing and spearphishing attacks. Use when deploying mimecast targeted threat protection including url protect, attachment protect,.
  `mimecast` `email-security` `targeted-threat-protection` `url-protect` `impersonation`

- [implementing-mitre-attack-coverage-mapping](../cybersecurity/implementing-mitre-attack-coverage-mapping/) — Use when implement MITRE ATT&CK coverage mapping to identify detection gaps, prioritize rule development, and measure SOC detection maturity against adversary techniques. Use when implementing mitre att&ck coverage mapping to identify detection gaps, prioritize.
  `mitre-attack` `detection-coverage` `gap-analysis` `attack-navigator` `soc`

- [implementing-mobile-application-management](../cybersecurity/implementing-mobile-application-management/) — Use when implements Mobile Application Management (MAM) policies to protect enterprise data on managed and unmanaged mobile devices through app-level controls including data loss prevention, selective wipe, app configuration, and containerization. Use when securing corporate apps on BYOD devices, implementing Intune App Protection Policies, or enforcing data separation between personal and work apps.
  `mobile-security` `android` `ios` `mam` `enterprise-security`

- [implementing-mtls-for-zero-trust-services](../cybersecurity/implementing-mtls-for-zero-trust-services/) — Use when configures mutual TLS (mTLS) authentication between microservices using Python cryptography library for certificate generation and ssl module for TLS verification. Validates certificate chains, checks expiration, and audits mTLS deployment status. Use when implementing zero-trust service-to-service authentication.

  `implementing` `mtls` `for` `zero`

- [implementing-nerc-cip-compliance-controls](../cybersecurity/implementing-nerc-cip-compliance-controls/) — Use when this skill covers implementing North American Electric Reliability Corporation Critical Infrastructure Protection (NERC CIP) compliance controls for Bulk Electric System (BES) cyber systems. It addresses asset categorization (CIP-002), electronic security perimeters (CIP-005), system security management (CIP-007), configuration management (CIP-010), supply chain risk management (CIP-013), and the 2025 updates including mandatory MFA for remote access and expanded low-impact asset req...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [implementing-network-access-control](../cybersecurity/implementing-network-access-control/) — Use when implements 802.1X port-based network access control using RADIUS authentication, PacketFence NAC, and switch configurations to enforce identity-based access policies, posture assessment, and automatic VLAN assignment for authorized devices. . Use when working with implementing network access control.
  `network-security` `nac` `802.1x` `radius` `packetfence`

- [implementing-network-access-control-with-cisco-ise](../cybersecurity/implementing-network-access-control-with-cisco-ise/) — Use when deploy Cisco Identity Services Engine for 802.1X wired and wireless authentication, MAC Authentication Bypass, posture assessment, and dynamic VLAN assignment for network access control. Use when deploying cisco identity services engine for 802.1x wired and wireless.
  `cisco-ise` `802.1x` `nac` `radius` `network-access-control`

- [implementing-network-deception-with-honeypots](../cybersecurity/implementing-network-deception-with-honeypots/) — Use when deploy and manage network honeypots using OpenCanary, T-Pot, or Cowrie to detect unauthorized access, lateral movement, and attacker reconnaissance. Use when deploying and manage network honeypots using opencanary, t-pot, or cowrie.
  `deception` `honeypot` `opencanary` `cowrie` `t-pot`

- [implementing-network-intrusion-prevention-with-suricata](../cybersecurity/implementing-network-intrusion-prevention-with-suricata/) — Use when deploy and configure Suricata as a network intrusion prevention system with custom rules, Emerging Threats rulesets, and inline traffic inspection for real-time threat blocking. Use when deploying and configure suricata as a network intrusion prevention system.
  `suricata` `ips` `ids` `intrusion-prevention` `network-security`

- [implementing-network-policies-for-kubernetes](../cybersecurity/implementing-network-policies-for-kubernetes/) — Use when kubernetes NetworkPolicies provide pod-level network segmentation by defining ingress and egress rules that control traffic flow between pods, namespaces, and external endpoints. Combined with CNI plu. Use when working with implementing network policies for kubernetes.
  `containers` `kubernetes` `security` `network-policies` `microsegmentation`

- [implementing-network-segmentation-for-ot](../cybersecurity/implementing-network-segmentation-for-ot/) — Use when this skill covers implementing network segmentation in Operational Technology environments using VLANs, industrial firewalls, data diodes, and software-defined networking. It addresses the Purdue Model-based segmentation strategy, migration from flat networks to segmented architectures without disrupting operations, configuring OT-aware firewalls with industrial protocol deep packet inspection, and validating segmentation effectiveness through traffic analysis.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [implementing-network-segmentation-with-firewall-zones](../cybersecurity/implementing-network-segmentation-with-firewall-zones/) — Use when design and implement network segmentation using firewall security zones, VLANs, ACLs, and microsegmentation policies to restrict lateral movement and enforce least-privilege network access. Use when designing and implement network segmentation using firewall security zones, vlans,.
  `network-segmentation` `firewall-zones` `vlan` `microsegmentation` `lateral-movement`

- [implementing-network-traffic-analysis-with-arkime](../cybersecurity/implementing-network-traffic-analysis-with-arkime/) — Use when deploy and query Arkime (formerly Moloch) for full packet capture network traffic analysis. Uses the Arkime API v3 to search sessions, download PCAPs, analyze connection patterns, detect beaconing behavior, and identify suspicious network flows. Monitors DNS queries, HTTP traffic, and TLS certificate anomalies across captured traffic. Use when deploying and query arkime (formerly moloch) for full packet capture.
  `implementing` `network` `traffic` `analysis`

- [implementing-network-traffic-baselining](../cybersecurity/implementing-network-traffic-baselining/) — Use when build network traffic baselines from NetFlow/IPFIX data using Python pandas for statistical analysis, z-score anomaly detection, and hourly/daily traffic pattern profiling. Use when building network traffic baselines from netflow/ipfix data using python pandas.
  `netflow` `ipfix` `traffic-analysis` `baselining` `anomaly-detection`

- [implementing-next-generation-firewall-with-palo-alto](../cybersecurity/implementing-next-generation-firewall-with-palo-alto/) — Use when configure and deploy Palo Alto Networks next-generation firewalls with App-ID, User-ID, zone-based policies, SSL decryption, and threat prevention profiles for enterprise network security. Use when configureing and deploy palo alto networks next-generation firewalls with app-id,.
  `palo-alto` `ngfw` `firewall` `app-id` `user-id`

- [implementing-opa-gatekeeper-for-policy-enforcement](../cybersecurity/implementing-opa-gatekeeper-for-policy-enforcement/) — Use when enforce Kubernetes admission policies using OPA Gatekeeper with ConstraintTemplates, Rego rules, and the Gatekeeper policy library. Use when working with implementing opa gatekeeper for policy enforcement.
  `opa` `gatekeeper` `kubernetes` `admission-control` `policy-as-code`

- [implementing-ot-incident-response-playbook](../cybersecurity/implementing-ot-incident-response-playbook/) — Use when develop and implement OT-specific incident response playbooks aligned with SANS PICERL framework, IEC 62443, and NIST SP 800-82 that address unique ICS challenges including safety-critical systems, limited downtime tolerance, and coordination between IT SOC, OT engineering, and plant operations teams. . Use when working with implementing ot incident response playbook.
  `ot-security` `ics` `incident-response` `playbook` `sans`

- [implementing-ot-network-traffic-analysis-with-nozomi](../cybersecurity/implementing-ot-network-traffic-analysis-with-nozomi/) — Use when deploy Nozomi Networks Guardian sensors for passive OT network traffic analysis to achieve comprehensive asset visibility, real-time threat detection, and vulnerability assessment across industrial control systems without disrupting operations, leveraging behavioral anomaly detection and protocol-aware monitoring. . Use when working with implementing ot network traffic analysis with nozomi.
  `ot-security` `ics` `nozomi` `guardian` `network-monitoring`

- [implementing-pam-for-database-access](../cybersecurity/implementing-pam-for-database-access/) — Use when deploying privileged access management for database systems including Oracle, SQL Server, PostgreSQL, and MySQL. Covers session proxy configuration, credential vaulting, query auditing, dynamic credentia
  `iam` `identity` `access-control` `privileged-access` `pam`

- [implementing-passwordless-auth-with-microsoft-entra](../cybersecurity/implementing-passwordless-auth-with-microsoft-entra/) — Use when implements passwordless authentication using Microsoft Entra ID with FIDO2 security keys, Windows Hello for Business, Microsoft Authenticator passkeys, and certificate-based authentication to eliminate password-based attacks. Activates for requests involving passwordless deployment, FIDO2 passkey configuration, phishing-resistant MFA, or Microsoft Entra authentication method policies. . Use when working with implementing passwordless auth with microsoft entra.
  `passwordless` `FIDO2` `passkeys` `Microsoft-Entra` `Windows-Hello`

- [implementing-passwordless-authentication-with-fido2](../cybersecurity/implementing-passwordless-authentication-with-fido2/) — Use when deploying FIDO2/WebAuthn passwordless authentication using security keys and platform authenticators. Covers WebAuthn API integration, FIDO2 server configuration, passkey enrollment, biometric authentica
  `iam` `identity` `access-control` `authentication` `fido2`

- [implementing-patch-management-for-ot-systems](../cybersecurity/implementing-patch-management-for-ot-systems/) — Use when this skill covers implementing a structured patch management program for OT/ICS environments where traditional IT patching approaches can cause process disruption or safety hazards. It addresses vendor compatibility testing, risk-based patch prioritization, staged deployment through test environments, maintenance window coordination, rollback procedures, and compensating controls when patches cannot be applied due to operational constraints or vendor restrictions.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [implementing-patch-management-workflow](../cybersecurity/implementing-patch-management-workflow/) — Use when patch management is the systematic process of identifying, testing, deploying, and verifying software updates to remediate vulnerabilities across an organization's IT infrastructure. An effective patc. Use when working with implementing patch management workflow.
  `vulnerability-management` `patch-management` `wsus` `sccm` `ansible`

- [implementing-pci-dss-compliance-controls](../cybersecurity/implementing-pci-dss-compliance-controls/) — Use when pCI DSS 4.0.1 establishes 12 requirements across 6 control objectives for organizations that store, process, or transmit cardholder data. With PCI DSS 3.2.1 retiring April 2024 and 51 new requirements. Use when working with implementing pci dss compliance controls.
  `compliance` `governance` `pci-dss` `payment-security` `cardholder-data`

- [implementing-pod-security-admission-controller](../cybersecurity/implementing-pod-security-admission-controller/) — Use when implement Kubernetes Pod Security Admission to enforce baseline and restricted security profiles at namespace level using built-in admission controller. Use when implementing kubernetes pod security admission to enforce baseline and restricted.
  `kubernetes` `pod-security-admission` `psa` `pod-security-standards` `admission-controller`

- [implementing-policy-as-code-with-open-policy-agent](../cybersecurity/implementing-policy-as-code-with-open-policy-agent/) — Use when this skill covers implementing Open Policy Agent (OPA) and Gatekeeper for policy-as-code enforcement in Kubernetes and CI/CD pipelines. It addresses writing Rego policies, deploying OPA Gatekeeper as a Kubernetes admission controller, testing policies in development, and integrating policy evaluation into deployment pipelines.
  `devsecops` `cicd` `opa` `gatekeeper` `policy-as-code`

- [implementing-privileged-access-management-with-cyberark](../cybersecurity/implementing-privileged-access-management-with-cyberark/) — Use when deploying CyberArk Privileged Access Management to discover, vault, rotate, and monitor privileged credentials across enterprise infrastructure. This skill covers vault architecture, session isolation, c
  `iam` `identity` `access-control` `privileged-access` `pam`

- [implementing-privileged-access-workstation](../cybersecurity/implementing-privileged-access-workstation/) — Use when design and implement Privileged Access Workstations (PAWs) with device hardening, just-in-time access, and integration with CyberArk or BeyondTrust for secure administrative operations. Use when designing and implement privileged access workstations (paws) with device hardening,.
  `privileged-access` `PAW` `zero-trust` `device-hardening` `CyberArk`

- [implementing-privileged-session-monitoring](../cybersecurity/implementing-privileged-session-monitoring/) — Use when implementing privileged session monitoring and recording using Privileged Access Management (PAM) solutions, focusing on CyberArk Privileged Session Manager (PSM) and open-source alternatives. Covers session recording configuration, keystroke logging, real-time monitoring, risk-based session analysis, and compliance audit trail generation.
  `PAM` `CyberArk` `PSM` `privileged-session` `session-recording`

- [implementing-proofpoint-email-security-gateway](../cybersecurity/implementing-proofpoint-email-security-gateway/) — Use when deploy and configure Proofpoint Email Protection as a secure email gateway to detect and block phishing, malware, BEC, and spam before messages reach user inboxes. Use when deploying and configure proofpoint email protection as a secure email.
  `email-security` `proofpoint` `secure-email-gateway` `phishing` `anti-spam`

- [implementing-purdue-model-network-segmentation](../cybersecurity/implementing-purdue-model-network-segmentation/) — Use when implement network segmentation based on the Purdue Enterprise Reference Architecture (PERA) model to separate industrial control system networks into hierarchical security zones from Level 0 physical process through Level 5 enterprise, enforcing strict traffic control between OT and IT domains. . Use when working with implementing purdue model network segmentation.
  `ot-security` `ics` `purdue-model` `network-segmentation` `iec62443`

- [implementing-ransomware-backup-strategy](../cybersecurity/implementing-ransomware-backup-strategy/) — Use when designs and implements a ransomware-resilient backup strategy following the 3-2-1-1-0 methodology (3 copies, 2 media types, 1 offsite, 1 immutable/air-gapped, 0 errors on restore verification). Configures backup schedules aligned to RPO/RTO requirements, implements backup credential isolation to prevent ransomware from compromising backup infrastructure, and establishes automated restore testing.
  `ransomware` `backup` `incident-response` `defense` `recovery`

- [implementing-ransomware-kill-switch-detection](../cybersecurity/implementing-ransomware-kill-switch-detection/) — Use when detects and exploits ransomware kill switch mechanisms including mutex-based execution guards, domain-based kill switches, and registry-based termination checks. Implements proactive mutex vaccination and kill switch domain monitoring to prevent ransomware from executing. Activates for requests involving ransomware kill switch analysis, mutex vaccination, WannaCry-style domain kill switches, or malware execution guard detection.
'.
  `ransomware` `kill-switch` `mutex` `detection` `WannaCry`

- [implementing-rapid7-insightvm-for-scanning](../cybersecurity/implementing-rapid7-insightvm-for-scanning/) — Use when deploy and configure Rapid7 InsightVM Security Console and Scan Engines for authenticated and unauthenticated vulnerability scanning across enterprise environments. Use when deploying and configure rapid7 insightvm security console and scan engines.
  `rapid7` `insightvm` `vulnerability-scanning` `nexpose` `scan-engine`

- [implementing-rbac-hardening-for-kubernetes](../cybersecurity/implementing-rbac-hardening-for-kubernetes/) — Use when harden Kubernetes Role-Based Access Control by implementing least-privilege policies, auditing role bindings, eliminating cluster-admin sprawl, and integrating external identity providers. Use when working with implementing rbac hardening for kubernetes.
  `kubernetes` `rbac` `access-control` `least-privilege` `security-hardening`

- [implementing-rsa-key-pair-management](../cybersecurity/implementing-rsa-key-pair-management/) — Use when RSA (Rivest-Shamir-Adleman) is the most widely deployed asymmetric cryptographic algorithm, used for digital signatures, key exchange, and encryption. This skill covers generating, storing, rotating,
  `cryptography` `rsa` `key-management` `pki` `asymmetric-encryption`

- [implementing-runtime-application-self-protection](../cybersecurity/implementing-runtime-application-self-protection/) — Use when deploy Runtime Application Self-Protection (RASP) agents to detect and block attacks from within application runtime, covering OpenRASP integration, attack pattern detection, and security policy configuration for Java and Python web applications. Use when deploying runtime application self-protection (rasp) agents to detect and block.
  `rasp` `application-security` `openrasp` `runtime-protection` `sqli`

- [implementing-runtime-security-with-tetragon](../cybersecurity/implementing-runtime-security-with-tetragon/) — Use when implement eBPF-based runtime security observability and enforcement in Kubernetes clusters using Cilium Tetragon for kernel-level threat detection and policy enforcement. Use when implementing ebpf-based runtime security observability and enforcement in kubernetes clusters.
  `tetragon` `ebpf` `runtime-security` `kubernetes` `cilium`

- [implementing-saml-sso-with-okta](../cybersecurity/implementing-saml-sso-with-okta/) — Use when implementing SAML 2.0 Single Sign-On (SSO) using Okta as the Identity Provider (IdP). This skill covers end-to-end configuration of SAML authentication flows, attribute mapping, certificate management, a
  `iam` `identity` `access-control` `authentication` `saml`

- [implementing-scim-provisioning-with-okta](../cybersecurity/implementing-scim-provisioning-with-okta/) — Use when implementing automated user provisioning and deprovisioning using SCIM 2.0 protocol with Okta as the identity provider.
  `scim` `okta` `provisioning` `identity-management` `automation`

- [implementing-secret-scanning-with-gitleaks](../cybersecurity/implementing-secret-scanning-with-gitleaks/) — Use when this skill covers implementing Gitleaks for detecting and preventing hardcoded secrets in git repositories. It addresses configuring pre-commit hooks, CI/CD pipeline integration, custom rule authoring for organization-specific secrets, baseline management for existing repositories, and remediation workflows for exposed credentials.
  `devsecops` `cicd` `secret-scanning` `gitleaks` `pre-commit`

- [implementing-secrets-management-with-vault](../cybersecurity/implementing-secrets-management-with-vault/) — Use when this skill covers deploying HashiCorp Vault for centralized secrets management across cloud environments, including dynamic secret generation for databases and cloud providers, transit encryption, PKI certificate management, and Kubernetes integration. It addresses eliminating hardcoded credentials from application code and CI/CD pipelines by implementing short-lived, automatically rotated secrets.
  `hashicorp-vault` `secrets-management` `dynamic-secrets` `credential-rotation` `zero-trust`

- [implementing-secrets-scanning-in-ci-cd](../cybersecurity/implementing-secrets-scanning-in-ci-cd/) — Use when integrate gitleaks and trufflehog into CI/CD pipelines to detect leaked secrets before deployment. Use when integrateing gitleaks and trufflehog into ci/cd pipelines to detect leaked.
  `secrets-scanning` `gitleaks` `trufflehog` `ci-cd`

- [implementing-security-chaos-engineering](../cybersecurity/implementing-security-chaos-engineering/) — Use when implements security chaos engineering experiments that deliberately disable or degrade security controls to verify detection and response capabilities. Tests WAF bypass, firewall rule removal, log pipeline disruption, and EDR disablement scenarios using boto3 and subprocess. Use when validating SOC detection coverage and resilience.

  `implementing` `security` `chaos` `engineering`

- [implementing-security-information-sharing-with-stix2](../cybersecurity/implementing-security-information-sharing-with-stix2/) — Use when creating, validating, and sharing STIX 2.1 threat intelligence objects using the stix2 Python library. Covers indicators, malware, campaigns, relationships, bundles, and TAXII 2.1 publishing.
  `stix` `taxii` `threat-sharing` `intelligence-exchange`

- [implementing-security-monitoring-with-datadog](../cybersecurity/implementing-security-monitoring-with-datadog/) — Use when implementing security monitoring using Datadog Cloud SIEM, Cloud Security Management (CSM), and Workload Protection to detect threats, enforce compliance, and respond to security events across cloud and hybrid infrastructure. Covers Agent deployment, log source ingestion, detection rule creation, security dashboards, and automated notification workflows. Activates for requests involving Datadog security setup, Cloud SIEM configuration, CSM threat detection, or security monitoring das...
  `siem` `monitoring` `datadog` `cloud-security` `log-analysis`

- [implementing-semgrep-for-custom-sast-rules](../cybersecurity/implementing-semgrep-for-custom-sast-rules/) — Use when write custom Semgrep SAST rules in YAML to detect application-specific vulnerabilities, enforce coding standards, and integrate into CI/CD pipelines. Use when writeing custom semgrep sast rules in yaml to detect application-specific.
  `semgrep` `sast` `static-analysis` `custom-rules` `devsecops`

- [implementing-siem-correlation-rules-for-apt](../cybersecurity/implementing-siem-correlation-rules-for-apt/) — Use when write multi-event correlation rules that detect APT lateral movement by chaining Windows authentication events, process execution telemetry, and network connection logs across hosts. Uses Splunk SPL and Sigma rule format to correlate Event IDs 4624, 4648, 4688, and Sysmon Events 1/3 within sliding time windows to surface attack sequences invisible to single-event detections. Use when writeing multi-event correlation rules that detect apt lateral movement by.
  `implementing` `siem` `correlation` `rules`

- [implementing-siem-use-case-tuning](../cybersecurity/implementing-siem-use-case-tuning/) — Use when tune SIEM detection rules to reduce false positives by analyzing alert volumes, creating whitelists, adjusting thresholds, and measuring detection efficacy metrics in Splunk and Elastic. Use when working with implementing siem use case tuning.
  `siem` `detection-engineering` `false-positive-reduction` `splunk` `elastic`

- [implementing-siem-use-cases-for-detection](../cybersecurity/implementing-siem-use-cases-for-detection/) — Use when implements SIEM detection use cases by designing correlation rules, threshold alerts, and behavioral analytics mapped to MITRE ATT&CK techniques across Splunk, Elastic, and Sentinel. Use when SOC teams need to expand detection coverage, formalize use case lifecycle management, or build a detection library aligned to organizational threat profile.

  `soc` `siem` `use-cases` `detection-engineering` `mitre-attack`

- [implementing-sigstore-for-software-signing](../cybersecurity/implementing-sigstore-for-software-signing/) — Use when implements Sigstore-based software signing and verification using Cosign keyless signing, Rekor transparency log verification, and Fulcio certificate authority integration to establish cryptographic provenance for container images, binaries, and software artifacts. The practitioner configures OIDC-based identity binding, verifies signing events against the Rekor transparency log, and integrates signing workflows into CI/CD pipelines.
  `sigstore` `cosign` `rekor` `fulcio` `software-signing`

- [implementing-soar-automation-with-phantom](../cybersecurity/implementing-soar-automation-with-phantom/) — Use when implements Security Orchestration, Automation, and Response (SOAR) workflows using Splunk SOAR (formerly Phantom) to automate alert triage, IOC enrichment, containment actions, and incident response playbooks. Use when SOC teams need to reduce manual analyst work, standardize response procedures, or integrate multiple security tools into automated workflows.

  `soc` `soar` `phantom` `splunk-soar` `automation`

- [implementing-soar-playbook-for-phishing](../cybersecurity/implementing-soar-playbook-for-phishing/) — Use when automating phishing incident response using Splunk SOAR REST API to create containers, add artifacts, and trigger playbooks
  `soar` `splunk-phantom` `phishing` `incident-response`

- [implementing-soar-playbook-with-palo-alto-xsoar](../cybersecurity/implementing-soar-playbook-with-palo-alto-xsoar/) — Use when implementing automated incident response playbooks in Cortex XSOAR to orchestrate security workflows across SOC tools and reduce manual response time.
  `xsoar` `soar` `palo-alto` `playbook` `automation`

- [implementing-stix-taxii-feed-integration](../cybersecurity/implementing-stix-taxii-feed-integration/) — Use when STIX (Structured Threat Information eXpression) and TAXII (Trusted Automated eXchange of Intelligence Information) are OASIS open standards for representing and transporting cyber threat intelligence.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [implementing-supply-chain-security-with-in-toto](../cybersecurity/implementing-supply-chain-security-with-in-toto/) — Use when implement software supply chain integrity verification for container builds using the in-toto framework to create cryptographically signed attestations across CI/CD pipeline steps. Use when implementing software supply chain integrity verification for container builds using.
  `in-toto` `supply-chain-security` `attestation` `slsa` `sigstore`

- [implementing-syslog-centralization-with-rsyslog](../cybersecurity/implementing-syslog-centralization-with-rsyslog/) — Use when configuring rsyslog for centralized log collection with TLS encryption, custom templates, and log rotation. Generates server and client configuration files with GnuTLS stream drivers, x509 certificate authentication, per-host log segregation, and reliable queue settings for high-availability syslog infrastructure.
  `implementing` `syslog` `centralization` `with`

- [implementing-taxii-server-with-opentaxii](../cybersecurity/implementing-taxii-server-with-opentaxii/) — Use when deploying and configuring an OpenTAXII server to share and consume STIX-formatted cyber threat intelligence using the TAXII 2.1 protocol for automated indicator exchange between organizations.
  `taxii` `stix` `opentaxii` `threat-sharing` `cti`

- [implementing-threat-intelligence-lifecycle-management](../cybersecurity/implementing-threat-intelligence-lifecycle-management/) — Use when implement a structured threat intelligence lifecycle encompassing planning, collection, processing, analysis, dissemination, and feedback stages to produce actionable intelligence for organizational decision-making. Use when implementing a structured threat intelligence lifecycle encompassing planning, collection, processing,.
  `threat-intelligence` `lifecycle` `intelligence-cycle` `collection` `analysis`

- [implementing-threat-modeling-with-mitre-attack](../cybersecurity/implementing-threat-modeling-with-mitre-attack/) — Use when implements threat modeling using the MITRE ATT&CK framework to map adversary TTPs against organizational assets, assess detection coverage gaps, and prioritize defensive investments. Use when SOC teams need to align detection engineering with threat landscape, conduct threat assessments for new environments, or justify security tool procurement.

  `soc` `mitre-attack` `threat-modeling` `ttp` `detection-coverage`

- [implementing-ticketing-system-for-incidents](../cybersecurity/implementing-ticketing-system-for-incidents/) — Use when implements an integrated incident ticketing system connecting SIEM alerts to ServiceNow, Jira, or TheHive for structured incident tracking, SLA management, escalation workflows, and compliance documentation. Use when SOC teams need formalized incident lifecycle management with automated ticket creation, assignment routing, and resolution tracking.

  `soc` `ticketing` `servicenow` `jira` `thehive`

- [implementing-usb-device-control-policy](../cybersecurity/implementing-usb-device-control-policy/) — Use when implements USB device control policies to restrict unauthorized removable media access on endpoints, preventing data exfiltration and malware introduction via USB devices. Use when deploying device control via Group Policy, Intune, or EDR platforms to enforce USB restrictions. Activates for requests involving USB control, removable media policy, device control, or data loss prevention via USB.

  `endpoint` `USB-control` `device-control` `data-loss-prevention` `removable-media`

- [implementing-velociraptor-for-ir-collection](../cybersecurity/implementing-velociraptor-for-ir-collection/) — Use when deploy and configure Velociraptor for scalable endpoint forensic artifact collection during incident response using VQL queries, hunts, and pre-built artifact packs across Windows, Linux, and macOS environments. Use when deploying and configure velociraptor for scalable endpoint forensic artifact collection.
  `velociraptor` `dfir` `endpoint-collection` `vql` `forensic-artifacts`

- [implementing-vulnerability-management-with-greenbone](../cybersecurity/implementing-vulnerability-management-with-greenbone/) — Use when deploy and operate Greenbone/OpenVAS vulnerability management using the python-gvm library to create scan targets, execute vulnerability scans, and parse scan reports via GMP protocol. Use when deploying and operate greenbone/openvas vulnerability management using the python-gvm library.
  `openvas` `greenbone` `vulnerability-scanning` `gmp` `python-gvm`

- [implementing-vulnerability-remediation-sla](../cybersecurity/implementing-vulnerability-remediation-sla/) — Use when vulnerability remediation SLAs define mandatory timeframes for patching or mitigating identified vulnerabilities based on severity, asset criticality, and exploit availability. Effective SLA programs. Use when working with implementing vulnerability remediation sla.
  `vulnerability-management` `cve` `sla` `remediation` `patch-management`

- [implementing-vulnerability-sla-breach-alerting](../cybersecurity/implementing-vulnerability-sla-breach-alerting/) — Use when building automated alerting for vulnerability remediation SLA breaches with severity-based timelines, escalation workflows, and compliance reporting dashboards.
  `vulnerability-sla` `remediation-tracking` `alerting` `compliance` `sla-breach`

- [implementing-web-application-logging-with-modsecurity](../cybersecurity/implementing-web-application-logging-with-modsecurity/) — Use when configuring ModSecurity WAF with OWASP Core Rule Set (CRS) for web application logging, tuning rules to reduce false positives, analyze audit logs for attack detection, and implement custom SecRules for application-specific threats. The analyst configures SecRuleEngine, SecAuditEngine, and CRS paranoia levels to balance security coverage with operational stability.
  `modsecurity` `waf` `crs` `owasp` `web-security`

- [implementing-zero-knowledge-proof-for-authentication](../cybersecurity/implementing-zero-knowledge-proof-for-authentication/) — Use when zero-Knowledge Proofs (ZKPs) allow a prover to demonstrate knowledge of a secret (such as a password or private key) without revealing the secret itself. This skill implements the Schnorr identificati. Use when working with implementing zero knowledge proof for authentication.
  `cryptography` `zero-knowledge-proof` `authentication` `privacy` `zkp`

- [implementing-zero-standing-privilege-with-cyberark](../cybersecurity/implementing-zero-standing-privilege-with-cyberark/) — Use when deploy CyberArk Secure Cloud Access to eliminate standing privileges in hybrid and multi-cloud environments using just-in-time access with time, entitlement, and approval controls. Use when deploying cyberark secure cloud access to eliminate standing privileges in.
  `cyberark` `zero-standing-privilege` `jit-access` `pam` `cloud-security`

- [implementing-zero-trust-dns-with-nextdns](../cybersecurity/implementing-zero-trust-dns-with-nextdns/) — Use when implement NextDNS as a zero trust DNS filtering layer with encrypted resolution, threat intelligence blocking, privacy protection, and organizational policy enforcement across all endpoints. Use when implementing nextdns as a zero trust dns filtering layer with.
  `zero-trust` `dns` `nextdns` `dns-over-https` `dns-over-tls`

- [implementing-zero-trust-for-saas-applications](../cybersecurity/implementing-zero-trust-for-saas-applications/) — Use when implementing zero trust access controls for SaaS applications using CASB, SSPM, conditional access policies, OAuth app governance, and session controls to enforce identity verification, device compliance, and data protection for cloud-hosted services. . Use when working with implementing zero trust for saas applications.
  `zero-trust` `saas-security` `casb` `sspm` `conditional-access`

- [implementing-zero-trust-in-cloud](../cybersecurity/implementing-zero-trust-in-cloud/) — Use when this skill guides organizations through implementing zero trust architecture in cloud environments following NIST SP 800-207 and Google BeyondCorp principles. It covers identity-centric access controls, micro-segmentation, continuous verification, device trust assessment, and deploying Identity-Aware Proxy to eliminate implicit network trust in AWS, Azure, and GCP environments.
  `zero-trust` `beyondcorp` `identity-aware-proxy` `micro-segmentation` `continuous-verification`

- [implementing-zero-trust-network-access](../cybersecurity/implementing-zero-trust-network-access/) — Use when implementing Zero Trust Network Access (ZTNA) in cloud environments by configuring identity-aware proxies, micro-segmentation, continuous verification with conditional access policies, and replacing traditional VPN-based access with BeyondCorp-style architectures across AWS, Azure, and GCP. . Use when working with implementing zero trust network access.
  `cloud-security` `zero-trust` `ztna` `beyondcorp` `identity-aware-proxy`

- [implementing-zero-trust-network-access-with-zscaler](../cybersecurity/_deprecated/implementing-zero-trust-network-access-with-zscaler/) — Use when implement Zero Trust Network Access using Zscaler Private Access (ZPA) to replace traditional VPN with identity-based, context-aware access to private applications through the Zscaler Zero Trust Exchange. Use when implementing zero trust network access using zscaler private access (zpa).
  `zero-trust` `ztna` `zscaler` `network-access` `vpn-replacement`

- [implementing-zero-trust-with-beyondcorp](../cybersecurity/_deprecated/implementing-zero-trust-with-beyondcorp/) — Use when deploy Google BeyondCorp Enterprise zero trust access controls using Identity-Aware Proxy (IAP), context-aware access policies, device trust validation, and Access Context Manager to enforce identity and posture-based access to GCP resources and internal applications. Use when deploying google beyondcorp enterprise zero trust access controls using identity-aware.
  `zero-trust` `beyondcorp` `google-cloud` `iap` `context-aware-access`

- [implementing-zero-trust-with-hashicorp-boundary](../cybersecurity/implementing-zero-trust-with-hashicorp-boundary/) — Use when implement HashiCorp Boundary for identity-aware zero trust infrastructure access management with dynamic credential brokering, session recording, and Vault integration. Use when implementing hashicorp boundary for identity-aware zero trust infrastructure access management.
  `zero-trust` `hashicorp` `boundary` `privileged-access` `vault`

- [integrating-dast-with-owasp-zap-in-pipeline](../cybersecurity/integrating-dast-with-owasp-zap-in-pipeline/) — Use when this skill covers integrating OWASP ZAP (Zed Attack Proxy) for Dynamic Application Security Testing in CI/CD pipelines. It addresses configuring baseline, full, and API scans against running applications, interpreting ZAP findings, tuning scan policies, and establishing DAST quality gates in GitHub Actions and GitLab CI.
  `devsecops` `cicd` `dast` `owasp-zap` `dynamic-testing`

- [integrating-sast-into-github-actions-pipeline](../cybersecurity/integrating-sast-into-github-actions-pipeline/) — Use when this skill covers integrating Static Application Security Testing (SAST) tools—CodeQL and Semgrep—into GitHub Actions CI/CD pipelines. It addresses configuring automated code scanning on pull requests and pushes, tuning rules to reduce false positives, uploading SARIF results to GitHub Advanced Security, and establishing quality gates that block merges when high-severity vulnerabilities are detected.
  `devsecops` `cicd` `sast` `codeql` `semgrep`

- [intercepting-mobile-traffic-with-burpsuite](../cybersecurity/intercepting-mobile-traffic-with-burpsuite/) — Use when intercepts and analyzes HTTP/HTTPS traffic from mobile applications using Burp Suite proxy to identify insecure API communications, authentication flaws, data leakage, and server-side vulnerabilities. Use when performing mobile application penetration testing, assessing API security, or evaluating client-server communication patterns. Activates for requests involving mobile traffic interception, Burp Suite mobile proxy, API security testing, or mobile HTTPS analysis.

  `mobile-security` `android` `ios` `burp-suite` `traffic-interception`

- [investigating-insider-threat-indicators](../cybersecurity/investigating-insider-threat-indicators/) — Use when investigates insider threat indicators including data exfiltration attempts, unauthorized access patterns, policy violations, and pre-departure behaviors using SIEM analytics, DLP alerts, and HR data correlation. Use when SOC teams receive insider threat referrals from HR, detect anomalous data movement by employees, or need to build investigation timelines for potential insider threats.

  `soc` `insider-threat` `data-exfiltration` `dlp` `ueba`

- [investigating-phishing-email-incident](../cybersecurity/investigating-phishing-email-incident/) — Use when investigates phishing email incidents from initial user report through header analysis, URL/attachment detonation, impacted user identification, and containment actions using SOC tools like Splunk, Microsoft Defender, and sandbox analysis platforms. Use when a reported phishing email requires full incident investigation to determine scope and impact.

  `soc` `phishing` `incident-response` `email-security` `splunk`

- [investigating-ransomware-attack-artifacts](../cybersecurity/investigating-ransomware-attack-artifacts/) — Use when identify, collect, and analyze ransomware attack artifacts to determine the variant, initial access vector, encryption scope, and recovery options. Use when working with investigating ransomware attack artifacts.
  `forensics` `ransomware` `malware-analysis` `incident-response` `encryption-recovery`

- [iot-hunter](../cybersecurity/iot-hunter/) — Use when ioT and embedded device security testing — firmware analysis, hardware interfaces, protocol exploitation. Use when testing IoT devices, extracting firmware, analyzing embedded systems, or finding hardware vulnerabilities. Use when working with iot hunter.
  `cybersecurity` `hunter` `iot` `security` `testing`

- [js-reverse](../cybersecurity/js-reverse/) — Use when front-end JavaScript reverse engineering for web apps and anti-bot engines: observe request flows, capture logic via hooks or breakpoints, rebuild in a local Node environment, apply minimal patches, and decode obfuscated signing algorithms. Use when analyzing request signing chains, obfuscated SDKs, or client-side protection logic.
  `javascript` `reverse-engineering` `deobfuscation` `anti-bot` `web-application-security`

- [kernel-killer](../cybersecurity/kernel-killer/) — Use when linux and Windows kernel exploitation for privilege escalation. Use when finding kernel vulnerabilities, exploiting kernel drivers, or escalating privileges from user to root/system.
  `cybersecurity` `kernel` `killer` `security` `threat-defense`

- [managing-cloud-identity-with-okta](../cybersecurity/managing-cloud-identity-with-okta/) — Use when this skill covers implementing Okta as a centralized identity provider for cloud environments, configuring SSO integration with AWS, Azure, and GCP, deploying phishing- resistant MFA with Okta FastPass, managing lifecycle automation for user provisioning and deprovisioning, and enforcing adaptive access policies based on device posture and risk signals.
  `okta` `cloud-identity` `single-sign-on` `phishing-resistant-mfa` `identity-lifecycle`

- [managing-intelligence-lifecycle](../cybersecurity/managing-intelligence-lifecycle/) — Use when manages the end-to-end cyber threat intelligence lifecycle from planning and direction through collection, processing, analysis, dissemination, and feedback to ensure intelligence products meet stakeholder requirements and continuously improve. Use when establishing or maturing a CTI program, defining intelligence requirements with business stakeholders, or building feedback loops between intelligence consumers and producers.
  `CTI` `intelligence-lifecycle` `PIR` `NIST-SP-800-150` `threat-intelligence-program`

- [mapping-mitre-attack-techniques](../cybersecurity/mapping-mitre-attack-techniques/) — Use when maps observed adversary behaviors, security alerts, and detection rules to MITRE ATT&CK techniques and sub-techniques to quantify detection coverage and guide control prioritization. Use when building an ATT&CK-based coverage heatmap, tagging SIEM alerts with technique IDs, aligning security controls to adversary playbooks, or reporting threat exposure to executives. Activates for requests involving ATT&CK Navigator, Sigma rules, MITRE D3FEND, or coverage gap analysis.

  `MITRE-ATT&CK` `ATT&CK-Navigator` `Sigma` `D3FEND` `TTP`

- [mobile-hacking](../cybersecurity/mobile-hacking/) — Use when android and mobile application security testing — emulators, rooting, traffic interception, dynamic instrumentation. Use when testing mobile apps for vulnerabilities, reversing APKs, or bypassing security controls on Android.
  `cybersecurity` `hacking` `mobile` `security` `testing`

- [monitoring-darkweb-sources](../cybersecurity/monitoring-darkweb-sources/) — Use when monitors dark web forums, marketplaces, paste sites, and ransomware leak sites for mentions of organizational assets, leaked credentials, threatened attacks, and threat actor communications to provide early warning intelligence. Use when establishing dark web monitoring coverage, investigating specific data breach claims, or enriching incident investigations with dark web context. Use when working with monitoring darkweb sources.
  `dark-web` `OSINT` `credential-monitoring` `ransomware-leaks` `Recorded-Future`

- [monitoring-scada-modbus-traffic-anomalies](../cybersecurity/monitoring-scada-modbus-traffic-anomalies/) — Use when monitors Modbus TCP traffic on SCADA and ICS networks to detect anomalous function code usage, unauthorized register writes, and suspicious communication patterns. The analyst uses deep packet inspection with pymodbus, Scapy, and Zeek to baseline normal PLC/RTU communication behavior, then applies statistical and rule-based anomaly detection to identify reconnaissance, parameter manipulation, and denial-of-service attacks targeting Modbus devices on port 502.
  `Modbus-TCP` `SCADA` `ICS-security` `deep-packet-inspection` `anomaly-detection`

- [onchain-transaction-forensics](../cybersecurity/onchain-transaction-forensics/) — Use when trace and analyze blockchain transactions to investigate illicit fund flows, identify wallet clusters, and map transaction graphs across multiple blockchains. Use when investigating stolen funds, following money trails on-chain, analyzing suspicious addresses, or tracing cross-chain transactions.
  `blockchain` `forensics` `onchain` `transactions` `wallet`

- [pentest-agent-orchestrator](../cybersecurity/pentest-agent-orchestrator/) — Use when orchestrate 35 specialized Claude Code subagents for offensive security. Use when planning a pentest, routing tasks to specialist agents, or conducting multi-phase security assessments.
  `pentest` `multi-agent` `orchestration` `red-team` `claude-code`

- [pentestagent-tui](../cybersecurity/pentestagent-tui/) — Use when aI-powered pentesting terminal UI with 4 modes (Assist, Agent, Crew, Interact) and RAG knowledge system. Use when running interactive pentests, multi-agent security assessments, or.
  `pentest` `tui` `multi-agent` `rag` `knowledge-graph`

- [performing-access-recertification-with-saviynt](../cybersecurity/performing-access-recertification-with-saviynt/) — Use when configure and execute access recertification campaigns in Saviynt Enterprise Identity Cloud to validate user entitlements, revoke excessive access, and maintain compliance with SOX, SOC2, and HIPAA. Use when configureing and execute access recertification campaigns in saviynt enterprise identity.
  `saviynt` `access-recertification` `identity-governance` `compliance` `certification-campaign`

- [performing-access-review-and-certification](../cybersecurity/performing-access-review-and-certification/) — Use when conduct systematic access reviews and certifications to ensure users have appropriate access rights aligned with their roles. This skill covers review campaign design, reviewer selection, risk-based p
  `iam` `identity` `access-control` `access-review` `certification`

- [performing-active-directory-bloodhound-analysis](../cybersecurity/performing-active-directory-bloodhound-analysis/) — Use when use BloodHound and SharpHound to enumerate Active Directory relationships and identify attack paths from compromised users to Domain Admin. Use when working with performing active directory bloodhound analysis.
  `bloodhound` `active-directory` `sharphound` `attack-path` `ad-enumeration`

- [performing-active-directory-compromise-investigation](../cybersecurity/performing-active-directory-compromise-investigation/) — Use when investigate Active Directory compromise by analyzing authentication logs, replication metadata, Group Policy changes, and Kerberos ticket anomalies to identify attacker persistence and lateral movement paths. Use when working with performing active directory compromise investigation.
  `active-directory` `compromise-investigation` `identity-forensics` `kerberos` `lateral-movement`

- [performing-active-directory-forest-trust-attack](../cybersecurity/performing-active-directory-forest-trust-attack/) — Use when enumerate and audit Active Directory forest trust relationships using impacket for SID filtering analysis, trust key extraction, cross-forest SID history abuse detection, and inter-realm Kerberos ticket assessment. Use when working with performing active directory forest trust attack.
  `active-directory` `forest-trust` `impacket` `SID-filtering` `kerberos`

- [performing-active-directory-penetration-test](../cybersecurity/performing-active-directory-penetration-test/) — Use when conduct a focused Active Directory penetration test to enumerate domain objects, discover attack paths with BloodHound, exploit Kerberos weaknesses, escalate privileges via ADCS/DCSync, and demonstrate domain compromise. Use when conducting a focused active directory penetration test to enumerate domain.
  `active-directory` `BloodHound` `Kerberoasting` `Impacket` `DCSync`

- [performing-active-directory-vulnerability-assessment](../cybersecurity/performing-active-directory-vulnerability-assessment/) — Use when assess Active Directory security posture using PingCastle, BloodHound, and Purple Knight to identify misconfigurations, privilege escalation paths, and attack vectors. Use when working with performing active directory vulnerability assessment.
  `active-directory` `pingcastle` `bloodhound` `purple-knight` `ad-security`

- [performing-adversary-in-the-middle-phishing-detection](../cybersecurity/performing-adversary-in-the-middle-phishing-detection/) — Use when detect and respond to Adversary-in-the-Middle (AiTM) phishing attacks that use reverse proxy kits like EvilProxy, Evilginx, and Tycoon 2FA to bypass MFA and steal session tokens. Use when detecting and respond to adversary-in-the-middle (aitm) phishing attacks that use.
  `aitm` `evilproxy` `evilginx` `phishing` `mfa-bypass`

- [performing-agentless-vulnerability-scanning](../cybersecurity/performing-agentless-vulnerability-scanning/) — Use when configure and execute agentless vulnerability scanning using network protocols, cloud snapshot analysis, and API-based discovery to assess systems without installing endpoint agents. Use when configureing and execute agentless vulnerability scanning using network protocols, cloud.
  `agentless-scanning` `vulnerability-assessment` `cloud-security` `ssh` `wmi`

- [performing-ai-driven-osint-correlation](../cybersecurity/performing-ai-driven-osint-correlation/) — Use when use AI and LLM-based reasoning to correlate findings across multiple OSINT sources—username enumeration, email lookups, social media profiles, domain records, breach databases, and dark-web mentions—into unified intelligence profiles with confidence scoring and link analysis. Use when working with performing ai driven osint correlation.
  `osint` `ai-correlation` `threat-intelligence` `reconnaissance` `link-analysis`

- [performing-alert-triage-with-elastic-siem](../cybersecurity/performing-alert-triage-with-elastic-siem/) — Use when perform systematic alert triage in Elastic Security SIEM to rapidly classify, prioritize, and investigate security alerts for SOC operations. Use when performing systematic alert triage in elastic security siem to rapidly.
  `elastic` `siem` `alert-triage` `soc` `elastic-security`

- [performing-android-app-static-analysis-with-mobsf](../cybersecurity/performing-android-app-static-analysis-with-mobsf/) — Use when performs automated static analysis of Android applications using Mobile Security Framework (MobSF) to identify hardcoded secrets, insecure permissions, vulnerable components, weak cryptography, and code-level security flaws without executing the application. Use when assessing Android APK/AAB files for security vulnerabilities before deployment, during penetration testing, or as part of CI/CD security gates.
  `mobile-security` `android` `mobsf` `static-analysis` `owasp-mobile`

- [performing-api-fuzzing-with-restler](../cybersecurity/performing-api-fuzzing-with-restler/) — Use when uses Microsoft RESTler to perform stateful REST API fuzzing by automatically generating and executing test sequences that exercise API endpoints, discover producer-consumer dependencies between requests, and find security and reliability bugs. The tester compiles an OpenAPI specification into a RESTler fuzzing grammar, configures authentication, runs test/fuzz-lean/fuzz modes, and analyzes results for 500 errors, authentication bypasses, resource leaks, and payload injection vulnerab...
  `api-security` `fuzzing` `restler` `automated-testing` `openapi`

- [performing-api-inventory-and-discovery](../cybersecurity/performing-api-inventory-and-discovery/) — Use when performs API inventory and discovery to identify all API endpoints in an organization's environment including documented, undocumented, shadow, zombie, and deprecated APIs. The tester uses passive traffic analysis, active scanning, DNS enumeration, JavaScript analysis, and cloud resource inventory to build a comprehensive API catalog. Maps to OWASP API9:2023 Improper Inventory Management. Use when working with performing api inventory and discovery.
  `api-security` `owasp` `api-discovery` `shadow-api` `inventory`

- [performing-api-rate-limiting-bypass](../cybersecurity/performing-api-rate-limiting-bypass/) — Use when tests API rate limiting implementations for bypass vulnerabilities by manipulating request headers, IP addresses, HTTP methods, API versions, and encoding schemes to circumvent request throttling controls. The tester identifies rate limit headers, determines enforcement mechanisms, and attempts bypasses including X-Forwarded-For spoofing, parameter pollution, case variation, and endpoint path manipulation. Maps to OWASP API4:2023 Unrestricted Resource Consumption.
  `api-security` `owasp` `rate-limiting` `throttling` `brute-force`

- [performing-api-security-testing-with-postman](../cybersecurity/performing-api-security-testing-with-postman/) — Use when using Postman to perform structured API security testing by building collections that test for OWASP API Security Top 10 vulnerabilities including authentication bypass, authorization flaws, injection, and data exposure. The tester creates environments with multiple user roles, writing test scripts for automated security validation, and integrating Postman with OWASP ZAP and Newman for CI/CD security testing.
  `api-security` `postman` `owasp` `automated-testing` `security-validation`

- [performing-arp-spoofing-attack-simulation](../cybersecurity/performing-arp-spoofing-attack-simulation/) — Use when simulates ARP spoofing attacks in authorized lab or pentest environments using arpspoof, Ettercap, and Scapy to demonstrate man-in-the-middle risks, test network detection capabilities, and validate ARP inspection countermeasures. . Use when working with performing arp spoofing attack simulation.
  `network-security` `arp-spoofing` `mitm` `ettercap` `layer2-attack`

- [performing-asset-criticality-scoring-for-vulns](../cybersecurity/performing-asset-criticality-scoring-for-vulns/) — Use when develop and apply a multi-factor asset criticality scoring model to weight vulnerability prioritization based on business impact, data sensitivity, and operational importance. Use when developing and apply a multi-factor asset criticality scoring model to.
  `asset-criticality` `vulnerability-prioritization` `risk-management` `cmdb` `business-impact`

- [performing-authenticated-scan-with-openvas](../cybersecurity/performing-authenticated-scan-with-openvas/) — Use when configure and execute authenticated vulnerability scans using OpenVAS/Greenbone Vulnerability Management with SSH and SMB credentials for comprehensive host-level assessment. Use when configureing and execute authenticated vulnerability scans using openvas/greenbone vulnerability management.
  `openvas` `gvm` `authenticated-scan` `vulnerability-scanning` `greenbone`

- [performing-authenticated-vulnerability-scan](../cybersecurity/performing-authenticated-vulnerability-scan/) — Use when authenticated (credentialed) vulnerability scanning uses valid system credentials to log into target hosts and perform deep inspection of installed software, patches, configurations, and security sett. Use when working with performing authenticated vulnerability scan.
  `vulnerability-management` `cve` `authenticated-scanning` `credentials` `nessus`

- [performing-automated-malware-analysis-with-cape](../cybersecurity/performing-automated-malware-analysis-with-cape/) — Use when deploying and operating CAPEv2 sandbox for automated malware analysis with behavioral monitoring, payload extraction, configuration parsing, and anti-evasion capabilities.
  `cape` `sandbox` `automated-analysis` `malware-analysis` `behavioral-analysis`

- [performing-aws-account-enumeration-with-scout-suite](../cybersecurity/performing-aws-account-enumeration-with-scout-suite/) — Use when performing comprehensive security posture assessment of AWS accounts using ScoutSuite to enumerate resources, identify misconfigurations, and generate actionable security reports.
  `aws` `scoutsuite` `cloud-security` `enumeration` `misconfiguration`

- [performing-aws-privilege-escalation-assessment](../cybersecurity/performing-aws-privilege-escalation-assessment/) — Use when performing authorized privilege escalation assessments in AWS environments to identify IAM misconfigurations that allow users or roles to elevate their permissions using Pacu, CloudFox, Principal Mapper, and manual IAM policy analysis techniques. . Use when working with performing aws privilege escalation assessment.
  `cloud-security` `aws` `privilege-escalation` `iam` `pacu`

- [performing-bandwidth-throttling-attack-simulation](../cybersecurity/performing-bandwidth-throttling-attack-simulation/) — Use when simulates bandwidth throttling and network degradation attacks using tc, iperf3, and Scapy in authorized environments to test quality-of-service controls, application resilience, and network monitoring detection of traffic manipulation attacks. . Use when working with performing bandwidth throttling attack simulation.
  `network-security` `bandwidth-throttling` `qos` `traffic-shaping` `network-resilience`

- [performing-binary-exploitation-analysis](../cybersecurity/performing-binary-exploitation-analysis/) — Use when analyzing binary exploitation techniques including buffer overflows and ROP chains using pwntools Python library. Covers checksec analysis, gadget discovery with ROPgadget, and exploit development for CTF and authorized security assessments.
  `binary-exploitation` `pwntools` `rop-chains` `buffer-overflow`

- [performing-blind-ssrf-exploitation](../cybersecurity/performing-blind-ssrf-exploitation/) — Use when detect and exploit blind Server-Side Request Forgery vulnerabilities using out-of-band techniques, DNS interactions, and timing analysis to access internal services and cloud metadata endpoints. Use when detecting and exploit blind server-side request forgery vulnerabilities using out-of-band.
  `blind-ssrf` `ssrf` `out-of-band` `burp-collaborator` `cloud-metadata`

- [performing-bluetooth-security-assessment](../cybersecurity/performing-bluetooth-security-assessment/) — Use when assess Bluetooth Low Energy device security by scanning, enumerating GATT services, and detecting vulnerabilities. Use when working with performing bluetooth security assessment.
  `bluetooth` `ble` `gatt` `wireless-security`

- [performing-brand-monitoring-for-impersonation](../cybersecurity/performing-brand-monitoring-for-impersonation/) — Use when monitor for brand impersonation attacks across domains, social media, mobile apps, and dark web channels to detect phishing campaigns, fake sites, and unauthorized brand usage targeting your organization. Use when monitoring for brand impersonation attacks across domains, social media, mobile.
  `brand-monitoring` `impersonation` `phishing` `domain-monitoring` `social-media`

- [performing-clickjacking-attack-test](../cybersecurity/performing-clickjacking-attack-test/) — Use when testing web applications for clickjacking vulnerabilities by assessing frame embedding controls and crafting proof-of-concept overlay attacks during authorized security assessments. Use when working with performing clickjacking attack test.
  `penetration-testing` `clickjacking` `ui-redressing` `web-security` `owasp`

- [performing-cloud-asset-inventory-with-cartography](../cybersecurity/performing-cloud-asset-inventory-with-cartography/) — Use when perform comprehensive cloud asset inventory and relationship mapping using Cartography to build a Neo4j security graph of infrastructure assets, IAM permissions, and attack paths across AWS, GCP, and Azure. Use when performing comprehensive cloud asset inventory and relationship mapping using cartography.
  `cartography` `neo4j` `cloud-security` `asset-inventory` `attack-path`

- [performing-cloud-forensics-investigation](../cybersecurity/performing-cloud-forensics-investigation/) — Use when conduct forensic investigations in cloud environments by collecting and analyzing logs, snapshots, and metadata from AWS, Azure, and GCP services. Use when conducting forensic investigations in cloud environments by collecting and analyzing.
  `forensics` `cloud-forensics` `aws` `azure` `gcp`

- [performing-cloud-forensics-with-aws-cloudtrail](../cybersecurity/performing-cloud-forensics-with-aws-cloudtrail/) — Use when perform forensic investigation of AWS environments using CloudTrail logs to reconstruct attacker activity, identify compromised credentials, and analyze API call patterns. Use when performing forensic investigation of aws environments using cloudtrail logs to.
  `cloud-security` `aws` `cloudtrail` `forensics` `incident-response`

- [performing-cloud-incident-containment-procedures](../cybersecurity/performing-cloud-incident-containment-procedures/) — Use when execute cloud-native incident containment across AWS, Azure, and GCP by isolating compromised resources, revoking credentials, preserving forensic evidence, and applying security group restrictions to prevent lateral movement. Use when working with performing cloud incident containment procedures.
  `cloud-security` `incident-containment` `aws` `azure` `gcp`

- [performing-cloud-log-forensics-with-athena](../cybersecurity/performing-cloud-log-forensics-with-athena/) — Use when uses AWS Athena to query CloudTrail, VPC Flow Logs, S3 access logs, and ALB logs for forensic investigation. Covers CREATE TABLE DDL with partition projection, forensic SQL queries for detecting unauthorized access, data exfiltration, lateral movement, and privilege escalation. Use when investigating AWS security incidents or building cloud-native forensic workflows at scale.

  `cloud` `forensics` `athena` `aws` `cloudtrail`

- [performing-cloud-native-forensics-with-falco](../cybersecurity/performing-cloud-native-forensics-with-falco/) — Use when uses Falco YAML rules for runtime threat detection in containers and Kubernetes, monitoring syscalls for shell spawns, file tampering, network anomalies, and privilege escalation. Manages Falco rules via the Falco gRPC API and parses Falco alert output. Use when building container runtime security or investigating k8s cluster compromises.

  `performing` `cloud` `native` `forensics`

- [performing-cloud-native-threat-hunting-with-aws-detective](../cybersecurity/performing-cloud-native-threat-hunting-with-aws-detective/) — Use when hunting for threats in AWS environments using Detective behavior graphs, entity investigation timelines, GuardDuty finding correlation, and automated entity profiling across IAM users, EC2 instances, and IP addresses.
  `aws-detective` `threat-hunting` `cloud-security` `guardduty` `behavior-graph`

- [performing-cloud-penetration-testing-with-pacu](../cybersecurity/performing-cloud-penetration-testing-with-pacu/) — Use when performing authorized AWS penetration testing using Pacu, the open-source AWS exploitation framework, to enumerate IAM configurations, discover privilege escalation paths, test credential harvesting, and validate security controls through systematic attack simulation. . Use when working with performing cloud penetration testing with pacu.
  `cloud-security` `aws` `pacu` `penetration-testing` `offensive-security`

- [performing-cloud-storage-forensic-acquisition](../cybersecurity/performing-cloud-storage-forensic-acquisition/) — Use when perform forensic acquisition and analysis of cloud storage services including Google Drive, OneDrive, Dropbox, and Box by collecting both API-based remote data and local sync client artifacts from endpoint devices. Use when performing forensic acquisition and analysis of cloud storage services including.
  `cloud-forensics` `google-drive` `onedrive` `dropbox` `box`

- [performing-container-escape-detection](../cybersecurity/performing-container-escape-detection/) — Use when detects container escape attempts by analyzing namespace configurations, privileged container checks, dangerous capability assignments, and host path mounts using the kubernetes Python client. Identifies CVE-2022-0492 style escapes via cgroup abuse. Use when auditing container security posture or investigating escape attempts.

  `performing` `container` `escape` `detection`

- [performing-container-image-hardening](../cybersecurity/performing-container-image-hardening/) — Use when this skill covers hardening container images by minimizing attack surface, removing unnecessary packages, implementing multi-stage builds, configuring non-root users, and applying CIS Docker Benchmark recommendations to produce secure production-ready images.
  `devsecops` `cicd` `container-hardening` `docker` `cis-benchmark`

- [performing-container-security-scanning-with-trivy](../cybersecurity/performing-container-security-scanning-with-trivy/) — Use when scan container images, filesystems, and Kubernetes manifests for vulnerabilities, misconfigurations, exposed secrets, and license compliance issues using Aqua Security Trivy with SBOM generation and CI/CD integration. Use when scaning container images, filesystems, and kubernetes manifests for vulnerabilities, misconfigurations,.
  `trivy` `container-security` `vulnerability-scanning` `sbom` `docker`

- [performing-content-security-policy-bypass](../cybersecurity/performing-content-security-policy-bypass/) — Use when analyze and bypass Content Security Policy implementations to achieve cross-site scripting by exploiting misconfigurations, JSONP endpoints, unsafe directives, and policy injection techniques. Use when analyzeing and bypass content security policy implementations to achieve cross-site.
  `csp-bypass` `content-security-policy` `xss` `script-injection` `nonce-bypass`

- [performing-credential-access-with-lazagne](../cybersecurity/performing-credential-access-with-lazagne/) — Use when extract stored credentials from compromised endpoints using the LaZagne post-exploitation tool to recover passwords from browsers, databases, system vaults, and applications during authorized red team operations. Use when working with performing credential access with lazagne.
  `red-team` `credential-access` `lazagne` `post-exploitation` `password-recovery`

- [performing-cryptographic-audit-of-application](../cybersecurity/performing-cryptographic-audit-of-application/) — Use when a cryptographic audit systematically reviews an application's use of cryptographic primitives, protocols, and key management to identify vulnerabilities such as weak algorithms, insecure modes, hardco. Use when working with performing cryptographic audit of application.
  `cryptography` `audit` `security-review` `compliance` `vulnerability-assessment`

- [performing-csrf-attack-simulation](../cybersecurity/performing-csrf-attack-simulation/) — Use when testing web applications for Cross-Site Request Forgery vulnerabilities by crafting forged requests that exploit authenticated user sessions during authorized security assessments. Use when working with performing csrf attack simulation.
  `penetration-testing` `csrf` `owasp` `web-security` `session-management`

- [performing-cve-prioritization-with-kev-catalog](../cybersecurity/performing-cve-prioritization-with-kev-catalog/) — Use when leverage the CISA Known Exploited Vulnerabilities catalog alongside EPSS and CVSS to prioritize CVE remediation based on real-world exploitation evidence. Use when working with performing cve prioritization with kev catalog.
  `cisa-kev` `cve` `vulnerability-prioritization` `epss` `bod-22-01`

- [performing-dark-web-monitoring-for-threats](../cybersecurity/performing-dark-web-monitoring-for-threats/) — Use when dark web monitoring involves systematically scanning Tor hidden services, underground forums, paste sites, and dark web marketplaces to identify threats targeting an organization, including leaked cre. Use when working with performing dark web monitoring for threats.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [performing-deception-technology-deployment](../cybersecurity/performing-deception-technology-deployment/) — Use when deploys deception technology including honeypots, honeytokens, and decoy systems to detect attackers who have bypassed perimeter defenses, providing high-fidelity alerts with near-zero false positive rates. Use when SOC teams need early warning of lateral movement, credential abuse, or internal reconnaissance by deploying convincing traps across the network.

  `soc` `deception` `honeypot` `honeytoken` `canary`

- [performing-directory-traversal-testing](../cybersecurity/performing-directory-traversal-testing/) — Use when testing web applications for path traversal vulnerabilities that allow reading or writing arbitrary files on the server by manipulating file path parameters. Use when working with performing directory traversal testing.
  `penetration-testing` `directory-traversal` `path-traversal` `lfi` `owasp`

- [performing-disk-forensics-investigation](../cybersecurity/performing-disk-forensics-investigation/) — Use when conducts disk forensics investigations using forensic imaging, file system analysis, artifact recovery, and timeline reconstruction to support incident response cases. Utilizes tools such as FTK Imager, Autopsy, and The Sleuth Kit for evidence acquisition, deleted file recovery, and artifact examination. Activates for requests involving disk forensics, hard drive analysis, forensic imaging, file recovery, evidence acquisition, or digital forensic investigation.
'.
  `disk-forensics` `forensic-imaging` `evidence-acquisition` `file-recovery` `chain-of-custody`

- [performing-dmarc-policy-enforcement-rollout](../cybersecurity/performing-dmarc-policy-enforcement-rollout/) — Use when execute a phased DMARC rollout from p=none monitoring through p=quarantine to p=reject enforcement, ensuring all legitimate email sources are authenticated before blocking unauthorized senders. Use when working with performing dmarc policy enforcement rollout.
  `dmarc` `spf` `dkim` `email-authentication` `anti-spoofing`

- [performing-dns-enumeration-and-zone-transfer](../cybersecurity/performing-dns-enumeration-and-zone-transfer/) — Use when enumerates DNS records, attempts zone transfers, brute-forces subdomains, and maps DNS infrastructure during authorized reconnaissance to identify attack surface, misconfigurations, and information disclosure in target domains. . Use when working with performing dns enumeration and zone transfer.
  `network-security` `dns` `enumeration` `zone-transfer` `reconnaissance`

- [performing-dns-tunneling-detection](../cybersecurity/performing-dns-tunneling-detection/) — Use when detects DNS tunneling by computing Shannon entropy of DNS query names, analyzing query length distributions, inspecting TXT record payloads, and identifying high subdomain cardinality. Uses scapy for packet capture analysis and statistical methods to distinguish legitimate DNS from covert channels. Use when hunting for data exfiltration.

  `performing` `dns` `tunneling` `detection`

- [performing-docker-bench-security-assessment](../cybersecurity/performing-docker-bench-security-assessment/) — Use when docker Bench for Security is an open-source script that checks dozens of common best practices around deploying Docker containers in production. Based on the CIS Docker Benchmark, it audits host confi. Use when working with performing docker bench security assessment.
  `containers` `docker` `security` `CIS-benchmark` `assessment`

- [performing-dynamic-analysis-of-android-app](../cybersecurity/performing-dynamic-analysis-of-android-app/) — Use when performs runtime dynamic analysis of Android applications using Frida, Objection, and Android Debug Bridge to observe application behavior during execution, intercept function calls, modify runtime values, and identify vulnerabilities that static analysis misses. Use when testing Android apps for runtime security flaws, hooking sensitive methods, bypassing client-side protections, or analyzing obfuscated applications.
  `mobile-security` `android` `frida` `dynamic-analysis` `owasp-mobile`

- [performing-dynamic-analysis-with-any-run](../cybersecurity/performing-dynamic-analysis-with-any-run/) — Use when performs interactive dynamic malware analysis using the ANY.RUN cloud sandbox to observe real-time execution behavior, interact with malware prompts, and capture process trees, network traffic, and system changes. Activates for requests involving interactive sandbox analysis, cloud-based malware detonation, real-time behavioral observation, or ANY.RUN usage. . Use when working with performing dynamic analysis with any run.
  `malware` `dynamic-analysis` `sandbox` `ANY.RUN` `interactive-analysis`

- [performing-endpoint-forensics-investigation](../cybersecurity/performing-endpoint-forensics-investigation/) — Use when performs digital forensics investigation on compromised endpoints including memory acquisition, disk imaging, artifact analysis, and timeline reconstruction. Use when investigating security incidents, collecting evidence for legal proceedings, or analyzing endpoint compromise scope. Activates for requests involving endpoint forensics, memory analysis, disk forensics, or incident investigation.

  `endpoint` `forensics` `memory-analysis` `disk-imaging` `incident-investigation`

- [performing-endpoint-vulnerability-remediation](../cybersecurity/performing-endpoint-vulnerability-remediation/) — Use when performs vulnerability remediation on endpoints by prioritizing CVEs based on risk scoring, deploying patches, applying configuration changes, and validating fixes. Use when remediating findings from vulnerability scans, responding to critical CVE advisories, or maintaining endpoint compliance with patch management SLAs. Activates for requests involving vulnerability remediation, CVE patching, endpoint vulnerability management, or security fix deployment.

  `endpoint` `vulnerability-management` `patching` `CVE` `remediation`

- [performing-entitlement-review-with-sailpoint-iiq](../cybersecurity/performing-entitlement-review-with-sailpoint-iiq/) — Use when performing entitlement review and access certification campaigns using SailPoint IdentityIQ including manager certifications, targeted entitlement reviews, role-based access validation, SOD violation remediation, and automated revocation workflows. Activates for requests involving access reviews, entitlement certifications, SailPoint IIQ governance, or periodic user access recertification.
  `SailPoint` `IdentityIQ` `access-review` `entitlement-certification` `IGA`

- [performing-external-network-penetration-test](../cybersecurity/performing-external-network-penetration-test/) — Use when conduct a comprehensive external network penetration test to identify vulnerabilities in internet-facing infrastructure using PTES methodology, reconnaissance, scanning, exploitation, and reporting. Use when conducting a comprehensive external network penetration test to identify vulnerabilities.
  `external-pentest` `network-security` `PTES` `OSSTMM` `Nmap`

- [performing-false-positive-reduction-in-siem](../cybersecurity/performing-false-positive-reduction-in-siem/) — Use when perform systematic SIEM false positive reduction through rule tuning, threshold adjustment, correlation refinement, and threat intelligence enrichment to combat alert fatigue. Use when performing systematic siem false positive reduction through rule tuning, threshold.
  `siem` `false-positive` `alert-tuning` `detection-engineering` `alert-fatigue`

- [performing-file-carving-with-foremost](../cybersecurity/performing-file-carving-with-foremost/) — Use when recover files from disk images and unallocated space using Foremost's header-footer signature carving to extract evidence regardless of file system state. Use when working with performing file carving with foremost.
  `forensics` `file-carving` `foremost` `data-recovery` `evidence-recovery`

- [performing-firmware-extraction-with-binwalk](../cybersecurity/performing-firmware-extraction-with-binwalk/) — Use when performing firmware image extraction and analysis using binwalk to identify embedded filesystems, compressed archives, bootloaders, kernel images, and cryptographic material. Covers entropy analysis for detecting encrypted or compressed regions, recursive extraction of nested archives, SquashFS/CramFS/JFFS2 filesystem mounting, and string analysis for credential and configuration discovery.
  `firmware` `binwalk` `extraction` `entropy` `IoT-security`

- [performing-firmware-malware-analysis](../cybersecurity/performing-firmware-malware-analysis/) — Use when analyzing firmware images for embedded malware, backdoors, and unauthorized modifications targeting routers, IoT devices, UEFI/BIOS, and embedded systems. Covers firmware extraction, filesystem analysis, binary reverse engineering, and bootkit detection. Activates for requests involving firmware security analysis, IoT malware investigation, UEFI rootkit detection, or embedded device compromise assessment.
  `malware` `firmware` `IoT` `UEFI` `embedded-security`

- [performing-fuzzing-with-aflplusplus](../cybersecurity/performing-fuzzing-with-aflplusplus/) — Use when performing coverage-guided fuzzing of compiled binaries using AFL++ (American Fuzzy Lop Plus Plus) to discover memory corruption, crashes, and security vulnerabilities. The tester instruments target binaries with afl-cc/afl-clang-fast, manages input corpora with afl-cmin and afl-tmin, runs parallel fuzzing campaigns with afl-fuzz, and triages crashes using CASR or GDB scripts.
  `fuzzing` `aflplusplus` `coverage-guided` `crash-triage` `binary-analysis`

- [performing-gcp-penetration-testing-with-gcpbucketbrute](../cybersecurity/performing-gcp-penetration-testing-with-gcpbucketbrute/) — Use when perform GCP security testing using GCPBucketBrute for storage bucket enumeration, gcloud IAM privilege escalation path analysis, and service account permission auditing. Use when performing gcp security testing using gcpbucketbrute for storage bucket enumeration,.
  `gcp` `cloud-pentesting` `bucket-enumeration` `iam-audit` `privilege-escalation`

- [performing-gcp-security-assessment-with-forseti](../cybersecurity/performing-gcp-security-assessment-with-forseti/) — Use when performing comprehensive security assessments of Google Cloud Platform environments using Forseti Security, Security Command Center, and gcloud CLI to audit IAM policies, firewall rules, storage permissions, and compliance against CIS GCP Foundations Benchmark. . Use when working with performing gcp security assessment with forseti.
  `cloud-security` `gcp` `forseti` `security-command-center` `iam-audit`

- [performing-graphql-depth-limit-attack](../cybersecurity/performing-graphql-depth-limit-attack/) — Use when execute and test GraphQL depth limit attacks using deeply nested recursive queries to identify denial-of-service vulnerabilities in GraphQL APIs. Use when working with performing graphql depth limit attack.
  `graphql` `depth-limit` `denial-of-service` `nested-queries` `api-security`

- [performing-graphql-introspection-attack](../cybersecurity/performing-graphql-introspection-attack/) — Use when performs GraphQL introspection attacks to extract the full API schema including types, queries, mutations, subscriptions, and field definitions from GraphQL endpoints. The tester uses introspection queries to map the attack surface, identifies sensitive fields and mutations, tests for query depth and complexity limits, and exploits GraphQL-specific vulnerabilities including batching attacks, alias-based brute force, and nested query DoS.
  `api-security` `graphql` `introspection` `schema-extraction` `query-abuse`

- [performing-graphql-security-assessment](../cybersecurity/performing-graphql-security-assessment/) — Use when assessing GraphQL API endpoints for introspection leaks, injection attacks, authorization flaws, and denial-of-service vulnerabilities during authorized security tests. Use when working with performing graphql security assessment.
  `penetration-testing` `graphql` `api-security` `owasp` `web-security`

- [performing-hardware-security-module-integration](../cybersecurity/performing-hardware-security-module-integration/) — Use when integrate Hardware Security Modules (HSMs) using PKCS#11 interface for cryptographic key management, signing operations, and secure key storage with python-pkcs11, AWS CloudHSM, and YubiHSM2. Use when integrateing hardware security modules (hsms) using pkcs#11 interface for cryptographic.
  `HSM` `PKCS11` `CloudHSM` `YubiHSM2` `key-management`

- [performing-hash-cracking-with-hashcat](../cybersecurity/performing-hash-cracking-with-hashcat/) — Use when hash cracking is an essential skill for penetration testers and security auditors to evaluate password strength. Hashcat is the world's fastest password recovery tool, supporting over 300 hash types w. Use when working with performing hash cracking with hashcat.
  `cryptography` `hash-cracking` `password-security` `hashcat` `penetration-testing`

- [performing-http-parameter-pollution-attack](../cybersecurity/performing-http-parameter-pollution-attack/) — Use when execute HTTP Parameter Pollution attacks to bypass input validation, WAF rules, and security controls by injecting duplicate parameters that are processed differently by front-end and back-end systems. Use when working with performing http parameter pollution attack.
  `http-parameter-pollution` `hpp` `waf-bypass` `input-validation` `web-security`

- [performing-ics-asset-discovery-with-claroty](../cybersecurity/performing-ics-asset-discovery-with-claroty/) — Use when perform comprehensive ICS/OT asset discovery using Claroty xDome platform, leveraging passive monitoring, Claroty Edge active queries, and integration ecosystem to gain full visibility into industrial control system assets including PLCs, RTUs, HMIs, and network infrastructure across Purdue Model levels. . Use when working with performing ics asset discovery with claroty.
  `ot-security` `ics` `asset-discovery` `claroty` `xdome`

- [performing-indicator-lifecycle-management](../cybersecurity/performing-indicator-lifecycle-management/) — Use when indicator lifecycle management tracks IOCs from initial discovery through validation, enrichment, deployment, monitoring, and eventual retirement. This skill covers implementing systematic processes f
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [performing-initial-access-with-evilginx3](../cybersecurity/performing-initial-access-with-evilginx3/) — Use when perform authorized initial access using EvilGinx3 adversary-in-the-middle phishing framework to capture session tokens and bypass multi-factor authentication during red team engagements. Use when performing authorized initial access using evilginx3 adversary-in-the-middle phishing framework to.
  `red-team` `initial-access` `phishing` `evilginx` `mfa-bypass`

- [performing-insider-threat-investigation](../cybersecurity/performing-insider-threat-investigation/) — Use when investigates insider threat incidents involving employees, contractors, or trusted partners who misuse authorized access to steal data, sabotage systems, or violate security policies. Combines digital forensics, user behavior analytics, and HR/legal coordination to build an evidence-based case. Activates for requests involving insider threat investigation, employee data theft, privilege misuse, user behavior anomaly, or internal threat detection.
'.
  `insider-threat` `user-behavior-analytics` `data-exfiltration` `privilege-misuse` `DFIR`

- [performing-ioc-enrichment-automation](../cybersecurity/performing-ioc-enrichment-automation/) — Use when automates Indicator of Compromise (IOC) enrichment by orchestrating lookups across VirusTotal, AbuseIPDB, Shodan, MISP, and other intelligence sources to provide contextual scoring and disposition recommendations. Use when SOC analysts need rapid multi-source enrichment of IPs, domains, URLs, and file hashes during alert triage or incident investigation.

  `soc` `ioc` `enrichment` `automation` `virustotal`

- [performing-ios-app-security-assessment](../cybersecurity/performing-ios-app-security-assessment/) — Use when performs comprehensive iOS application security assessments using Frida for dynamic instrumentation, Objection for runtime exploration, SSL pinning bypass for traffic interception, keychain extraction for credential analysis, and IPA static analysis for binary-level review. Use when conducting authorized iOS penetration tests, evaluating mobile app security posture against OWASP MASTG, or assessing iOS app data protection and transport security controls.
  `mobile-security` `ios` `frida` `objection` `ssl-pinning`

- [performing-iot-security-assessment](../cybersecurity/performing-iot-security-assessment/) — Use when performs comprehensive security assessments of IoT devices and their ecosystems by testing hardware interfaces, firmware, network communications, cloud APIs, and companion mobile applications. The tester uses firmware extraction and analysis, hardware debugging via UART and JTAG, network protocol analysis, and runtime exploitation to identify vulnerabilities across all layers of the IoT stack. Use when working with performing iot security assessment.
  `IoT-security` `firmware-analysis` `embedded-systems` `hardware-hacking` `UART-JTAG`

- [performing-ip-reputation-analysis-with-shodan](../cybersecurity/performing-ip-reputation-analysis-with-shodan/) — Use when analyze IP address reputation using the Shodan API to identify open ports, running services, known vulnerabilities, and hosting context for threat intelligence enrichment and incident triage. Use when analyzeing ip address reputation using the shodan api to identify.
  `shodan` `ip-reputation` `enrichment` `threat-intelligence` `reconnaissance`

- [performing-jwt-none-algorithm-attack](../cybersecurity/performing-jwt-none-algorithm-attack/) — Use when execute and test the JWT none algorithm attack to bypass signature verification by manipulating the alg header field in JSON Web Tokens. Use when working with performing jwt none algorithm attack.
  `jwt` `none-algorithm` `authentication-bypass` `token-manipulation` `signature-bypass`

- [performing-kerberoasting-attack](../cybersecurity/performing-kerberoasting-attack/) — Use when kerberoasting is a post-exploitation technique that targets service accounts in Active Directory by requesting Kerberos TGS (Ticket Granting Service) tickets for accounts with Service Principal Names. Use when working with performing kerberoasting attack.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [performing-kubernetes-cis-benchmark-with-kube-bench](../cybersecurity/performing-kubernetes-cis-benchmark-with-kube-bench/) — Use when auditing Kubernetes cluster security posture against CIS benchmarks using kube-bench with automated checks for control plane, worker nodes, and RBAC.
  `kube-bench` `cis-benchmark` `kubernetes` `compliance` `hardening`

- [performing-kubernetes-etcd-security-assessment](../cybersecurity/performing-kubernetes-etcd-security-assessment/) — Use when assess the security posture of Kubernetes etcd clusters by evaluating encryption at rest, TLS configuration, access controls, backup encryption, and network isolation. Use when working with performing kubernetes etcd security assessment.
  `kubernetes` `etcd` `encryption` `tls` `security-assessment`

- [performing-kubernetes-penetration-testing](../cybersecurity/performing-kubernetes-penetration-testing/) — Use when kubernetes penetration testing systematically evaluates cluster security by simulating attacker techniques against the API server, kubelet, etcd, pods, RBAC, network policies, and secrets. Using tools. Use when working with performing kubernetes penetration testing.
  `containers` `kubernetes` `security` `penetration-testing` `offensive-security`

- [performing-lateral-movement-detection](../cybersecurity/performing-lateral-movement-detection/) — Use when detects lateral movement techniques including Pass-the-Hash, PsExec, WMI execution, RDP pivoting, and SMB-based spreading using SIEM correlation of Windows event logs, network flow data, and endpoint telemetry mapped to MITRE ATT&CK Lateral Movement (TA0008) techniques. . Use when working with performing lateral movement detection.
  `soc` `lateral-movement` `mitre-attack` `pass-the-hash` `psexec`

- [performing-lateral-movement-with-wmiexec](../cybersecurity/performing-lateral-movement-with-wmiexec/) — Use when perform lateral movement across Windows networks using WMI-based remote execution techniques including Impacket wmiexec.py, CrackMapExec, and native WMI commands for stealthy post-exploitation during red team engagements. Use when performing lateral movement across windows networks using wmi-based remote execution.
  `red-team` `lateral-movement` `wmiexec` `wmi` `post-exploitation`

- [performing-linux-log-forensics-investigation](../cybersecurity/performing-linux-log-forensics-investigation/) — Use when perform forensic investigation of Linux system logs including syslog, auth.log, systemd journal, kern.log, and application logs to reconstruct user activity, detect unauthorized access, and establish event timelines on compromised Linux systems. Use when performing forensic investigation of linux system logs including syslog, auth.log,.
  `linux-forensics` `syslog` `auth-log` `systemd-journal` `journalctl`

- [performing-log-analysis-for-forensic-investigation](../cybersecurity/performing-log-analysis-for-forensic-investigation/) — Use when collect, parse, and correlate system, application, and security logs to reconstruct events and establish timelines during forensic investigations. Use when working with performing log analysis for forensic investigation.
  `forensics` `log-analysis` `siem` `event-correlation` `timeline-analysis`

- [performing-log-source-onboarding-in-siem](../cybersecurity/performing-log-source-onboarding-in-siem/) — Use when perform structured log source onboarding into SIEM platforms by configuring collectors, parsers, normalization, and validation for complete security visibility. Use when performing structured log source onboarding into siem platforms by configuring.
  `siem` `log-onboarding` `log-management` `data-ingestion` `parsing`

- [performing-malware-hash-enrichment-with-virustotal](../cybersecurity/performing-malware-hash-enrichment-with-virustotal/) — Use when enrich malware file hashes using the VirusTotal API to retrieve detection rates, behavioral analysis, YARA matches, and contextual threat intelligence for incident triage and IOC validation. Use when working with performing malware hash enrichment with virustotal.
  `virustotal` `malware-analysis` `hash-enrichment` `ioc` `threat-intelligence`

- [performing-malware-ioc-extraction](../cybersecurity/performing-malware-ioc-extraction/) — Use when malware IOC extraction is the process of analyzing malicious software to identify actionable indicators of compromise including file hashes, network indicators (C2 domains, IP addresses, URLs), regist. Use when working with performing malware ioc extraction.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [performing-malware-persistence-investigation](../cybersecurity/performing-malware-persistence-investigation/) — Use when systematically investigate all persistence mechanisms on Windows and Linux systems to identify how malware survives reboots and maintains access. Use when working with performing malware persistence investigation.
  `forensics` `malware-persistence` `autoruns` `registry` `scheduled-tasks`

- [performing-malware-triage-with-yara](../cybersecurity/performing-malware-triage-with-yara/) — Use when performing rapid malware triage and classification using YARA rules to match file patterns, strings, byte sequences, and structural characteristics against known malware families and suspicious indicators. Covers rule writing, scanning, and integration with analysis pipelines. Activates for requests involving YARA rule creation, malware classification, pattern matching, sample triage, or signature-based detection.
  `malware` `YARA` `triage` `classification` `pattern-matching`

- [performing-memory-forensics-with-volatility3](../cybersecurity/_deprecated/performing-memory-forensics-with-volatility3/) — Use when analyze volatile memory dumps using Volatility 3 to extract running processes, network connections, loaded modules, and evidence of malicious activity. Use when analyzeing volatile memory dumps using volatility 3 to extract running.
  `forensics` `memory-forensics` `volatility` `ram-analysis` `malware-detection`

- [performing-memory-forensics-with-volatility3-plugins](../cybersecurity/performing-memory-forensics-with-volatility3-plugins/) — Use when analyze memory dumps using Volatility3 plugins to detect injected code, rootkits, credential theft, and malware artifacts in Windows, Linux, and macOS memory images. Use when analyzeing memory dumps using volatility3 plugins to detect injected code,.
  `memory-forensics` `volatility3` `malware-analysis` `incident-response` `process-injection`

- [performing-mobile-app-certificate-pinning-bypass](../cybersecurity/performing-mobile-app-certificate-pinning-bypass/) — Use when bypasses SSL/TLS certificate pinning implementations in Android and iOS applications to enable traffic interception during authorized security assessments. Covers OkHttp, TrustManager, NSURLSession, and third-party pinning library bypass techniques using Frida, Objection, and custom scripts. Activates for requests involving certificate pinning bypass, SSL pinning defeat, mobile TLS interception, or proxy-resistant app testing.
  `mobile-security` `android` `ios` `certificate-pinning` `frida`

- [performing-mobile-device-forensics-with-cellebrite](../cybersecurity/performing-mobile-device-forensics-with-cellebrite/) — Use when acquire and analyze mobile device data using Cellebrite UFED and open-source tools to extract communications, location data, and application artifacts. Use when working with performing mobile device forensics with cellebrite.
  `forensics` `mobile-forensics` `cellebrite` `smartphone-analysis` `ios-forensics`

- [performing-network-forensics-with-wireshark](../cybersecurity/performing-network-forensics-with-wireshark/) — Use when capture and analyze network traffic using Wireshark and tshark to reconstruct network events, extract artifacts, and identify malicious communications. Use when working with performing network forensics with wireshark.
  `forensics` `network-forensics` `wireshark` `pcap` `packet-analysis`

- [performing-network-packet-capture-analysis](../cybersecurity/performing-network-packet-capture-analysis/) — Use when perform forensic analysis of network packet captures (PCAP/PCAPNG) using Wireshark, tshark, and tcpdump to reconstruct network communications, extract transferred files, identify malicious traffic, and establish evidence of data exfiltration or command-and-control activity. Use when performing forensic analysis of network packet captures (pcap/pcapng) using wireshark,.
  `pcap` `wireshark` `tshark` `tcpdump` `network-forensics`

- [performing-network-traffic-analysis-with-tshark](../cybersecurity/performing-network-traffic-analysis-with-tshark/) — Use when automating network traffic analysis using tshark and pyshark for protocol statistics, suspicious flow detection, DNS anomaly identification, and IOC extraction from PCAP files
  `tshark` `pyshark` `pcap` `packet-analysis` `network-forensics`

- [performing-network-traffic-analysis-with-zeek](../cybersecurity/performing-network-traffic-analysis-with-zeek/) — Use when deploy Zeek network security monitor to capture, parse, and analyze network traffic metadata for threat detection, anomaly identification, and forensic investigation. Use when deploying zeek network security monitor to capture, parse, and analyze.
  `zeek` `network-monitoring` `traffic-analysis` `ids` `nids`

- [performing-nist-csf-maturity-assessment](../cybersecurity/performing-nist-csf-maturity-assessment/) — Use when assessing organizational cybersecurity maturity against NIST CSF framework. Evaluate identify, protect, detect, respond, and recover functions with actionable gap analysis. The NIST Cybersecurity Framework (CSF) 2.0, released in February 2024, provides a comprehensive taxonomy for managing cybersecurity risk through six core Functions - Govern, Identify, Protect, Detect, Respond, and Recover.
  `compliance` `governance` `nist` `csf` `maturity-assessment`

- [performing-oauth-scope-minimization-review](../cybersecurity/performing-oauth-scope-minimization-review/) — Use when performs OAuth 2.0 scope minimization review to identify over-permissioned third-party application integrations, excessive API scopes, unused token grants, and risky OAuth consent patterns across identity providers and SaaS platforms. Activates for requests involving OAuth scope audit, API permission review, third-party app risk assessment, or consent grant minimization. . Use when working with performing oauth scope minimization review.
  `OAuth` `scope-minimization` `API-security` `consent-review` `third-party-risk`

- [performing-oil-gas-cybersecurity-assessment](../cybersecurity/performing-oil-gas-cybersecurity-assessment/) — Use when this skill covers conducting cybersecurity assessments specific to oil and gas facilities including upstream (exploration/production), midstream (pipeline/transport), and downstream (refining/distribution) operations. It addresses SCADA systems controlling pipeline operations, DCS for refinery process control, safety instrumented systems for hazardous processes, remote terminal units at unmanned wellhead sites, and compliance with API 1164, TSA Pipeline Security Directives, IEC 62443...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [performing-open-source-intelligence-gathering](../cybersecurity/performing-open-source-intelligence-gathering/) — Use when open Source Intelligence (OSINT) gathering is the first active phase of a red team engagement, where operators collect publicly available information about the target organization to identify attack s. Use when working with performing open source intelligence gathering.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [performing-osint-with-spiderfoot](../cybersecurity/performing-osint-with-spiderfoot/) — Use when automating OSINT collection using SpiderFoot REST API and CLI for target profiling, module-based reconnaissance, and structured result analysis across 200+ data sources
  `osint` `spiderfoot` `reconnaissance` `threat-intelligence` `attack-surface`

- [performing-ot-network-security-assessment](../cybersecurity/performing-ot-network-security-assessment/) — Use when this skill covers conducting comprehensive security assessments of Operational Technology (OT) networks including SCADA systems, DCS architectures, and industrial control system communication paths. It addresses the Purdue Reference Model layers, identifies IT/OT convergence risks, evaluates firewall rules between zones, and maps industrial protocol traffic (Modbus, DNP3, OPC UA, EtherNet/IP) to detect misconfigurations, unauthorized connections, and attack surfaces in critical infra...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [performing-ot-vulnerability-assessment-with-claroty](../cybersecurity/performing-ot-vulnerability-assessment-with-claroty/) — Use when this skill covers performing vulnerability assessments in OT environments using the Claroty xDome platform for comprehensive asset discovery, risk scoring, vulnerability correlation, and remediation prioritization. It addresses passive vulnerability identification through traffic analysis, active safe querying of OT devices, integration with CVE databases and ICS-CERT advisories, and risk-based prioritization that accounts for operational impact and compensating controls.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [performing-ot-vulnerability-scanning-safely](../cybersecurity/performing-ot-vulnerability-scanning-safely/) — Use when perform vulnerability scanning in OT/ICS environments safely using passive monitoring, native protocol queries, and carefully controlled active scanning with Tenable OT Security to identify vulnerabilities without disrupting industrial processes or crashing legacy controllers. . Use when working with performing ot vulnerability scanning safely.
  `ot-security` `ics` `vulnerability-scanning` `tenable` `nessus`

- [performing-packet-injection-attack](../cybersecurity/performing-packet-injection-attack/) — Use when crafts and injects custom network packets using Scapy, hping3, and Nemesis during authorized security assessments to test firewall rules, IDS detection, protocol handling, and network stack resilience against malformed and spoofed traffic. . Use when working with performing packet injection attack.
  `network-security` `packet-injection` `scapy` `hping3` `protocol-testing`

- [performing-paste-site-monitoring-for-credentials](../cybersecurity/performing-paste-site-monitoring-for-credentials/) — Use when monitoring paste sites like Pastebin and GitHub Gists for leaked credentials, API keys, and sensitive data dumps using automated scraping and keyword matching to detect breaches early.
  `paste-monitoring` `credential-leak` `pastebin` `data-breach` `threat-intelligence`

- [performing-phishing-simulation-with-gophish](../cybersecurity/performing-phishing-simulation-with-gophish/) — Use when goPhish is an open-source phishing simulation framework used by security teams to conduct authorized phishing awareness campaigns. It provides campaign management, email template creation, landing pag. Use when working with performing phishing simulation with gophish.
  `phishing` `email-security` `social-engineering` `dmarc` `awareness`

- [performing-physical-intrusion-assessment](../cybersecurity/performing-physical-intrusion-assessment/) — Use when conduct authorized physical penetration testing using tailgating, badge cloning, lock bypassing, and rogue device deployment to evaluate facility security controls. Use when conducting authorized physical penetration testing using tailgating, badge cloning, lock.
  `physical-security` `red-team` `tailgating` `badge-cloning` `lock-picking`

- [performing-plc-firmware-security-analysis](../cybersecurity/performing-plc-firmware-security-analysis/) — Use when this skill covers analyzing Programmable Logic Controller (PLC) firmware for security vulnerabilities including hardcoded credentials, insecure update mechanisms, backdoor functions, memory corruption flaws, and undocumented debug interfaces. It addresses firmware extraction from common PLC platforms (Siemens S7, Allen-Bradley, Schneider Modicon), static analysis of firmware images, dynamic analysis in emulated environments, and comparison against known-good baselines to detect tampe...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [performing-post-quantum-cryptography-migration](../cybersecurity/performing-post-quantum-cryptography-migration/) — Use when assesses organizational readiness for post-quantum cryptography migration per NIST FIPS 203/204/205 standards. Performs cryptographic inventory scanning to identify quantum-vulnerable algorithms (RSA, ECDH, ECDSA), evaluates hybrid TLS configurations with X25519MLKEM768, and validates CRYSTALS-Kyber (ML-KEM) and CRYSTALS-Dilithium (ML-DSA) readiness. Implements crypto-agility assessment using oqs-provider for OpenSSL. Use when working with performing post quantum cryptography migration.
  `post-quantum` `PQC` `CRYSTALS-Kyber` `ML-KEM` `ML-DSA`

- [performing-power-grid-cybersecurity-assessment](../cybersecurity/performing-power-grid-cybersecurity-assessment/) — Use when this skill covers conducting cybersecurity assessments of electric power grid infrastructure including generation facilities, transmission substations, distribution systems, and energy management system (EMS) control centers. It addresses NERC CIP compliance verification, substation automation security, IEC 61850 protocol analysis, synchrophasor (PMU) network security, and the unique threat landscape targeting power grid operations as demonstrated by Industroyer/CrashOverride and rel...
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [performing-privacy-impact-assessment](../cybersecurity/performing-privacy-impact-assessment/) — Use when automating the Privacy Impact Assessment (PIA) workflow including data flow mapping, privacy risk scoring matrices, GDPR Article 35 DPIA and CCPA/CPRA alignment checks, data inventory cataloging, and remediation tracking. Implements the NIST Privacy Framework PRAM methodology and ICO DPIA guidance for systematic identification and mitigation of privacy risks across processing activities.
  `privacy` `impact-assessment` `GDPR` `CCPA` `NIST`

- [performing-privilege-escalation-assessment](../cybersecurity/performing-privilege-escalation-assessment/) — Use when performs privilege escalation assessments on compromised Linux and Windows systems to identify paths from low-privilege access to root or SYSTEM-level control. The tester enumerates misconfigurations, vulnerable services, kernel exploits, SUID binaries, unquoted service paths, and credential stores to demonstrate the full impact of an initial compromise. Use when working with performing privilege escalation assessment.
  `privilege-escalation` `post-exploitation` `Linux-privesc` `Windows-privesc` `local-exploitation`

- [performing-privilege-escalation-on-linux](../cybersecurity/performing-privilege-escalation-on-linux/) — Use when linux privilege escalation involves elevating from a low-privilege user account to root access on a compromised system. Red teams exploit misconfigurations, vulnerable services, kernel exploits, and w. Use when working with performing privilege escalation on linux.
  `red-team` `adversary-simulation` `mitre-attack` `exploitation` `post-exploitation`

- [performing-privileged-account-access-review](../cybersecurity/performing-privileged-account-access-review/) — Use when conduct systematic reviews of privileged accounts to validate access rights, identify excessive permissions, and enforce least privilege across PAM infrastructure. Use when conducting systematic reviews of privileged accounts to validate access rights,.
  `pam` `access-review` `privileged-accounts` `least-privilege` `compliance`

- [performing-privileged-account-discovery](../cybersecurity/performing-privileged-account-discovery/) — Use when discover and inventory all privileged accounts across enterprise infrastructure including domain admins, local admins, service accounts, database admins, cloud IAM roles, and application admin account. Use when working with performing privileged account discovery.
  `iam` `identity` `access-control` `privileged-access` `discovery`

- [performing-purple-team-atomic-testing](../cybersecurity/performing-purple-team-atomic-testing/) — Use when executing Atomic Red Team tests mapped to MITRE ATT&CK techniques, performing coverage gap analysis across the ATT&CK matrix, and running detection validation loops to measure blue team visibility. Covers Invoke-AtomicRedTeam PowerShell execution, ATT&CK Navigator layer generation for heatmaps, Sigma rule correlation, and continuous atomic testing pipelines.
  `purple-team` `atomic-red-team` `mitre-attack` `detection-engineering` `adversary-emulation`

- [performing-purple-team-exercise](../cybersecurity/performing-purple-team-exercise/) — Use when performs purple team exercises by coordinating red team adversary emulation with blue team detection validation using MITRE ATT&CK-mapped attack scenarios, real-time detection testing, and collaborative gap remediation. Use when SOC teams need to validate detection capabilities, improve analyst skills, and close detection gaps through structured offensive-defensive collaboration.

  `soc` `purple-team` `red-team` `blue-team` `mitre-attack`

- [performing-ransomware-response](../cybersecurity/performing-ransomware-response/) — Use when executes a structured ransomware incident response from initial detection through containment, forensic analysis, decryption assessment, recovery, and post-incident hardening. Addresses ransom negotiation considerations, backup integrity verification, and regulatory notification requirements. Activates for requests involving ransomware response, ransomware recovery, crypto-ransomware, data encryption attack, ransom payment decision, or ransomware containment.
'.
  `ransomware` `encryption-recovery` `backup-restoration` `ransom-negotiation` `CISA-guidance`

- [performing-ransomware-tabletop-exercise](../cybersecurity/performing-ransomware-tabletop-exercise/) — Use when plans and facilitates tabletop exercises simulating ransomware incidents to test organizational readiness, decision-making, and communication procedures. Designs realistic scenarios based on current ransomware threat actors (LockBit, ALPHV/BlackCat, Cl0p), injects covering double extortion, backup destruction, and regulatory notification requirements. Evaluates participant responses against NIST CSF and CISA guidelines. Use when working with performing ransomware tabletop exercise.
  `ransomware` `incident-response` `tabletop-exercise` `defense` `preparedness`

- [performing-red-team-phishing-with-gophish](../cybersecurity/performing-red-team-phishing-with-gophish/) — Use when automating GoPhish phishing simulation campaigns using the Python gophish library. Creates email templates with tracking pixels, configures SMTP sending profiles, builds target groups from CSV, launches campaigns, and analyzes results including open rates, click rates, and credential submission statistics for security awareness assessment.
  `performing` `red` `team` `phishing`

- [performing-red-team-with-covenant](../cybersecurity/performing-red-team-with-covenant/) — Use when conduct red team operations using the Covenant C2 framework for authorized adversary simulation, including listener setup, grunt deployment, task execution, and lateral movement tracking. Use when conducting red team operations using the covenant c2 framework for.
  `red-team` `c2` `covenant` `adversary-simulation` `penetration-testing`

- [performing-s7comm-protocol-security-analysis](../cybersecurity/performing-s7comm-protocol-security-analysis/) — Use when perform security analysis of Siemens S7comm and S7CommPlus protocols used by SIMATIC S7 PLCs to identify vulnerabilities including replay attacks, integrity bypass, unauthorized CPU stop commands, and program download manipulation exploiting weaknesses in S7-300, S7-400, S7-1200, and S7-1500 controllers. . Use when working with performing s7comm protocol security analysis.
  `ot-security` `ics` `s7comm` `siemens` `plc-security`

- [performing-sca-dependency-scanning-with-snyk](../cybersecurity/performing-sca-dependency-scanning-with-snyk/) — Use when this skill covers implementing Software Composition Analysis (SCA) using Snyk to detect vulnerable open-source dependencies in CI/CD pipelines. It addresses scanning package manifests and lockfiles, automated fix pull request generation, license compliance checking, continuous monitoring of deployed applications, and integration with GitHub, GitLab, and Jenkins pipelines.
  `devsecops` `cicd` `sca` `snyk` `dependency-scanning`

- [performing-scada-hmi-security-assessment](../cybersecurity/performing-scada-hmi-security-assessment/) — Use when perform security assessments of SCADA Human-Machine Interface (HMI) systems to identify vulnerabilities in web-based HMIs, thin-client configurations, authentication mechanisms, and communication channels between HMI and PLCs, aligned with IEC 62443 and NIST SP 800-82 guidelines. . Use when working with performing scada hmi security assessment.
  `ot-security` `ics` `scada` `hmi` `security-assessment`

- [performing-second-order-sql-injection](../cybersecurity/performing-second-order-sql-injection/) — Use when detect and exploit second-order SQL injection vulnerabilities where malicious input is stored in a database and later executed in an unsafe SQL query during a different application operation. Use when detecting and exploit second-order sql injection vulnerabilities where malicious input.
  `second-order-sqli` `stored-sql-injection` `sql-injection` `database-security` `web-security`

- [performing-security-headers-audit](../cybersecurity/performing-security-headers-audit/) — Use when auditing HTTP security headers including CSP, HSTS, X-Frame-Options, and cookie attributes to identify missing or misconfigured browser-level protections. Use when working with performing security headers audit.
  `penetration-testing` `security-headers` `csp` `hsts` `owasp`

- [performing-serverless-function-security-review](../cybersecurity/performing-serverless-function-security-review/) — Use when performing security reviews of serverless functions across AWS Lambda, Azure Functions, and GCP Cloud Functions to identify overly permissive execution roles, insecure environment variables, injection vulnerabilities, and missing runtime protections. . Use when working with performing serverless function security review.
  `cloud-security` `serverless` `lambda` `azure-functions` `cloud-functions`

- [performing-service-account-audit](../cybersecurity/performing-service-account-audit/) — Use when auditing service accounts across enterprise infrastructure to identify orphaned, over-privileged, and non-compliant accounts. This skill covers discovery of service accounts in Active Directory, cloud pl
  `iam` `identity` `access-control` `service-accounts` `audit`

- [performing-service-account-credential-rotation](../cybersecurity/performing-service-account-credential-rotation/) — Use when automating credential rotation for service accounts across Active Directory, cloud platforms, and application databases to eliminate stale secrets and reduce compromise risk.
  `service-accounts` `credential-rotation` `secrets-management` `pam` `automation`

- [performing-soap-web-service-security-testing](../cybersecurity/performing-soap-web-service-security-testing/) — Use when perform security testing of SOAP web services by analyzing WSDL definitions and testing for XML injection, XXE, WS-Security bypass, and SOAPAction spoofing. Use when performing security testing of soap web services by analyzing wsdl.
  `soap` `web-services` `wsdl` `xml-injection` `xxe`

- [performing-soc-tabletop-exercise](../cybersecurity/performing-soc-tabletop-exercise/) — Use when performs tabletop exercises for SOC teams simulating security incidents through discussion-based scenarios to test incident response procedures, communication workflows, and decision-making under pressure without impacting production systems. Use when organizations need to validate IR playbooks, train analysts, or meet compliance requirements for incident response testing.

  `soc` `tabletop` `exercise` `incident-response` `training`

- [performing-soc2-type2-audit-preparation](../cybersecurity/performing-soc2-type2-audit-preparation/) — Use when automating SOC 2 Type II audit preparation including gap assessment against AICPA Trust Services Criteria (CC1-CC9), evidence collection from cloud providers and identity systems, control testing validation, remediation tracking, and continuous compliance monitoring. Covers all five TSC categories (Security, Availability, Processing Integrity, Confidentiality, Privacy) with automated evidence gathering from AWS, Azure, GCP, Okta, GitHub, and Jira.
  `performing` `soc2` `type2` `audit` `preparation`

- [performing-sqlite-database-forensics](../cybersecurity/performing-sqlite-database-forensics/) — Use when perform forensic analysis of SQLite databases to recover deleted records from freelists and WAL files, decode encoded timestamps, and extract evidence from browser history, messaging apps, and mobile device databases. Use when performing forensic analysis of sqlite databases to recover deleted records.
  `sqlite` `database-forensics` `freelist` `wal` `write-ahead-log`

- [performing-ssl-certificate-lifecycle-management](../cybersecurity/performing-ssl-certificate-lifecycle-management/) — Use when sSL/TLS certificate lifecycle management encompasses the full process of requesting, issuing, deploying, monitoring, renewing, and revoking X.509 certificates. Poor certificate management is a leading. Use when working with performing ssl certificate lifecycle management.
  `cryptography` `ssl` `certificates` `pki` `tls`

- [performing-ssl-stripping-attack](../cybersecurity/performing-ssl-stripping-attack/) — Use when simulates SSL stripping attacks using sslstrip, Bettercap, and mitmproxy in authorized environments to test HSTS enforcement, certificate validation, and HTTPS upgrade mechanisms that protect users from downgrade attacks on encrypted connections. . Use when working with performing ssl stripping attack.
  `network-security` `ssl-stripping` `https` `hsts` `tls-security`

- [performing-ssl-tls-inspection-configuration](../cybersecurity/performing-ssl-tls-inspection-configuration/) — Use when configure SSL/TLS inspection on network security devices to decrypt, inspect, and re-encrypt HTTPS traffic for threat detection while managing certificates, exemptions, and privacy compliance. Use when configureing ssl/tls inspection on network security devices to decrypt, inspect,.
  `ssl-inspection` `tls-decryption` `https-inspection` `certificate-management` `proxy`

- [performing-ssl-tls-security-assessment](../cybersecurity/performing-ssl-tls-security-assessment/) — Use when assess SSL/TLS server configurations using the sslyze Python library to evaluate cipher suites, certificate chains, protocol versions, HSTS headers, and known vulnerabilities like Heartbleed and ROBOT. Use when working with performing ssl tls security assessment.
  `network-security` `ssl` `tls` `sslyze` `certificate`

- [performing-ssrf-vulnerability-exploitation](../cybersecurity/performing-ssrf-vulnerability-exploitation/) — Use when test for Server-Side Request Forgery vulnerabilities by probing cloud metadata endpoints, internal network services, and protocol handlers through user-controllable URL parameters. Tests AWS/GCP/Azure metadata APIs (169.254.169.254), internal port scanning via HTTP, URL scheme bypass techniques, and DNS rebinding detection. Use when testing for server-side request forgery vulnerabilities by probing cloud metadata.
  `performing` `ssrf` `vulnerability` `exploitation`

- [performing-static-malware-analysis-with-pe-studio](../cybersecurity/performing-static-malware-analysis-with-pe-studio/) — Use when performs static analysis of Windows PE (Portable Executable) malware samples using PEStudio to examine file headers, imports, strings, resources, and indicators without executing the binary. Identifies suspicious characteristics including packing, anti-analysis techniques, and malicious imports. Activates for requests involving static malware analysis, PE file inspection, Windows executable analysis, or pre-execution malware triage.
'.
  `malware` `static-analysis` `PE-analysis` `PEStudio` `reverse-engineering`

- [performing-steganography-detection](../cybersecurity/performing-steganography-detection/) — Use when detect and extract hidden data embedded in images, audio, and other media files using steganalysis tools to uncover covert communication channels. Use when detecting and extract hidden data embedded in images, audio, and.
  `forensics` `steganography` `steganalysis` `hidden-data` `covert-channels`

- [performing-subdomain-enumeration-with-subfinder](../cybersecurity/performing-subdomain-enumeration-with-subfinder/) — Use when enumerate subdomains of target domains using ProjectDiscovery's Subfinder passive reconnaissance tool to map the attack surface during security assessments. Use when working with performing subdomain enumeration with subfinder.
  `subdomain-enumeration` `reconnaissance` `bug-bounty` `attack-surface` `subfinder`

- [performing-supply-chain-attack-simulation](../cybersecurity/performing-supply-chain-attack-simulation/) — Use when simulate and detect software supply chain attacks including typosquatting detection via Levenshtein distance, dependency confusion testing against private registries, package hash verification with pip, and known vulnerability scanning with pip-audit. Use when working with performing supply chain attack simulation.
  `supply-chain` `typosquatting` `dependency-confusion` `package-verification` `pip-audit`

- [performing-thick-client-application-penetration-test](../cybersecurity/performing-thick-client-application-penetration-test/) — Use when conduct a thick client application penetration test to identify insecure local storage, hardcoded credentials, DLL hijacking, memory manipulation, and insecure API communication in desktop applications using dnSpy, Procmon, and Burp Suite. Use when conducting a thick client application penetration test to identify insecure.
  `thick-client` `desktop-application` `dnSpy` `Procmon` `DLL-hijacking`

- [performing-threat-emulation-with-atomic-red-team](../cybersecurity/performing-threat-emulation-with-atomic-red-team/) — Use when executes Atomic Red Team tests for MITRE ATT&CK technique validation using the atomic-operator Python framework. Loads test definitions from YAML atomics, runs attack simulations, and validates detection coverage. Use when testing SIEM detection rules, validating EDR coverage, or conducting purple team exercises.

  `performing` `threat` `emulation` `with`

- [performing-threat-hunting-with-elastic-siem](../cybersecurity/performing-threat-hunting-with-elastic-siem/) — Use when performs proactive threat hunting in Elastic Security SIEM using KQL/EQL queries, detection rules, and Timeline investigation to identify threats that evade automated detection. Use when SOC teams need to hunt for specific ATT&CK techniques, investigate anomalous behaviors, or validate detection coverage gaps using Elasticsearch and Kibana Security.

  `soc` `elastic` `siem` `threat-hunting` `kql`

- [performing-threat-hunting-with-yara-rules](../cybersecurity/performing-threat-hunting-with-yara-rules/) — Use when using YARA pattern-matching rules to hunt for malware, suspicious files, and indicators of compromise across filesystems and memory dumps. Covers rule authoring, yara-python scanning, and integration with threat intel feeds.
  `yara` `malware-detection` `threat-hunting` `pattern-matching`

- [performing-threat-intelligence-sharing-with-misp](../cybersecurity/performing-threat-intelligence-sharing-with-misp/) — Use when use PyMISP to create, enrich, and share threat intelligence events on a MISP platform, including IOC management, feed integration, STIX export, and community sharing workflows. Use when working with performing threat intelligence sharing with misp.
  `misp` `pymisp` `threat-intelligence` `ioc-sharing` `stix`

- [performing-threat-landscape-assessment-for-sector](../cybersecurity/performing-threat-landscape-assessment-for-sector/) — Use when conduct a sector-specific threat landscape assessment by analyzing threat actor targeting patterns, common attack vectors, and industry-specific vulnerabilities to inform organizational risk management. Use when conducting a sector-specific threat landscape assessment by analyzing threat actor.
  `threat-landscape` `sector-analysis` `risk-assessment` `threat-intelligence` `industry-targeting`

- [performing-threat-modeling-with-owasp-threat-dragon](../cybersecurity/performing-threat-modeling-with-owasp-threat-dragon/) — Use when using OWASP Threat Dragon to create data flow diagrams, identify threats using STRIDE and LINDDUN methodologies, and generate threat model reports for secure design review.
  `threat-modeling` `owasp` `threat-dragon` `stride` `linddun`

- [performing-timeline-reconstruction-with-plaso](../cybersecurity/performing-timeline-reconstruction-with-plaso/) — Use when build comprehensive forensic super-timelines using Plaso (log2timeline) to correlate events across file systems, logs, and artifacts into a unified chronological view. Use when building comprehensive forensic super-timelines using plaso (log2timeline) to correlate events.
  `forensics` `timeline-analysis` `plaso` `log2timeline` `super-timeline`

- [performing-user-behavior-analytics](../cybersecurity/performing-user-behavior-analytics/) — Use when performs User and Entity Behavior Analytics (UEBA) to detect anomalous user activities including impossible travel, unusual access patterns, privilege abuse, and insider threats using SIEM-based behavioral baselines and statistical analysis. Use when SOC teams need to identify compromised accounts or insider threats through deviation from established behavioral norms.

  `soc` `ueba` `user-behavior` `insider-threat` `anomaly-detection`

- [performing-vlan-hopping-attack](../cybersecurity/performing-vlan-hopping-attack/) — Use when simulates VLAN hopping attacks using switch spoofing and double tagging techniques in authorized environments to test VLAN segmentation effectiveness and validate switch port security configurations against Layer 2 bypass attacks. . Use when working with performing vlan hopping attack.
  `network-security` `vlan-hopping` `layer2-attack` `switch-security` `802.1q`

- [performing-vulnerability-scanning-with-nessus](../cybersecurity/performing-vulnerability-scanning-with-nessus/) — Use when performing authenticated and unauthenticated vulnerability scanning using Tenable Nessus to identify known vulnerabilities, misconfigurations, default credentials, and missing patches across network infrastructure, servers, and applications. The scanner correlates findings with CVE databases and CVSS scores to produce prioritized remediation guidance. Activates for requests involving vulnerability scanning, Nessus assessment, patch compliance checking, or automated vulnerability dete...
  `vulnerability-scanning` `Nessus` `CVE` `patch-management` `Tenable`

- [performing-web-application-firewall-bypass](../cybersecurity/performing-web-application-firewall-bypass/) — Use when bypass Web Application Firewall protections using encoding techniques, HTTP method manipulation, parameter pollution, and payload obfuscation to deliver SQL injection, XSS, and other attack payloads past WAF detection rules. Use when working with performing web application firewall bypass.
  `waf-bypass` `waf-evasion` `sql-injection` `xss` `payload-obfuscation`

- [performing-web-application-penetration-test](../cybersecurity/performing-web-application-penetration-test/) — Use when performing systematic security testing of web applications following the OWASP Web Security Testing Guide (WSTG) methodology to identify vulnerabilities in authentication, authorization, input validation, session management, and business logic. The tester uses Burp Suite as the primary interception proxy alongside manual testing techniques to find flaws that automated scanners miss.
  `web-application-pentest` `OWASP` `Burp-Suite` `WSTG` `application-security`

- [performing-web-application-scanning-with-nikto](../cybersecurity/performing-web-application-scanning-with-nikto/) — Use when nikto is an open-source web server and web application scanner that tests against over 7,000 potentially dangerous files/programs, checks for outdated versions of over 1,250 servers, and identifies ve. Use when working with performing web application scanning with nikto.
  `vulnerability-management` `cve` `nikto` `web-scanning` `owasp`

- [performing-web-application-vulnerability-triage](../cybersecurity/performing-web-application-vulnerability-triage/) — Use when triage web application vulnerability findings from DAST/SAST scanners using OWASP risk rating methodology to separate true positives from false positives and prioritize remediation. Use when working with performing web application vulnerability triage.
  `web-application` `vulnerability-triage` `owasp` `dast` `sast`

- [performing-web-cache-deception-attack](../cybersecurity/performing-web-cache-deception-attack/) — Use when execute web cache deception attacks by exploiting path normalization discrepancies between CDN caching layers and origin servers to cache and retrieve sensitive authenticated content. Use when working with performing web cache deception attack.
  `web-cache-deception` `cdn-attack` `cache-poisoning` `path-normalization` `cloudflare`

- [performing-web-cache-poisoning-attack](../cybersecurity/performing-web-cache-poisoning-attack/) — Use when exploiting web cache mechanisms to serve malicious content to other users by poisoning cached responses through unkeyed headers and parameters during authorized security tests. Use when working with performing web cache poisoning attack.
  `penetration-testing` `cache-poisoning` `web-security` `cdn` `burpsuite`

- [performing-wifi-password-cracking-with-aircrack](../cybersecurity/performing-wifi-password-cracking-with-aircrack/) — Use when captures WPA/WPA2 handshakes and performs offline password cracking using aircrack-ng, hashcat, and dictionary attacks during authorized wireless security assessments to evaluate passphrase strength and wireless network security posture. . Use when working with performing wifi password cracking with aircrack.
  `network-security` `wifi` `aircrack-ng` `wpa2` `wireless-security`

- [performing-windows-artifact-analysis-with-eric-zimmerman-tools](../cybersecurity/performing-windows-artifact-analysis-with-eric-zimmerman-tools/) — Use when perform comprehensive Windows forensic artifact analysis using Eric Zimmerman's open-source EZ Tools suite including KAPE, MFTECmd, PECmd, LECmd, JLECmd, and Timeline Explorer for parsing registry hives, prefetch files, event logs, and file system metadata. Use when performing comprehensive windows forensic artifact analysis using eric zimmerman's open-source.
  `eric-zimmerman` `ez-tools` `kape` `mftecmd` `pecmd`

- [performing-wireless-network-penetration-test](../cybersecurity/performing-wireless-network-penetration-test/) — Use when execute a wireless network penetration test to assess WiFi security by capturing handshakes, cracking WPA2/WPA3 keys, detecting rogue access points, and testing wireless segmentation using Aircrack-ng and related tools. Use when working with performing wireless network penetration test.
  `wireless-pentest` `WiFi` `Aircrack-ng` `WPA2` `WPA3`

- [performing-wireless-security-assessment-with-kismet](../cybersecurity/performing-wireless-security-assessment-with-kismet/) — Use when conduct wireless network security assessments using Kismet to detect rogue access points, hidden SSIDs, weak encryption, and unauthorized clients through passive RF monitoring. Use when conducting wireless network security assessments using kismet to detect rogue.
  `kismet` `wireless-security` `wifi-assessment` `rogue-ap` `802.11`

- [performing-yara-rule-development-for-detection](../cybersecurity/performing-yara-rule-development-for-detection/) — Use when develop precise YARA rules for malware detection by identifying unique byte patterns, strings, and behavioral indicators in executable files while minimizing false positives. Use when developing precise yara rules for malware detection by identifying unique.
  `yara` `malware-detection` `signature-development` `threat-hunting` `pattern-matching`

- [prioritizing-vulnerabilities-with-cvss-scoring](../cybersecurity/prioritizing-vulnerabilities-with-cvss-scoring/) — Use when the Common Vulnerability Scoring System (CVSS) is the industry standard framework maintained by FIRST (Forum of Incident Response and Security Teams) for assessing vulnerability severity. CVSS v4.0 (r. Use when working with prioritizing vulnerabilities with cvss scoring.
  `vulnerability-management` `cve` `cvss` `risk` `prioritization`

- [processing-stix-taxii-feeds](../cybersecurity/processing-stix-taxii-feeds/) — Use when processes STIX 2.1 threat intelligence bundles delivered via TAXII 2.1 servers, normalizing objects into platform-native schemas and routing them to appropriate consuming systems. Use when onboarding new TAXII collection endpoints, automating bi-directional intelligence sharing with ISACs, or building pipeline validation for malformed STIX bundles. Activates for requests involving OASIS STIX, TAXII server configuration, MISP TAXII, or Cortex XSOAR feed integrations.

  `STIX-2.1` `TAXII-2.1` `OASIS` `MISP` `CTI`

- [profiling-threat-actor-groups](../cybersecurity/profiling-threat-actor-groups/) — Use when develops comprehensive threat actor profiles for APT groups, criminal organizations, and hacktivist collectives by aggregating TTP documentation, historical campaign data, tooling fingerprints, and attribution indicators from multiple intelligence sources. Use when briefing executives on sector-specific threats, updating threat model assumptions, or prioritizing defensive controls against specific adversaries.
  `MITRE-ATT&CK` `threat-actor` `APT` `CrowdStrike` `Mandiant`

- [program-player](../cybersecurity/program-player/) — Use when get invited to private bug bounty programs and build reputation on platforms. Use when building platform reputation, applying to private programs, or optimizing your hunter profile for maximum opportunities.
  `cybersecurity` `player` `program` `security` `threat-defense`

- [recon-automation](../cybersecurity/recon-automation/) — Automated reconnaissance and attack surface mapping. Use when mapping a target's infrastructure, discovering subdomains, or enumerating attack surface before security testing.
  `cybersecurity` `recon` `security` `testing` `threat-defense`

- [recovering-deleted-files-with-photorec](../cybersecurity/recovering-deleted-files-with-photorec/) — Use when recover deleted files from disk images and storage media using PhotoRec's file signature-based carving engine regardless of file system damage. Use when working with recovering deleted files with photorec.
  `forensics` `file-recovery` `photorec` `file-carving` `data-recovery`

- [recovering-from-ransomware-attack](../cybersecurity/recovering-from-ransomware-attack/) — Use when executing structured recovery from a ransomware incident following NIST and CISA frameworks, including environment isolation, forensic evidence preservation, clean infrastructure rebuild, prioritized system restoration from verified backups, credential reset, and validation against re-infection. Covers Active Directory recovery, database restoration, and application stack rebuild in dependency order.
  `ransomware` `recovery` `incident-response` `backup` `defense`

- [red-team-credential-access-and-lateral-movement](../cybersecurity/red-team-credential-access-and-lateral-movement/) — Use when orchestrating credential dumping, LSASS extraction, DPAPI looting, and lateral movement operations using Mimikatz, nanodump, dploot, crackmapexec, and Coercer during authorized red team engagements.
  `red-team` `credential-access` `lateral-movement` `mimikatz` `hashcat`

- [red-team-exfiltration-and-impact](../cybersecurity/red-team-exfiltration-and-impact/) — Use when orchestrating covert data exfiltration, C2 infrastructure deployment, and non-destructive impact demonstration using Dnscat2, Cloakify, PyExfil, Havoc, Covenant, and SlowLoris during authorized red team engagements.
  `red-team` `exfiltration` `c2` `impact` `data-collection`

- [red-team-privilege-escalation-and-discovery](../cybersecurity/red-team-privilege-escalation-and-discovery/) — Use when orchestrating privilege escalation and AD discovery during authorized red team engagements, covering Windows/Linux PE tools (LinPEAS, WinPEAS, BeRoot), AD enumeration (Certify, BloodHound, Snaffler, Get-GPPPassword), and defensive access-control bypass (AppLocker, PowerLessShell).
  `red-team` `privilege-escalation` `active-directory` `windows-pe` `ad-enum`

- [red-team-recon-and-initial-access](../cybersecurity/red-team-recon-and-initial-access/) — Use when orchestrating automated target reconnaissance, subdomain enumeration, cloud bucket discovery, and initial access campaigns using reconFTW, subzy, certSniff, CloudBrute, CredMaster, and King Phisher during authorized red team engagements.
  `red-team` `reconnaissance` `initial-access` `osint` `phishing`

- [red-team-resource-development-and-evasion](../cybersecurity/red-team-resource-development-and-evasion/) — Use when engineering evasion payloads, obfuscating scripts, bypassing EDR hooks, and crafting weaponized delivery documents using Freeze, ScareCrow, Invoke-Obfuscation, Alcatraz, and SharpBlock during authorized red team engagements.
  `red-team` `payload` `evasion` `resource-development` `obfuscation`

- [red-team-tools-catalog](../cybersecurity/red-team-tools-catalog/) — Use when querying, evaluating, or orchestrating 150+ offensive security tools from the A-poc/RedTeam-Tools index across reconnaissance, resource development, initial access, execution, persistence, and evasion.
  `red-team` `offensive-security` `pentesting` `cyber` `attack`

- [remediating-s3-bucket-misconfiguration](../cybersecurity/remediating-s3-bucket-misconfiguration/) — Use when this skill provides step-by-step procedures for identifying and remediating Amazon S3 bucket misconfigurations that expose sensitive data to unauthorized access. It covers enabling S3 Block Public Access at account and bucket levels, auditing bucket policies and ACLs, enforcing encryption, configuring access logging, and deploying automated remediation using AWS Config and Lambda.
  `s3-security` `bucket-misconfiguration` `data-exposure` `public-access-block` `aws-config`

- [report-generator](../cybersecurity/report-generator/) — Use when generate professional security vulnerability reports for bug bounty platforms. Use when documenting security findings, preparing bug bounty submissions, or creating assessment reports.
  `cybersecurity` `generator` `report` `security` `threat-defense`

- [reverse-engineer-anything-with-rea](../cybersecurity/reverse-engineer-anything-with-rea/) — Use when reverse engineering a shipped native binary, Go or Rust executable, Android application, Electron or JavaScript package, firmware image, browser target, or other artifact where behavior must be established from the artifact or observed runtime. Routes supported investigations through REA while preserving evidence, limitations, and unknowns; skip it for ordinary source-repository analysis.
  `reverse-engineering` `REA` `binaries` `malware-analysis` `runtime-observation`

- [reverse-engineering-android-malware-with-jadx](../cybersecurity/reverse-engineering-android-malware-with-jadx/) — Use when reverse engineers malicious Android APK files using JADX decompiler to analyze Java/Kotlin source code, identify malicious functionality including data theft, C2 communication, privilege escalation, and overlay attacks. Examines manifest permissions, receivers, services, and native libraries. Activates for requests involving Android malware analysis, APK reverse engineering, mobile malware investigation, or Android threat analysis.
'.
  `malware` `Android` `reverse-engineering` `JADX` `mobile-malware`

- [reverse-engineering-dotnet-malware-with-dnspy](../cybersecurity/reverse-engineering-dotnet-malware-with-dnspy/) — Use when reverse engineers .NET malware using dnSpy decompiler and debugger to analyze C#/VB.NET source code, identify obfuscation techniques, extract configurations, and understand malicious functionality including stealers, RATs, and loaders. Activates for requests involving .NET malware analysis, C# malware decompilation, managed code reverse engineering, or .NET obfuscation analysis. . Use when working with reverse engineering dotnet malware with dnspy.
  `malware` `dotnet` `reverse-engineering` `dnSpy` `decompilation`

- [reverse-engineering-ios-app-with-frida](../cybersecurity/reverse-engineering-ios-app-with-frida/) — Use when reverse engineers iOS applications using Frida dynamic instrumentation to understand internal logic, extract encryption keys, bypass security controls, and discover hidden functionality without source code access. Use when performing authorized iOS penetration testing, analyzing proprietary protocols, understanding obfuscated logic, or extracting runtime secrets from iOS binaries.
  `mobile-security` `ios` `frida` `reverse-engineering` `owasp-mobile`

- [reverse-engineering-malware-with-ghidra](../cybersecurity/reverse-engineering-malware-with-ghidra/) — Use when reverse engineers malware binaries using NSA's Ghidra disassembler and decompiler to understand internal logic, cryptographic routines, C2 protocols, and evasion techniques at the assembly and pseudo-C level. Activates for requests involving malware reverse engineering, disassembly analysis, decompilation, binary analysis, or understanding malware internals. . Use when working with reverse engineering malware with ghidra.
  `malware` `reverse-engineering` `Ghidra` `disassembly` `decompilation`

- [reverse-engineering-ransomware-encryption-routine](../cybersecurity/reverse-engineering-ransomware-encryption-routine/) — Use when reverse engineer ransomware encryption routines to identify cryptographic algorithms, key generation flaws, and potential decryption opportunities using static and dynamic analysis. Use when reverseing engineer ransomware encryption routines to identify cryptographic algorithms, key.
  `ransomware` `encryption` `reverse-engineering` `cryptanalysis` `aes`

- [reverse-engineering-router](../cybersecurity/reverse-engineering-router/) — Use when starting any reverse engineering task — master router that classifies the target artifact and routes to the correct specialized RE skill (native binaries, Android, iOS, JavaScript, firmware, .NET, malware behavior, forensics).
  `reverse-engineering` `binary-analysis` `malware-analysis` `firmware-analysis` `mobile-security`

- [reverse-engineering-rust-malware](../cybersecurity/reverse-engineering-rust-malware/) — Use when reverse engineer Rust-compiled malware using IDA Pro and Ghidra with techniques for handling non-null-terminated strings, crate dependency extraction, and Rust-specific control flow analysis. Use when reverseing engineer rust-compiled malware using ida pro and ghidra with.
  `rust` `reverse-engineering` `malware-analysis` `ghidra` `ida-pro`

- [role-penetration-tester](../cybersecurity/role-penetration-tester/) — Use when orchestrating offensive security testing, ethical red teaming, web vulnerability discovery, API fuzzing, reverse engineering, exploit chaining, and bug bounty reporting.
  `security` `pentest` `red-team` `offensive-security` `bug-bounty`

- [role-security-engineer](../cybersecurity/role-security-engineer/) — Use when orchestrating application security defenses, threat modeling, API vulnerability mitigation, access control enforcement, security headers, and cloud compliance.
  `security` `appsec` `cybersecurity` `threat-modeling` `access-control`

- [saas-orchestrator](../cybersecurity/saas-orchestrator/) — Use when wraps the existing 23 security skills into a sellable security-as-a-Service offering — automated pentest reports, compliance checking, client management
  `compliance` `cybersecurity` `orchestrator` `penetration-testing` `saas`

- [scanning-container-images-with-grype](../cybersecurity/scanning-container-images-with-grype/) — Use when scan container images for known vulnerabilities using Anchore Grype with SBOM-based matching and configurable severity thresholds. Use when scaning container images for known vulnerabilities using anchore grype with.
  `grype` `vulnerability-scanning` `container-security` `sbom` `anchore`

- [scanning-containers-with-trivy-in-cicd](../cybersecurity/scanning-containers-with-trivy-in-cicd/) — Use when this skill covers integrating Aqua Security's Trivy scanner into CI/CD pipelines for comprehensive container image vulnerability detection. It addresses scanning Docker images for OS package and application dependency CVEs, detecting misconfigurations in Dockerfiles, scanning filesystem and git repositories, and establishing severity-based quality gates that block deployment of vulnerable images.
  `devsecops` `cicd` `trivy` `container-security` `vulnerability-scanning`

- [scanning-docker-images-with-trivy](../cybersecurity/scanning-docker-images-with-trivy/) — Use when trivy is a comprehensive open-source vulnerability scanner by Aqua Security that detects vulnerabilities in OS packages, language-specific dependencies, misconfigurations, secrets, and license violati. Use when working with scanning docker images with trivy.
  `containers` `docker` `security` `trivy` `vulnerability-scanning`

- [scanning-infrastructure-with-nessus](../cybersecurity/scanning-infrastructure-with-nessus/) — Use when tenable Nessus is the industry-leading vulnerability scanner used to identify security weaknesses across network infrastructure including servers, workstations, network devices, and operating systems. Use when working with scanning infrastructure with nessus.
  `vulnerability-management` `cve` `nessus` `tenable` `infrastructure-scanning`

- [scanning-kubernetes-manifests-with-kubesec](../cybersecurity/scanning-kubernetes-manifests-with-kubesec/) — Use when perform security risk analysis on Kubernetes resource manifests using Kubesec to identify misconfigurations, privilege escalation risks, and deviations from security best practices. Use when performing security risk analysis on kubernetes resource manifests using kubesec.
  `kubesec` `kubernetes` `manifest-scanning` `security-scanning` `devsecops`

- [scanning-network-with-nmap-advanced](../cybersecurity/scanning-network-with-nmap-advanced/) — Use when performs advanced network reconnaissance using Nmap's scripting engine, timing controls, evasion techniques, and output parsing to discover hosts, enumerate services, detect vulnerabilities, and fingerprint operating systems across authorized target networks. . Use when working with scanning network with nmap advanced.
  `network-security` `nmap` `port-scanning` `service-enumeration` `reconnaissance`

- [securing-api-gateway-with-aws-waf](../cybersecurity/securing-api-gateway-with-aws-waf/) — Use when securing API Gateway endpoints with AWS WAF by configuring managed rule groups for OWASP Top 10 protection, creating custom rate limiting rules, implementing bot control, setting up IP reputation filtering, and monitoring WAF metrics for security effectiveness. . Use when working with securing api gateway with aws waf.
  `cloud-security` `aws` `waf` `api-gateway` `rate-limiting`

- [securing-aws-iam-permissions](../cybersecurity/securing-aws-iam-permissions/) — Use when this skill guides practitioners through hardening AWS Identity and Access Management configurations to enforce least privilege access across cloud accounts. It covers IAM policy scoping, permission boundaries, Access Analyzer integration, and credential rotation strategies to reduce the blast radius of compromised identities.
  `aws-iam` `least-privilege` `permission-boundaries` `access-analyzer` `cloud-identity`

- [securing-aws-lambda-execution-roles](../cybersecurity/securing-aws-lambda-execution-roles/) — Use when securing AWS Lambda execution roles by implementing least-privilege IAM policies, applying permission boundaries, restricting resource-based policies, using IAM Access Analyzer to validate permissions, and enforcing role scoping through SCPs. . Use when working with securing aws lambda execution roles.
  `cloud-security` `aws` `lambda` `iam` `least-privilege`

- [securing-azure-with-microsoft-defender](../cybersecurity/securing-azure-with-microsoft-defender/) — Use when this skill instructs security practitioners on deploying Microsoft Defender for Cloud as a cloud-native application protection platform for Azure, multi-cloud, and hybrid environments. It covers enabling Defender plans for servers, containers, storage, and databases, configuring security recommendations, managing Secure Score, and integrating with the unified Defender portal for centralized threat management.
  `microsoft-defender` `azure-security` `cnapp` `secure-score` `cloud-workload-protection`

- [securing-container-registry-images](../cybersecurity/securing-container-registry-images/) — Use when securing container registry images by implementing vulnerability scanning with Trivy and Grype, enforcing image signing with Cosign and Sigstore, configuring registry access controls, and building CI/CD pipelines that prevent deploying unscanned or unsigned images. . Use when working with securing container registry images.
  `cloud-security` `containers` `registry` `image-scanning` `trivy`

- [securing-container-registry-with-harbor](../cybersecurity/securing-container-registry-with-harbor/) — Use when harbor is an open-source container registry that provides security features including vulnerability scanning (integrated Trivy), image signing (Notary/Cosign), RBAC, content trust policies, replicatio. Use when working with securing container registry with harbor.
  `containers` `kubernetes` `docker` `security` `registry`

- [securing-github-actions-workflows](../cybersecurity/securing-github-actions-workflows/) — Use when this skill covers hardening GitHub Actions workflows against supply chain attacks, credential theft, and privilege escalation. It addresses pinning actions to SHA digests, minimizing GITHUB_TOKEN permissions, protecting secrets from exfiltration, preventing script injection in workflow expressions, and implementing required reviewers for workflow changes.
  `devsecops` `cicd` `github-actions` `supply-chain` `workflow-security`

- [securing-helm-chart-deployments](../cybersecurity/securing-helm-chart-deployments/) — Use when secure Helm chart deployments by validating chart integrity, scanning templates for misconfigurations, and enforcing security contexts in Kubernetes releases. Use when working with securing helm chart deployments.
  `helm` `kubernetes` `chart-security` `supply-chain` `configuration-security`

- [securing-historian-server-in-ot-environment](../cybersecurity/securing-historian-server-in-ot-environment/) — Use when this skill covers hardening and securing process historian servers (OSIsoft PI, Honeywell PHD, GE Proficy, AVEVA Historian) in OT environments. It addresses network placement across Purdue levels, access control for historian interfaces, data replication through DMZ using data diodes or PI-to-PI connectors, SQL injection prevention in historian queries, and integrity protection of process data used for safety analysis, regulatory reporting, and process optimization.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [securing-kubernetes-on-cloud](../cybersecurity/securing-kubernetes-on-cloud/) — Use when this skill covers hardening managed Kubernetes clusters on EKS, AKS, and GKE by implementing Pod Security Standards, network policies, workload identity, RBAC scoping, image admission controls, and runtime security monitoring. It addresses cloud-specific security features including IRSA for EKS, Workload Identity for GKE, and Managed Identities for AKS.
  `kubernetes-security` `eks` `aks` `gke` `pod-security-standards`

- [securing-remote-access-to-ot-environment](../cybersecurity/securing-remote-access-to-ot-environment/) — Use when this skill covers implementing secure remote access to OT/ICS environments for operators, engineers, and vendors while preventing unauthorized access that could compromise industrial operations. It addresses jump server architecture, multi-factor authentication, session recording, privileged access management, vendor remote access controls, and compliance with IEC 62443 and NERC CIP-005 remote access requirements.
  `ot-security` `ics` `scada` `industrial-control` `iec62443`

- [securing-serverless-functions](../cybersecurity/securing-serverless-functions/) — Use when this skill covers security hardening for serverless compute platforms including AWS Lambda, Azure Functions, and Google Cloud Functions. It addresses least privilege IAM roles, dependency vulnerability scanning, secrets management integration, input validation, function URL authentication, and runtime monitoring to protect against injection attacks, credential theft, and supply chain compromises.
  `serverless-security` `aws-lambda` `azure-functions` `function-hardening` `supply-chain`

- [security-agent-hardening](../cybersecurity/security-agent-hardening/) — Use when secure AI agents against prompt injection, jailbreaking, data exfiltration, and supply chain attacks. Implement guardrails, sandboxing, and monitoring for safe autonomous operation. Use when working with security agent hardening.
  `agent-security` `prompt-injection` `guardrails` `sandboxing` `llm-security`

- [smart-contract-exploiter](../cybersecurity/smart-contract-exploiter/) — Automated smart contract vulnerability scanning and exploit development for bug bounty. Use when auditing Solidity/Vyper contracts, building PoC exploits for DeFi protocols, hunting on.
  `smart-contract` `solidity` `vyper` `defi` `exploit`

- [social-engineer](../cybersecurity/social-engineer/) — Use when social engineering and phishing for authorized security assessments. Use when testing human attack vectors, conducting phishing simulations, or assessing organizational security awareness.
  `cybersecurity` `engineer` `security` `social` `social-media`

- [src-hunter](../cybersecurity/src-hunter/) — Use when structured SRC bug bounty hunting for security response centers: intake scoped targets and payout rules, recon subdomains and perimeters, enumerate attack surface, hunt prioritized vulnerability classes with time-boxed discipline, and report with evidence discipline. Use when hunting on SRC platforms, running time-boxed bounty campaigns, or applying China-specific asset fingerprinting.
  `bug-bounty` `src` `reconnaissance` `web-application-security` `pentesting`

- [supply-chain-attacker](../cybersecurity/supply-chain-attacker/) — Use when software supply chain attack testing — dependency confusion, typosquatting, malicious packages, CI/CD pipeline exploitation. Use when assessing supply chain security, testing package managers, or finding supply chain vulnerabilities.
  `attacker` `chain` `cicd` `cybersecurity` `dependency`

- [testing-android-intents-for-vulnerabilities](../cybersecurity/testing-android-intents-for-vulnerabilities/) — Use when tests Android inter-process communication (IPC) through intents for vulnerabilities including intent injection, unauthorized component access, broadcast sniffing, pending intent hijacking, and content provider data leakage. Use when assessing Android app attack surface through exported components, testing intent-based data flows, or evaluating IPC security. Activates for requests involving Android intent security, IPC testing, exported component analysis, or Drozer assessment.

  `mobile-security` `android` `intents` `ipc-security` `owasp-mobile`

- [testing-api-authentication-weaknesses](../cybersecurity/testing-api-authentication-weaknesses/) — Use when tests API authentication mechanisms for weaknesses including broken token validation, missing authentication on endpoints, weak password policies, credential stuffing susceptibility, token leakage in URLs or logs, and session management flaws. The tester evaluates JWT implementation, API key handling, OAuth flows, and session token entropy to identify authentication bypasses. Maps to OWASP API2:2023 Broken Authentication. Use when working with testing api authentication weaknesses.
  `api-security` `owasp` `authentication` `jwt` `session-management`

- [testing-api-for-broken-object-level-authorization](../cybersecurity/testing-api-for-broken-object-level-authorization/) — Use when tests REST and GraphQL APIs for Broken Object Level Authorization (BOLA/IDOR) vulnerabilities where an authenticated user can access or modify resources belonging to other users by manipulating object identifiers in API requests. The tester intercepts API calls, identifies object ID parameters (numeric IDs, UUIDs, slugs), and systematically replaces them with IDs belonging to other users to determine if the server enforces per-object authorization.
  `api-security` `owasp` `bola` `idor` `authorization`

- [testing-api-for-mass-assignment-vulnerability](../cybersecurity/testing-api-for-mass-assignment-vulnerability/) — Use when tests APIs for mass assignment (auto-binding) vulnerabilities where clients can modify object properties they should not have access to by including additional parameters in API requests. The tester identifies writable endpoints, adds undocumented fields to request bodies (role, isAdmin, price, balance), and checks if the server binds these to the data model without filtering. Part of OWASP API3:2023 Broken Object Property Level Authorization.
  `api-security` `owasp` `mass-assignment` `auto-binding` `parameter-tampering`

- [testing-api-security-with-owasp-top-10](../cybersecurity/testing-api-security-with-owasp-top-10/) — Use when systematically assessing REST and GraphQL API endpoints against the OWASP API Security Top 10 risks using automated and manual testing techniques.
  `penetration-testing` `api-security` `owasp` `rest-api` `graphql`

- [testing-cors-misconfiguration](../cybersecurity/testing-cors-misconfiguration/) — Use when identifying and exploiting Cross-Origin Resource Sharing misconfigurations that allow unauthorized cross-domain data access and credential theft during security assessments. Use when working with testing cors misconfiguration.
  `penetration-testing` `cors` `web-security` `owasp` `same-origin-policy`

- [testing-for-broken-access-control](../cybersecurity/testing-for-broken-access-control/) — Use when systematically testing web applications for broken access control vulnerabilities including privilege escalation, missing function-level checks, and insecure direct object references. Use when working with testing for broken access control.
  `penetration-testing` `access-control` `authorization` `owasp` `privilege-escalation`

- [testing-for-business-logic-vulnerabilities](../cybersecurity/testing-for-business-logic-vulnerabilities/) — Use when identifying flaws in application business logic that allow price manipulation, workflow bypass, and privilege escalation beyond what technical vulnerability scanners can detect. Use when working with testing for business logic vulnerabilities.
  `penetration-testing` `business-logic` `owasp` `web-security` `burpsuite`

- [testing-for-email-header-injection](../cybersecurity/testing-for-email-header-injection/) — Use when test web application email functionality for SMTP header injection vulnerabilities that allow attackers to inject additional email headers, modify recipients, and abuse contact forms for spam relay. Use when testing web application email functionality for smtp header injection vulnerabilities.
  `email-injection` `smtp-injection` `crlf-injection` `header-injection` `spam-relay`

- [testing-for-host-header-injection](../cybersecurity/testing-for-host-header-injection/) — Use when test web applications for HTTP Host header injection vulnerabilities to identify password reset poisoning, web cache poisoning, SSRF, and virtual host routing manipulation risks. Use when testing web applications for http host header injection vulnerabilities to.
  `host-header-injection` `password-reset-poisoning` `cache-poisoning` `virtual-host` `web-security`

- [testing-for-json-web-token-vulnerabilities](../cybersecurity/testing-for-json-web-token-vulnerabilities/) — Use when test JWT implementations for critical vulnerabilities including algorithm confusion, none algorithm bypass, kid parameter injection, and weak secret exploitation to achieve authentication bypass and privilege escalation. Use when testing jwt implementations for critical vulnerabilities including algorithm confusion, none.
  `jwt` `json-web-token` `algorithm-confusion` `authentication-bypass` `token-forgery`

- [testing-for-open-redirect-vulnerabilities](../cybersecurity/testing-for-open-redirect-vulnerabilities/) — Use when identify and test open redirect vulnerabilities in web applications by analyzing URL redirection parameters, bypass techniques, and exploitation chains for phishing and token theft. Use when working with testing for open redirect vulnerabilities.
  `open-redirect` `url-redirect` `phishing` `owasp` `url-validation`

- [testing-for-sensitive-data-exposure](../cybersecurity/testing-for-sensitive-data-exposure/) — Use when identifying sensitive data exposure vulnerabilities including API key leakage, PII in responses, insecure storage, and unprotected data transmission during security assessments. Use when working with testing for sensitive data exposure.
  `penetration-testing` `data-exposure` `pii` `owasp` `web-security`

- [testing-for-xml-injection-vulnerabilities](../cybersecurity/testing-for-xml-injection-vulnerabilities/) — Use when test web applications for XML injection vulnerabilities including XXE, XPath injection, and XML entity attacks to identify data exposure and server-side request forgery risks. Use when testing web applications for xml injection vulnerabilities including xxe, xpath.
  `xml-injection` `xxe` `xpath-injection` `xml-parsing` `web-security`

- [testing-for-xss-vulnerabilities](../cybersecurity/testing-for-xss-vulnerabilities/) — Use when tests web applications for Cross-Site Scripting (XSS) vulnerabilities by injecting JavaScript payloads into reflected, stored, and DOM-based contexts to demonstrate client-side code execution, session hijacking, and user impersonation. The tester identifies all injection points and output contexts, crafts context-appropriate payloads, and bypasses sanitization and CSP protections. Use when working with testing for xss vulnerabilities.
  `XSS` `cross-site-scripting` `client-side-security` `OWASP-A03` `JavaScript-injection`

- [testing-for-xss-vulnerabilities-with-burpsuite](../cybersecurity/testing-for-xss-vulnerabilities-with-burpsuite/) — Use when identifying and validating cross-site scripting vulnerabilities using Burp Suite's scanner, intruder, and repeater tools during authorized security assessments. Use when working with testing for xss vulnerabilities with burpsuite.
  `penetration-testing` `xss` `burpsuite` `owasp` `web-security`

- [testing-for-xxe-injection-vulnerabilities](../cybersecurity/testing-for-xxe-injection-vulnerabilities/) — Use when discovering and exploiting XML External Entity injection vulnerabilities to read server files, perform SSRF, and exfiltrate data during authorized penetration tests. Use when working with testing for xxe injection vulnerabilities.
  `penetration-testing` `xxe` `xml-injection` `owasp` `web-security`

- [testing-jwt-token-security](../cybersecurity/testing-jwt-token-security/) — Use when assessing JSON Web Token implementations for cryptographic weaknesses, algorithm confusion attacks, and authorization bypass vulnerabilities during security engagements. Use when working with testing jwt token security.
  `penetration-testing` `jwt` `authentication` `web-security` `token-security`

- [testing-mobile-api-authentication](../cybersecurity/testing-mobile-api-authentication/) — Use when tests authentication and authorization mechanisms in mobile application APIs to identify broken authentication, insecure token management, session fixation, privilege escalation, and IDOR vulnerabilities. Use when performing API security assessments against mobile app backends, testing JWT implementations, evaluating OAuth flows, or assessing session management.
  `mobile-security` `android` `ios` `api-security` `authentication`

- [testing-oauth2-implementation-flaws](../cybersecurity/testing-oauth2-implementation-flaws/) — Use when tests OAuth 2.0 and OpenID Connect implementations for security flaws including authorization code interception, redirect URI manipulation, CSRF in OAuth flows, token leakage, scope escalation, and PKCE bypass. The tester evaluates the authorization server, client application, and token handling for common misconfigurations that enable account takeover or unauthorized access. Use when working with testing oauth2 implementation flaws.
  `api-security` `oauth2` `oidc` `authentication` `redirect-uri`

- [testing-ransomware-recovery-procedures](../cybersecurity/testing-ransomware-recovery-procedures/) — Use when test and validate ransomware recovery procedures including backup restore operations, RTO/RPO target verification, recovery sequencing, and clean restore validation to ensure organizational resilience against destructive ransomware attacks. Use when testing and validate ransomware recovery procedures including backup restore operations,.
  `incident-response` `ransomware` `disaster-recovery` `backup` `rto`

- [testing-websocket-api-security](../cybersecurity/testing-websocket-api-security/) — Use when tests WebSocket API implementations for security vulnerabilities including missing authentication on WebSocket upgrade, Cross-Site WebSocket Hijacking (CSWSH), injection attacks through WebSocket messages, insufficient input validation, denial-of-service via message flooding, and information leakage through WebSocket frames. The tester intercepts WebSocket handshakes and messages using Burp Suite, crafts malicious payloads, and tests for authorization bypass on WebSocket channels.
  `api-security` `websocket` `cswsh` `real-time` `injection`

- [token-nft-scam-investigation](../cybersecurity/token-nft-scam-investigation/) — Use when investigate token and NFT scams including rug pulls, honeypot tokens, pump-and-dump schemes, wash trading, and NFT floor manipulation to identify fraudulent patterns and trace perpetrator wallets. Use when analyzing suspicious token launches, investigating NFT fraud, or detecting market manipulation.
  `blockchain` `token` `nft` `scam` `investigation`

- [tracking-threat-actor-infrastructure](../cybersecurity/tracking-threat-actor-infrastructure/) — Use when threat actor infrastructure tracking involves monitoring and mapping adversary-controlled assets including command-and-control (C2) servers, phishing domains, exploit kit hosts, bulletproof hosting, a. Use when working with tracking threat actor infrastructure.
  `threat-intelligence` `cti` `ioc` `mitre-attack` `stix`

- [triaging-security-alerts-in-splunk](../cybersecurity/triaging-security-alerts-in-splunk/) — Use when triages security alerts in Splunk Enterprise Security by classifying severity, investigating notable events, correlating related telemetry, and making escalation or closure decisions using SPL queries and the Incident Review dashboard. Use when SOC analysts face queued alerts from correlation searches, need to prioritize investigation order, or must document triage decisions for handoff to Tier 2/3 analysts.

  `soc` `splunk` `alert-triage` `siem` `notable-events`

- [triaging-security-incident](../cybersecurity/triaging-security-incident/) — Use when performs initial triage of security incidents to determine severity, scope, and required response actions using the NIST SP 800-61r3 and SANS PICERL frameworks. Classifies incidents by type, assigns priority based on business impact, and routes to appropriate response teams. Activates for requests involving incident triage, security alert classification, severity assessment, incident prioritization, or initial incident analysis. . Use when working with triaging security incident.
  `incident-triage` `NIST-800-61` `SANS-PICERL` `severity-classification` `SOC-operations`

- [triaging-security-incident-with-ir-playbook](../cybersecurity/triaging-security-incident-with-ir-playbook/) — Use when classify and prioritize security incidents using structured IR playbooks to determine severity, assign response teams, and initiate appropriate response procedures. Use when working with triaging security incident with ir playbook.
  `incident-response` `triage` `playbook` `severity-classification` `soc`

- [triaging-vulnerabilities-with-ssvc-framework](../cybersecurity/triaging-vulnerabilities-with-ssvc-framework/) — Use when triage and prioritize vulnerabilities using CISA's Stakeholder-Specific Vulnerability Categorization (SSVC) decision tree framework to produce actionable remediation priorities. Use when working with triaging vulnerabilities with ssvc framework.
  `ssvc` `vulnerability-triage` `cisa` `vulnerability-prioritization` `decision-tree`

- [validating-backup-integrity-for-recovery](../cybersecurity/validating-backup-integrity-for-recovery/) — Use when validating backup integrity through cryptographic hash verification, automated restore testing, corruption detection, and recoverability checks to ensure backups are reliable for disaster recovery and ransomware response scenarios.
  `incident-response` `backup` `integrity` `hash-verification` `restore-testing`

- [vulnerability-scanner](../cybersecurity/vulnerability-scanner/) — Use when aI-powered vulnerability scanning with intelligent payload generation. Use when scanning web applications for specific vulnerability types, generating exploit payloads, or running automated security tests.
  `cybersecurity` `scanner` `security` `threat-defense` `vulnerability`

- [wallet-address-intelligence](../cybersecurity/wallet-address-intelligence/) — Use when profile and cluster blockchain wallet addresses to identify entity associations, assess risk levels, and build address reputation intelligence across multiple chains. Use when analyzing wallet behavior, clustering related addresses, assessing counterparty risk, or building address intelligence reports.
  `blockchain` `wallet` `address` `intelligence` `clustering`

- [web3-auditor](../cybersecurity/web3-auditor/) — Use when smart contract and DeFi security auditing for maximum bounty payouts. Use when auditing Solidity/Vyper contracts, testing DeFi protocols, hunting web3 vulnerabilities, or preparing Immunefi submissions.
  `auditor` `cybersecurity` `security` `testing` `threat-defense`

- [writeup-cash](../cybersecurity/writeup-cash/) — Use when monetize bug bounty findings through writeups, tools, and consulting. Use when turning security research into income streams, writing paid writeups, or building a security brand.
  `cash` `cybersecurity` `money` `security` `threat-defense`

### Data (data/)

_Total: 8 skills_

Browse in [`data/_index.md`](../data/_index.md).

- [airflow-pipelines](../data/airflow-pipelines/) — Use when apache Airflow workflow orchestration — DAGs, operators, sensors, XComs, pools, scheduling. Use when working with airflow pipelines.
  `airflow` `analytics` `data-analysis` `pipelines` `visualization`

- [analysis](../data/analysis/) — Use when full-stack data analysis pipeline — clean, detect anomalies, generate reports, and create visualizations with production pandas. Turn raw data into paid deliverables.
  `analytics` `data-cleaning` `anomaly-detection` `reporting` `visualization`

- [dagster-pipelines](../data/dagster-pipelines/) — Use when dagster data orchestration — software-defined assets, ops, jobs, schedules, sensors, IO managers. Use when working with dagster pipelines.
  `analytics` `dagster` `data-analysis` `pipelines` `visualization`

- [dbt-transform](../data/dbt-transform/) — Use when dbt data transformation — models, tests, macros, sources, snapshots, documentation, packages. Use when working with dbt transform.
  `analytics` `data-analysis` `dbt` `transform` `visualization`

- [prefect-flows](../data/prefect-flows/) — Use when prefect workflow orchestration — flows, tasks, deployments, work pools, schedules, retries. Use when working with prefect flows.
  `analytics` `data-analysis` `flows` `prefect` `visualization`

- [role-data-engineer](../data/role-data-engineer/) — Use when orchestrating data engineering pipelines, batch/streaming ETL, dbt data modeling, Airflow DAG orchestration, database query optimization, and data warehousing.
  `data` `data-engineering` `etl` `dbt` `airflow`

- [spark-processing](../data/spark-processing/) — Use when apache Spark distributed processing — DataFrames, SQL, streaming, MLlib, cluster management. Use when working with spark processing.
  `analytics` `data-analysis` `machine-learning` `processing` `spark`

- [temporal-workflows](../data/temporal-workflows/) — Use when temporal durable workflows — workflow/activity definitions, retries, signals, queries, versioning. Use when working with temporal workflows.
  `analytics` `data-analysis` `temporal` `visualization` `workflow`

### Development (development/)

_Total: 108 skills_

Browse in [`development/_index.md`](../development/_index.md).

- [adhd-style-eval-run](../development/adhd-style-eval-run/) — Use when running or resuming the i-have-adhd paired blind response-style eval (baseline vs candidate) to test a rules/skill text change — gpt-oss:20b or claude-sonnet-5 judges, SIGKILL-resume pattern, score gate
  `eval` `evaluation` `response-style` `rules` `baseline`

- [agent-arena-skill](../development/agent-arena-skill/) — Use when skill: agent-arena-skill. See SKILL.md body for details. Use when this domain is relevant.
  `agent` `ai-agent` `arena` `coding` `skill`

- [agent-daily-planner](../development/agent-daily-planner/) — Use when generating daily plans with task priorities, tracking shipped work, and maintaining cross-session accountability using deep work principles.
  `agent` `coding` `daily` `planner` `software-engineering`

- [agentic-quality-engineering](../development/agentic-quality-engineering/) — Use when aI-powered quality engineering with flaky test detection, mutation testing, chaos engineering, risk-based test prioritization, and cross-project pattern learning. Use when building quality.
  `quality-engineering` `flaky-tests` `mutation-testing` `chaos-engineering` `risk-based-testing`

- [ai-saas-builder](../development/ai-saas-builder/) — Use when takes a problem statement and produces a deployable micro-SaaS product — landing page, auth, payments, database, API, and billing. Use when building micro-SaaS products solo.
  `api` `builder` `coding` `saas` `software-engineering`

- [ai-skill-integration-guide](../development/ai-skill-integration-guide/) — Use when meta-skill for integrating external GitHub skill repos into 1ai-skills. Covers discovery, deduplication, format conversion, category mapping, validation, and quality gates. Use when integrating external skill repos, bulk skill imports, skill format conversion.
  `meta` `integration` `skills` `github` `bulk-import`

- [android-jetpack](../development/android-jetpack/) — Use when android Jetpack Compose — declarative UI, state management, Material Design, and Play Store deployment. Use when working with android jetpack.
  `android` `coding` `jetpack` `software-engineering` `testing`

- [api-contract-drift-audit](../development/api-contract-drift-audit/) — Use when auditing client-server API contracts and schema parity. Auditing client-server API contracts, schema parity, OpenAPI specifications, and tRPC/REST endpoints to prevent silent breaking changes. Use when frontend and backend contracts diverge, updating API versions, preparing deployments, or validating integration envelopes.
  `api` `openapi` `contract-testing` `breaking-changes` `rest`

- [api-design](../development/api-design/) — Use when rEST API design — resource modeling, versioning, pagination, error handling, OpenAPI/Swagger documentation. Use when working with api design.
  `api` `coding` `design` `rest-api` `software-engineering`

- [api-gateway](../development/api-gateway/) — Use when aPI gateway design — rate limiting, authentication, routing, caching, request transformation. Kong, Traefik, custom gateways. Use when working with api gateway.
  `api` `coding` `gateway` `software-engineering` `testing`

- [api-testing](../development/api-testing/) — Use when rEST and GraphQL API testing — contract testing, schema validation, and integration test automation. Use when working with api testing.
  `api` `coding` `graphql` `rest-api` `software-engineering`

- [app-store-optimization](../development/app-store-optimization/) — Use when app Store and Play Store optimization — keywords, screenshots, reviews, and conversion rate optimization. Use when working with app store optimization.
  `app` `coding` `optimization` `software-engineering` `store`

- [appwrite-patterns](../development/appwrite-patterns/) — Use when appwrite backend-as-a-service — auth, database, storage, functions, realtime for web/mobile/desktop. Use when working with appwrite patterns.
  `appwrite` `coding` `patterns` `software-engineering` `testing`

- [ast-architectural-guard](../development/ast-architectural-guard/) — Use when enforcing architectural layer boundaries, import rules, and cycle checks. Enforcing architectural layer boundaries, import hierarchies, and circular dependency prevention using AST analysis and dependency graph linting. Use when modularizing monoliths, enforcing hexagonal or clean architecture rules, preventing cross-domain leaking, or checking boundary violations.
  `architecture` `ast` `static-analysis` `clean-architecture` `circular-dependencies`

- [automated-test-generator](../development/automated-test-generator/) — Use when generate test suites, analyze coverage, and scaffold E2E tests automatically. Use when creating tests for existing code, improving test coverage, scaffolding integration tests, or setting.
  `test-generation` `coverage-analysis` `e2e-testing` `test-automation` `quality-assurance`

- [brainstorming](../development/brainstorming/) — Use when turning a vague idea into a shaped spec before code. Clarify intent with targeted questions, generate three or more options with trade-offs, run pre-mortem, and emit a written decision record. Use before building features, solving problems, or choosing architectures.
  `brainstorming` `design` `planning` `requirements` `ideation`

- [browser-testing-devtools](../development/browser-testing-devtools/) — Use when testing web applications using browser DevTools, Playwright, or Puppeteer. Automate E2E testing, visual regression, performance auditing, and accessibility checking.
  `testing` `browser` `devtools` `playwright` `e2e`

- [cassandra-patterns](../development/cassandra-patterns/) — Use when apache Cassandra patterns — data modeling, CQL, partition keys, clustering, replication, performance tuning. Use when working with cassandra patterns.
  `cassandra` `coding` `patterns` `software-engineering` `testing`

- [change-impact-analysis](../development/change-impact-analysis/) — Use when performing evidence-backed impact analysis before changing code, data, interfaces, or governance documents, then comparing the planned impact with the actual diff after implementation. Covers call paths, data and schema, API contracts, tests, documentation, ADRs, deployment, migration, and rollback. Use for cross-module or high-risk changes, database migrations, authentication, public interfaces, blast-radius questions, pre-change checks, and post-implementation alignment.
  `impact-analysis` `risk-assessment` `planning` `change-management` `blast-radius`

- [cherry-picked-agent-skills](../development/cherry-picked-agent-skills/) — Use when 6 unique agent skills cherry-picked from Addy Osmani's agent-skills — interview extraction, idea refinement, adversarial review, source-driven development, context engineering, and deprecation workflows. Use when requirements gathering, idea refinement, adversarial review, documentation-driven dev, context optimization, code deprecation.
  `agent-skills` `methodology` `interview` `context-engineering` `deprecation`

- [cicd-deployment](../development/cicd-deployment/) — Use when build production CI/CD pipelines with GitHub Actions, Docker, zero-downtime blue/green deploys, rollback, and Telegram alerts. Use when building production ci/cd pipelines with github actions, docker, zero-downtime blue/green.
  `cicd` `coding` `deployment` `docker` `github`

- [cockroachdb-patterns](../development/cockroachdb-patterns/) — Use when cockroachDB distributed SQL — PostgreSQL compatible, serializable isolation, geo-partitioning, multi-region. Use when working with cockroachdb patterns.
  `cockroachdb` `coding` `patterns` `software-engineering` `testing`

- [code-reviewer](../development/code-reviewer/) — Use when professional code review skill. Review local changes or PRs for correctness, maintainability, and best practices. Based on playbooks.com community skill. Use when working with code reviewer.
  `code` `coding` `reviewer` `software-engineering` `testing`

- [code-simplification](../development/code-simplification/) — Use when simplifies code for clarity. Use when code is overly complex, has unnecessary abstractions, or when refactoring for readability.
  `code` `coding` `simplification` `software-engineering` `testing`

- [concurrency-race-audit](../development/concurrency-race-audit/) — Use when auditing concurrent async code for thread safety and shared-state races. Auditing concurrent async code, thread safety, shared state mutation, event loop blocking, and connection pool leaks. Use when debugging intermittent race conditions, async deadlocks, database connection exhaustion, or unhandled promise leaks.
  `concurrency` `race-conditions` `async` `event-loop` `performance`

- [content-validation-workflow](../development/content-validation-workflow/) — Use when validate AI-generated content quality through sample generation, human review gates, and controlled batch production workflows. Use when working with content validation workflow.
  `coding` `content` `software-engineering` `testing` `validation`

- [context-engineering](../development/context-engineering/) — Use when design and manage the context window for AI coding agents. Structure prompts, manage file loading, and optimize token usage for maximum agent effectiveness. Use when designing and manage the context window for ai coding agents.
  `engineering` `context` `prompts` `ai-agents` `token-optimization`

- [css-frameworks](../development/css-frameworks/) — Use when cSS framework patterns — Tailwind CSS, Bootstrap, PostCSS, Sass, CSS Modules, CSS-in-JS. Use when working with css frameworks.
  `coding` `css` `frameworks` `software-engineering` `testing`

- [cypress-e2e](../development/cypress-e2e/) — Use when cypress E2E testing — component testing, API testing, fixtures, custom commands, CI integration. Use when working with cypress e2e.
  `api` `coding` `cypress` `e2e` `software-engineering`

- [daily-dev-agentic](../development/daily-dev-agentic/) — Use when skill: daily-dev-agentic. See SKILL.md body for details. Use when this domain is relevant.
  `agentic` `ai-agent` `coding` `daily` `dev`

- [database-migration](../development/database-migration/) — Use when safe database migrations — schema changes, data migrations, rollback strategies, and zero-downtime deploys. Use when working with database migration.
  `coding` `database` `migration` `software-engineering` `testing`

- [dead-code-graveyard](../development/dead-code-graveyard/) — Use when auditing and safely pruning dead code, unreachable branches, and unused exports. Auditing, isolating, and safely pruning dead code, unreachable branches, unmounted endpoints, and orphaned assets across large codebases. Use when codebase bloat accumulates, preparing for major refactors, removing deprecated feature flags, or running dead code sweeps.
  `dead-code` `refactoring` `code-hygiene` `static-analysis` `cleanup`

- [dependency-scanner](../development/dependency-scanner/) — Use when automated dependency auditing for npm, pip, cargo, go. Detect vulnerabilities, outdated packages, license conflicts, and supply chain risks. Generate SBOMs and compliance reports.
  `security` `dependencies` `vulnerabilities` `supply-chain` `sbom`

- [docs-governance](../development/docs-governance/) — Use when governing repository documentation lifecycle — classifying docs by artifact role (README, ADR, CHANGELOG, SPEC, RUNBOOK), routing new docs to canonical locations, auditing staleness and orphan pages, enforcing doc-code parity on releases, or resolving duplicate/conflicting documentation across a monorepo.
  `documentation` `governance` `adr` `changelog` `monorepo`

- [drizzle-orm](../development/drizzle-orm/) — Use when drizzle ORM — type-safe SQL, schema definitions, migrations, queries, relations for TypeScript/Node.js. Use when working with drizzle orm.
  `coding` `drizzle` `orm` `software-engineering` `testing`

- [dynamodb-patterns](../development/dynamodb-patterns/) — Use when amazon DynamoDB patterns — single table design, GSI/LSI, DynamoDB Streams, PartiQL, performance optimization. Use when working with dynamodb patterns.
  `coding` `dynamodb` `patterns` `software-engineering` `testing`

- [electron-apps](../development/electron-apps/) — Use when electron desktop app development — main/renderer process, IPC, native menus, auto-update, packaging. Use when working with electron apps.
  `apps` `coding` `electron` `software-engineering` `testing`

- [engineering-hard-rules](../development/engineering-hard-rules/) — Use when non-negotiable engineering protocol for AI agents. Enforces READ→THINK→DECIDE→PLAN→BUILD→VERIFY→DOCS→REVIEW loop. Use when any code change requires evidence-first execution, blast radius.
  `engineering-discipline` `code-quality` `evidence-first` `enforcement-protocol` `agent-safety`

- [esbuild-bundler](../development/esbuild-bundler/) — Use when esbuild bundler configuration — blazing fast JS/TS bundling, plugins, watch mode, minification. Use when working with esbuild bundler.
  `bundler` `coding` `esbuild` `software-engineering` `testing`

- [event-driven](../development/event-driven/) — Use when event-driven architecture — event sourcing, CQRS, saga pattern, event buses, pub/sub patterns. Use when working with event driven.
  `coding` `driven` `event` `software-engineering` `testing`

- [executing-plans](../development/executing-plans/) — Use when you have a completed, Momus-approved plan artifact ready for execution with checkpoint discipline
  `coding` `executing` `plans` `software-engineering` `testing`

- [finishing-a-development-branch](../development/finishing-a-development-branch/) — Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
  `branch` `coding` `finishing` `software-engineering` `testing`

- [firebase-patterns](../development/firebase-patterns/) — Use when firebase patterns and integration — Firestore queries, auth flows, cloud functions, security rules, SDK setup, and real-time data. Use when working with firebase patterns, integrating firebase.
  `coding` `firebase` `firestore` `auth` `cloud-functions`

- [flutter-dev](../development/flutter-dev/) — Use when flutter cross-platform development — Dart, widgets, state management, platform channels, Firebase integration. Use when working with flutter dev.
  `coding` `dev` `flutter` `software-engineering` `testing`

- [formal-property-verification](../development/formal-property-verification/) — Use when code that carries logic — state machines, money, permissions, parsers, protocols — needs correctness claims: six property kinds, tagged exhaustive or bounded or sampled, in a git-tracked ledger keyed by code hash.
  `formal-verification` `properties` `invariants` `state-machine` `exhaustive`

- [free-dev-resources](../development/free-dev-resources/) — Use when recommend free-tier developer services and SaaS tools. Use when choosing free infrastructure, comparing free tiers, setting up side projects, or optimizing costs for startups and indie devs.
  `free-tier` `saas` `cost-optimization` `developer-tools` `cloud`

- [git-master](../development/git-master/) — Use when handles advanced Git workflows. Use when rebasing, squashing, bisecting, or managing complex branch histories.
  `coding` `git` `master` `software-engineering` `testing`

- [git-workflow-mastery](../development/git-workflow-mastery/) — Use when master Git workflows including branching strategies, interactive rebase, cherry-pick, bisect, worktrees, and advanced merge conflict resolution. Use when working with git workflow mastery.
  `git` `version-control` `branching` `rebase` `worktrees`

- [godfile-ratchet-split](../development/godfile-ratchet-split/) — Use when carving monolithic god-files into decoupled domain modules. Carving monolithic god-files and oversized modules into decoupled domain units behind backward-compatible barrel facades with ratchet size caps. Use when refactoring complex legacy files, breaking 800-line limits, or eliminating circular dependency webs.
  `refactoring` `god-file` `architecture` `clean-code` `modularization`

- [graphql-api](../development/graphql-api/) — Use when graphQL API development — schema design, resolvers, subscriptions, federation. Apollo, Relay, performance optimization. Use when working with graphql api.
  `api` `coding` `graphql` `software-engineering` `testing`

- [grpc](../development/grpc/) — Use when gRPC development — Protocol Buffers, service definitions, streaming, interceptors, load balancing. Use when working with grpc.
  `coding` `grpc` `software-engineering` `testing`

- [incremental-implementation](../development/incremental-implementation/) — Use when delivers changes incrementally. Use when implementing any feature or change that touches more than one file.
  `coding` `implementation` `incremental` `software-engineering` `testing`

- [ionic-capacitor](../development/ionic-capacitor/) — Use when ionic + Capacitor hybrid mobile apps — Angular/React/Vue, native plugins, PWA, App Store deployment. Use when working with ionic capacitor.
  `capacitor` `coding` `ionic` `software-engineering` `testing`

- [ios-swiftui](../development/ios-swiftui/) — Use when shipping an iOS app to the App Store — Xcode project setup, signing and provisioning, Info.plist and entitlements, device capability permissions, TestFlight distribution, and App Store review compliance. UI pattern guidance lives in swiftui-patterns.
  `ios` `xcode` `app-store` `testflight` `code-signing`

- [job-queues](../development/job-queues/) — Use when background job processing — Bull/BullMQ, agenda, delayed jobs, retries, rate limiting, scheduled tasks. Use when working with job queues.
  `coding` `job` `queues` `software-engineering` `testing`

- [kafka-patterns](../development/kafka-patterns/) — Use when apache Kafka patterns — producers, consumers, topics, consumer groups, exactly-once semantics, event sourcing. Use when working with kafka patterns.
  `coding` `kafka` `patterns` `software-engineering` `testing`

- [linux-gui-control](../development/linux-gui-control/) — Use when automating Linux desktop GUI interactions using xdotool, wmctrl, and dogtail for window management, mouse/keyboard simulation, and accessibility inspection.
  `coding` `control` `gui` `linux` `software-engineering`

- [message-queue](../development/message-queue/) — Use when message queue patterns — RabbitMQ, Redis Streams, SQS. Task queues, pub/sub, dead letter queues, retry logic. Use when working with message queue.
  `coding` `message` `queue` `software-engineering` `testing`

- [monorepo-tooling](../development/monorepo-tooling/) — Use when monorepo management — Turborepo, Nx, pnpm workspaces, shared packages, CI optimization. Use when working with monorepo tooling.
  `coding` `monorepo` `software-engineering` `testing` `tooling`

- [neon-postgres](../development/neon-postgres/) — Use when neon serverless Postgres — branching, autoscaling, connection pooling, edge-compatible Postgres. Use when working with neon postgres.
  `coding` `neon` `postgres` `software-engineering` `testing`

- [nodejs-patterns](../development/nodejs-patterns/) — Use when node.js patterns — Express, Fastify, streams, worker threads, clustering, performance optimization. Use when working with nodejs patterns.
  `coding` `nodejs` `patterns` `software-engineering` `testing`

- [old-coder](../development/old-coder/) — Use when implementing high-assurance code with evidence-first development — executable spec + gauntlet of constraints (tests, types, coverage, mutation) so line-by-line review becomes optional. Triggers on "prove it works", "I won't read the code", or high-stakes domains (money, auth, data loss, concurrency, public API).
  `tdd` `evidence-first` `mutation-testing` `quality-assurance` `high-assurance`

- [payment-integration](../development/payment-integration/) — Use when payment platform integration — Stripe, Paddle, Lemon Squeezy. Checkout flows, subscriptions, webhooks, billing management. Use when working with payment integration.
  `coding` `integration` `payment` `software-engineering` `testing`

- [planetscale-patterns](../development/planetscale-patterns/) — Use when planetScale MySQL — branching, deploy requests, Vitess sharding, connection handling, schema management. Use when working with planetscale patterns.
  `coding` `patterns` `planetscale` `software-engineering` `testing`

- [plant-defect-proof](../development/plant-defect-proof/) — Use when a test, check, or verification command is green and about to be trusted: plant a real defect in a scratch copy, confirm the check reports FAIL, and keep that failing output as evidence beside the green pass.
  `verification` `testing` `planted-bug` `red-run` `negative-control`

- [playwright-e2e](../development/playwright-e2e/) — Use when end-to-end test automation with Playwright — cross-browser testing, page objects, and CI integration. Use when working with playwright e2e.
  `coding` `e2e` `playwright` `software-engineering` `testing`

- [pocketbase-patterns](../development/pocketbase-patterns/) — Use when pocketBase — single-file backend with SQLite, realtime subscriptions, auth, file storage, custom JS extensions. Use when working with pocketbase patterns.
  `coding` `patterns` `pocketbase` `software-engineering` `testing`

- [postgres-queries](../development/postgres-queries/) — Use when postgreSQL optimization — query tuning, schema design, indexing strategies, and performance analysis. Use when working with postgres queries.
  `coding` `postgres` `queries` `software-engineering` `testing`

- [prd-generator](../development/prd-generator/) — Use when generating detailed Product Requirement Documents (PRDs) from feature descriptions. Create structured specifications ready for implementation.
  `coding` `generator` `prd` `software-engineering` `testing`

- [prisma-orm](../development/prisma-orm/) — Use when prisma ORM — schema modeling, migrations, client queries, middleware, performance optimization. Use when working with prisma orm.
  `coding` `orm` `prisma` `software-engineering` `testing`

- [python-indentation-error-debugging](../development/python-indentation-error-debugging/) — Use when Python fails to boot with IndentationError or unexpected indent traceback
  `python` `debugging` `indentation` `indentationerror`

- [qa-review-fix-loop](../development/qa-review-fix-loop/) — Use when comprehensive QA→Review→Fix loop protocol for any codebase. Layer-based testing with evidence requirements. Use when performing full QA cycles, codebase audits, pre-release testing, or.
  `qa` `testing` `quality-assurance` `review-loop` `defect-tracking`

- [query-optimizer](../development/query-optimizer/) — Use when slow query analysis — EXPLAIN plans, index recommendations, N+1 detection, and caching strategies. Use when working with query optimizer.
  `coding` `optimizer` `query` `software-engineering` `testing`

- [rabbitmq-patterns](../development/rabbitmq-patterns/) — Use when rabbitMQ patterns — exchanges, queues, routing, dead letter queues, priority queues, clustering. Use when working with rabbitmq patterns.
  `coding` `patterns` `rabbitmq` `software-engineering` `testing`

- [react-native-expo](../development/react-native-expo/) — Use when react Native with Expo — managed workflow, native modules, navigation, and app store deployment. Use when working with react native expo.
  `coding` `expo` `native` `react` `software-engineering`

- [receiving-code-review](../development/receiving-code-review/) — Use when getting code feedback, before implementing suggestions.
  `code` `coding` `receiving` `review` `software-engineering`

- [requesting-code-review](../development/requesting-code-review/) — Use when completing tasks, implementing major features, or before merging to verify work meets requirements
  `code` `coding` `requesting` `review` `software-engineering`

- [role-qa-automation-engineer](../development/role-qa-automation-engineer/) — Use when orchestrating end-to-end quality assurance, test automation suites, API integration testing, browser E2E flows, coverage auditing, and chaos resilience.
  `qa` `testing` `automation` `playwright` `cypress`

- [role-software-engineer](../development/role-software-engineer/) — Use when orchestrating end-to-end software engineering workflows covering bug triage, test-driven development, concurrency audits, API contracts, code reviews, and safe refactoring.
  `development` `software-engineering` `tdd` `code-review` `debugging`

- [role-system-architect](../development/role-system-architect/) — Use when orchestrating system architecture, modular decomposition, domain boundary enforcement, AST layer guards, and long-term evolutionary design decisions.
  `architecture` `system-design` `ast-guard` `modularity` `refactoring`

- [security-headers](../development/security-headers/) — Use when web security headers — CSP, CORS, HSTS, X-Frame-Options. Configure, audit, and harden HTTP security headers. Use when working with security headers.
  `coding` `headers` `security` `software-engineering` `testing`

- [sequelize-patterns](../development/sequelize-patterns/) — Use when sequelize ORM patterns — models, associations, migrations, transactions, hooks, TypeScript support. Use when working with sequelize patterns.
  `coding` `patterns` `sequelize` `software-engineering` `testing`

- [spec-driven-development](../development/spec-driven-development/) — Use when write a PRD covering objectives, commands, structure, code style, testing, and boundaries before any code. Spec before code, always. Use when writeing a prd covering objectives, commands, structure, code style, testing,.
  `engineering` `spec` `prd` `planning` `requirements`

- [storybook-dev](../development/storybook-dev/) — Use when storybook component development — stories, addons, controls, accessibility testing, visual regression. Use when working with storybook dev.
  `coding` `dev` `software-engineering` `storybook` `testing`

- [subagent-driven-development](../development/subagent-driven-development/) — Use when executing implementation plans with independent tasks in the current session
  `coding` `driven` `software-engineering` `subagent` `testing`

- [supabase-patterns](../development/supabase-patterns/) — Use when supabase patterns — Row Level Security, edge functions, real-time subscriptions, auth integration, setup, and configuration. Use when working with supabase patterns.
  `coding` `patterns` `software-engineering` `supabase` `testing`

- [surrealdb-patterns](../development/surrealdb-patterns/) — Use when surrealDB multi-model database — document, graph, key-value. SurrealQL, realtime subscriptions, embedded mode. Use when working with surrealdb patterns.
  `coding` `patterns` `software-engineering` `surrealdb` `testing`

- [svelte-framework](../development/svelte-framework/) — Use when svelte and SvelteKit development — runes, stores, server-side rendering, form actions, streaming, edge deployment, and patterns. Use when working with svelte framework.
  `coding` `framework` `software-engineering` `svelte` `patterns`

- [swiftui-patterns](../development/swiftui-patterns/) — Use when swiftUI native iOS/macOS development — declarative UI, Combine, Core Data, widgets, App Clips. Use when working with swiftui patterns.
  `coding` `patterns` `software-engineering` `swiftui` `testing`

- [systematic-debugging](../development/systematic-debugging/) — Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
  `coding` `debugging` `software-engineering` `systematic` `testing`

- [task-scheduler](../development/task-scheduler/) — Use when task scheduling and cron patterns — node-cron, BullMQ, Celery, systemd timers. Recurring jobs, distributed scheduling. Use when working with task scheduler.
  `coding` `cron` `scheduler` `software-engineering` `task`

- [tauri-apps](../development/tauri-apps/) — Use when tauri desktop app development — Rust backend, web frontend, native APIs, small binary size, cross-platform. Use when working with tauri apps.
  `api` `apps` `coding` `software-engineering` `tauri`

- [tdd-bug-reproduction](../development/tdd-bug-reproduction/) — Use when isolating a bug and writing a failing minimal reproduction test first. Isolating bugs, writing failing minimal reproduction test cases, and verifying fixes with Test-Driven Development discipline. Use when diagnosing regressions, resolving customer-reported defects, fixing flakiness, or verifying edge case boundaries.
  `tdd` `testing` `debugging` `bug-fix` `regression-test`

- [test-coverage-analyzer](../development/test-coverage-analyzer/) — Use when identify untested code paths — coverage reports, gap analysis, and test prioritization. Use when working with test coverage analyzer.
  `analyzer` `coding` `coverage` `software-engineering` `test`

- [test-driven-development](../development/test-driven-development/) — Use when implementing any feature or bugfix, before writing implementation code
  `coding` `driven` `software-engineering` `test` `testing`

- [type-narrowing-audit](../development/type-narrowing-audit/) — Use when auditing and replacing unsafe `any` types and untyped catch blocks. Auditing and replacing unsafe any types, untyped catch blocks, unvalidated external payloads, and blind type assertions with strict type narrowing. Use when upgrading TypeScript or Python strictness, eliminating runtime type crashes, or securing data boundaries.
  `typescript` `python` `type-safety` `runtime-validation` `type-narrowing`

- [typeorm-patterns](../development/typeorm-patterns/) — Use when typeORM patterns — entities, repositories, migrations, relations, query builder, active record vs data mapper. Use when working with typeorm patterns.
  `coding` `patterns` `software-engineering` `testing` `typeorm`

- [using-git-worktrees](../development/using-git-worktrees/) — Use when starting feature work that needs isolation from current workspace or before executing implementation plans - creates isolated git worktrees with smart directory selection and safety verification
  `coding` `git` `software-engineering` `testing` `using`

- [verification-before-completion](../development/verification-before-completion/) — Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
  `before` `coding` `completion` `software-engineering` `testing`

- [visual-regression](../development/visual-regression/) — Use when visual regression testing — screenshot comparison, baseline management, and UI change detection. Use when working with visual regression.
  `coding` `regression` `software-engineering` `testing` `visual`

- [vite-config](../development/vite-config/) — Use when vite build tool configuration — plugins, SSR, library mode, environment variables, dev server proxy. Use when working with vite config.
  `coding` `config` `software-engineering` `testing` `vite`

- [voice-ai-builder](../development/voice-ai-builder/) — Use when build voice-based AI agents for phone calls, meetings, customer support, and sales qualification using Vapi, Bland, and Retell. Use when building voice-based ai agents for phone calls, meetings, customer support,.
  `ai-agent` `api` `builder` `coding` `software-engineering`

- [vue-framework](../development/vue-framework/) — Use when vue.js 3 development patterns — Composition API, Pinia state management, Vue Router, Nuxt.js SSR/SSG, component architecture, performance optimization. Use when working with vue patterns or vue framework.
  `api` `coding` `patterns` `software-engineering` `framework`

- [wails-apps](../development/wails-apps/) — Use when wails desktop app development — Go backend, web frontend, native bindings, small binary, cross-platform. Use when working with wails apps.
  `apps` `coding` `software-engineering` `testing` `wails`

- [webpack-config](../development/webpack-config/) — Use when webpack 5 configuration — loaders, plugins, code splitting, tree shaking, module federation, dev server. Use when working with webpack config.
  `coding` `config` `software-engineering` `testing` `webpack`

- [websocket](../development/websocket/) — Use when webSocket development — real-time bidirectional communication, Socket.IO, native WebSocket API, scaling patterns. Use when working with websocket.
  `api` `coding` `software-engineering` `testing` `websocket`

- [writing-plans](../development/writing-plans/) — Use when you have a spec or requirements for a multi-step task, before touching code
  `coding` `plans` `software-engineering` `testing` `writing`

- [zero-downtime-migration-audit](../development/zero-downtime-migration-audit/) — Use when auditing DB migrations for backward/forward compatibility. Auditing database migrations for backward and forward compatibility, table locks, safe index creation, and zero-downtime expand-contract patterns. Use when modifying production database schemas, renaming columns, adding NOT NULL constraints, or dropping tables.
  `database` `migration` `zero-downtime` `postgres` `schema-design`

### Devops (devops/)

_Total: 32 skills_

Browse in [`devops/_index.md`](../devops/_index.md).

- [ansible-automation](../devops/ansible-automation/) — Use when ansible automation — playbooks, roles, inventory, variables, handlers, Galaxy, AWX. Use when working with ansible automation.
  `ansible` `automation` `ci-cd` `devops` `infrastructure`

- [argocd-gitops](../devops/argocd-gitops/) — Use when argoCD GitOps — declarative continuous delivery, application sync, drift detection, multi-cluster. Use when working with argocd gitops.
  `argocd` `ci-cd` `devops` `gitops` `infrastructure`

- [aws-ops](../devops/aws-ops/) — Use when aWS operations — EC2, S3, Lambda, RDS, ECS, IAM, CloudFormation. Infrastructure and cost optimization. Use when working with aws ops.
  `aws` `ci-cd` `devops` `infrastructure` `ops`

- [azure-ops](../devops/azure-ops/) — Use when azure operations — Virtual Machines, App Service, Azure Functions, AKS, Cosmos DB, Azure AD. Use when working with azure ops.
  `azure` `ci-cd` `devops` `infrastructure` `ops`

- [buildkite-pipelines](../devops/buildkite-pipelines/) — Use when buildkite CI pipelines — pipeline YAML, steps, agents, artifacts, test splitting, dynamic pipelines. Use when working with buildkite pipelines.
  `ai-agent` `buildkite` `ci-cd` `devops` `infrastructure`

- [ci-cd-pipeline](../devops/ci-cd-pipeline/) — Use when cI/CD pipeline design with GitHub Actions, GitLab CI — build, test, deploy automation. Use when setting up CI/CD pipelines or automating deployments.
  `ci-cd` `devops` `github` `infrastructure` `pipeline`

- [cilium-networking](../devops/cilium-networking/) — Use when cilium eBPF networking — Kubernetes CNI, network policies, load balancing, observability with Hubble. Use when working with cilium networking.
  `ci-cd` `cilium` `devops` `infrastructure` `kubernetes`

- [circleci-config](../devops/circleci-config/) — Use when circleCI configuration — workflows, jobs, orbs, caching, contexts, dynamic config. Use when working with circleci config.
  `ci-cd` `circleci` `config` `devops` `infrastructure`

- [consul-service-mesh](../devops/consul-service-mesh/) — Use when hashiCorp Consul — service discovery, health checking, KV store, service mesh, intentions. Use when working with consul service mesh.
  `ci-cd` `consul` `devops` `infrastructure` `mesh`

- [docker](../devops/docker/) — Use when full-stack DevOps pipeline — Docker Compose for local dev, Dockerfile optimization for production images, Kubernetes deployment for scale. Turn container ops into a service business.
  `devops` `docker` `compose` `kubernetes` `k8s`

- [dockerfile-optimize](../devops/dockerfile-optimize/) — Use when dockerfile optimization — multi-stage builds, layer caching, security hardening, minimal images. Use when optimizing Docker builds or hardening container security.
  `ci-cd` `devops` `docker` `dockerfile` `infrastructure`

- [drone-ci](../devops/drone-ci/) — Use when drone CI — container-native CI/CD, YAML pipelines, plugins, secrets, multi-machine builds. Use when working with drone ci.
  `ci-cd` `devops` `drone` `infrastructure` `machine-learning`

- [edge-computing](../devops/edge-computing/) — Use when edge computing — Cloudflare Workers, Vercel Edge, Deno Deploy. Edge rendering, caching, edge databases. Use when working with edge computing.
  `ci-cd` `computing` `devops` `edge` `infrastructure`

- [envoy-proxy](../devops/envoy-proxy/) — Use when envoy proxy — L4/L7 filtering, load balancing, circuit breaking, observability, extensibility. Use when working with envoy proxy.
  `ci-cd` `devops` `envoy` `infrastructure` `proxy`

- [fluxcd-gitops](../devops/fluxcd-gitops/) — Use when flux CD GitOps — source controllers, kustomize/helm controllers, image automation, notifications. Use when working with fluxcd gitops.
  `ci-cd` `devops` `fluxcd` `gitops` `infrastructure`

- [free-cloud-infrastructure](../devops/free-cloud-infrastructure/) — Use when recommend free-tier cloud infrastructure for compute, storage, serverless, databases, and CDN. Use when provisioning free cloud resources, comparing always-free vs trial tiers, or building.
  `free-tier` `cloud` `infrastructure` `cost-optimization` `serverless`

- [gcp-ops](../devops/gcp-ops/) — Use when google Cloud operations — Compute Engine, Cloud Run, BigQuery, Cloud Functions, GKE, IAM. Use when working with gcp ops.
  `ci-cd` `devops` `gcp` `infrastructure` `ops`

- [helm-charts](../devops/helm-charts/) — Use when helm chart development — templates, values, hooks, dependencies, chart testing, repository management. Use when working with helm charts.
  `charts` `ci-cd` `devops` `helm` `infrastructure`

- [istio-mesh](../devops/istio-mesh/) — Use when istio service mesh — traffic management, security, observability for Kubernetes microservices. Use when working with istio mesh.
  `ci-cd` `devops` `infrastructure` `istio` `kubernetes`

- [jenkins-pipelines](../devops/jenkins-pipelines/) — Use when jenkins pipeline as code — Declarative/Scripted pipelines, shared libraries, agents, stages, credentials. Use when working with jenkins pipelines.
  `ai-agent` `ci-cd` `devops` `infrastructure` `jenkins`

- [jenkins-shared-libs](../devops/jenkins-shared-libs/) — Use when jenkins shared libraries — reusable pipeline code, Groovy vars, resources, global pipeline libraries. Use when working with jenkins shared libs.
  `ci-cd` `devops` `infrastructure` `jenkins` `libs`

- [kustomize-config](../devops/kustomize-config/) — Use when kustomize Kubernetes configuration — bases, overlays, patches, generators, transformers. Use when working with kustomize config.
  `ci-cd` `config` `devops` `infrastructure` `kubernetes`

- [linkerd-mesh](../devops/linkerd-mesh/) — Use when linkerd service mesh — lightweight Kubernetes mesh, mTLS, traffic splitting, observability. Use when working with linkerd mesh.
  `ci-cd` `devops` `infrastructure` `kubernetes` `linkerd`

- [nomad-scheduler](../devops/nomad-scheduler/) — Use when hashiCorp Nomad — job scheduling, task drivers, allocations, scaling, federation. Use when working with nomad scheduler.
  `ci-cd` `devops` `infrastructure` `nomad` `scheduler`

- [observability](../devops/observability/) — Use when observability stack — Prometheus, Grafana, Loki, OpenTelemetry. Metrics, logs, traces, alerting, SLO monitoring. Use when working with observability.
  `ci-cd` `devops` `infrastructure` `monitoring` `observability`

- [packer-images](../devops/packer-images/) — Use when hashiCorp Packer — machine image building, builders, provisioners, post-processors for AWS/GCP/Azure. Use when working with packer images.
  `aws` `azure` `ci-cd` `devops` `gcp`

- [role-devops-sre-engineer](../devops/role-devops-sre-engineer/) — Use when orchestrating infrastructure as code, CI/CD pipelines, container orchestration, zero-downtime deployments, observability metrics, and site reliability engineering.
  `devops` `sre` `infrastructure` `docker` `terraform`

- [serverless](../devops/serverless/) — Use when serverless architecture — AWS Lambda, Cloudflare Workers, Vercel Edge. Event-driven design, cold start optimization. Use when working with serverless.
  `aws` `ci-cd` `devops` `infrastructure` `serverless`

- [tekton-pipelines](../devops/tekton-pipelines/) — Use when tekton CI/CD pipelines — Tasks, Pipelines, Triggers, Workspaces for Kubernetes-native CI. Use when working with tekton pipelines.
  `ci-cd` `devops` `infrastructure` `kubernetes` `pipeline`

- [terraform-iac](../devops/terraform-iac/) — Use when infrastructure as Code with Terraform — providers, modules, state management, workspaces, multi-cloud deployments. Use when working with terraform iac.
  `ci-cd` `devops` `iac` `infrastructure` `terraform`

- [vault-pki](../devops/vault-pki/) — Use when vault PKI secrets engine — certificate authority, dynamic certificates, certificate rotation. Use when working with vault pki.
  `ci-cd` `devops` `infrastructure` `pki` `vault`

- [vault-secrets](../devops/vault-secrets/) — Use when hashiCorp Vault — secrets management, dynamic secrets, encryption, auth methods, policies. Use when working with vault secrets.
  `ci-cd` `devops` `infrastructure` `secrets` `vault`

### Financial (financial/)

_Total: 19 skills_

Browse in [`financial/_index.md`](../financial/_index.md).

- [ai-readiness](../financial/ai-readiness/) — Use when assess portfolio company AI readiness, AI adoption maturity. Use when user says "AI readiness", "AI maturity", "assess AI adoption".
  `analysis` `finance` `investment` `readiness`

- [all-in-one-finance](../financial/all-in-one-finance/) — Use when user mentions ticker symbols, tokens, forex pairs, commodities, portfolio, trade, DCF, valuation, technical analysis, on-chain metrics, risk management, position sizing, financial.
  `finance` `trading` `investing` `crypto` `equities`

- [earnings-viewer](../financial/earnings-viewer/) — Use when analyzes earnings calls + SEC filings, updates financial models, and drafts earnings notes. Use when user says "analyze earnings", "earnings call", "update model after earnings".
  `analysis` `earnings` `finance` `investment` `viewer`

- [finance-tracker](../financial/finance-tracker/) — Use when track real-time revenue across 5 income streams, monitor cashflow and runway, detect revenue gaps, and send threshold alerts via Telegram. Use when tracking real-time revenue across 5 income streams, monitor cashflow and.
  `analysis` `finance` `investment` `tracker`

- [gl-reconciler](../financial/gl-reconciler/) — Use when finds breaks, traces root cause, routes for sign-off. Use when user says "reconcile GL", "find breaks", "trace accounting error".
  `analysis` `finance` `investment` `reconciler`

- [investment-bottleneck](../financial/investment-bottleneck/) — Use when finding bottleneck companies — the critical constraint in supply chains that have pricing power, low competition, and high returns. Institutional method: identify bottlenecks, score moat, size position, execute.
  `investment` `bottleneck` `finance`

- [investment-earnings](../financial/investment-earnings/) — Use when trading earnings reports for profit — pre-earnings positioning, post-earnings momentum, and management quality scoring. Systematic framework for the highest-alpha event in equity markets.
  `investment` `earnings` `finance`

- [investment-industry](../financial/investment-industry/) — Use when industry research and sector rotation for portfolio alpha — TAM/SAM/SOM analysis, competitive dynamics, regulatory tailwinds, and sector timing to beat the market by 5-15% annually.
  `investment` `industry` `finance`

- [kyc-screener](../financial/kyc-screener/) — Use when parses onboarding docs, runs rules engine, flags compliance gaps. Use when user says "KYC check", "onboard client", "screen company".
  `analysis` `compliance` `finance` `investment` `kyc`

- [meeting-prep](../financial/meeting-prep/) — Use when prepares briefing pack before client/investor meetings. Use when user says "prep for meeting", "briefing pack", "client meeting".
  `analysis` `finance` `investment` `meeting` `prep`

- [model-builder](../financial/model-builder/) — Use when builds and updates DCF, LBO, and 3-statement financial models in Excel with live data connections. Use when user says "build DCF", "create LBO model", "populate 3-statement model".
  `analysis` `builder` `finance` `investment` `model`

- [month-end-closer](../financial/month-end-closer/) — Use when accruals, roll-forwards, variance commentary. Use when user says "month-end close", "accruals", "roll-forward".
  `analysis` `closer` `end` `finance` `investment`

- [pitch-deck](../financial/pitch-deck/) — Use when populates branded pitch deck templates with financial data and market comps. Use when user says "create pitch deck", "pitch for investors", "populate pitchbook".
  `analysis` `deck` `finance` `investment` `pitch`

- [portfolio-monitor](../financial/portfolio-monitor/) — Use when track portfolio company KPIs, variances, returns analysis. Use when user says "monitor portfolio", "track KPIs", "portfolio returns".
  `analysis` `finance` `investment` `monitor` `portfolio`

- [role-financial-analyst](../financial/role-financial-analyst/) — Use when orchestrating financial analysis, cashflow modeling, DCF valuations, general ledger reconciliation, financial statement audits, and CFO operations.
  `finance` `financial-analysis` `valuation` `dcf` `accounting`

- [statement-auditor](../financial/statement-auditor/) — Use when audits LP statements before distribution. Use when user says "audit statement", "review LP package", "distribution check".
  `analysis` `auditor` `finance` `investment` `statement`

- [tax-loss-harvesting](../financial/tax-loss-harvesting/) — Use when identify TLH opportunities, manage wash sales. Use when user says "tax loss harvest", "TLH", "wash sale check".
  `analysis` `finance` `harvesting` `investment` `loss`

- [valuation-reviewer](../financial/valuation-reviewer/) — Use when ingests GP packages, runs valuation template, stages LP reporting. Use when user says "review valuation", "LP reporting", "GP package".
  `analysis` `finance` `investment` `reviewer` `valuation`

- [wolf-finance](../financial/wolf-finance/) — Use when aCTIVATE for ANY finance, investment, trading, or market query. Comprehensive value investing framework combining Buffett, Munger, Duan Yongping, and Li Lu methodologies. Use when making investment decisions.
  `analysis` `crypto` `finance` `investment` `testing`

### Integrations (integrations/)

_Total: 29 skills_

Browse in [`integrations/_index.md`](../integrations/_index.md).

- [21st-dev](../integrations/21st-dev/) — Use when building UI with an AI agent and need production-ready React/Next.js/Tailwind components — search 12,000+ community components, generate new UI, search brand logos, and publish components via MCP (formerly Magic MCP).
  `ui` `components` `registry` `mcp` `react`

- [bigquery-integration](../integrations/bigquery-integration/) — Use when integrate Google BigQuery for large-scale data analytics. Write SQL queries, manage datasets, export results, and build data pipelines. Use when integrateing google bigquery for large-scale data analytics. write sql queries,.
  `bigquery` `google-cloud` `sql` `analytics` `data-warehouse`

- [claude-office-skills](../integrations/claude-office-skills/) — Use when you need practical office/business skills for Claude - contracts, HR, finance, PDF, documents, presentations, workflows, CRM, marketing, e-commerce, project management, data engineering. 137 ready-to-use skills across 20+ categories. Zero setup - copy SKILL.md into any Claude conversation.
  `office-automation` `document-processing` `contract-review` `hr-automation` `finance-automation`

- [cloud-mcp](../integrations/cloud-mcp/) — Use when mCP servers for cloud infrastructure. Connect AI agents to AWS, GCP, and Azure for deployment, management, and infrastructure automation. Use when working with cloud mcp.
  `ai-agent` `api` `aws` `azure` `cloud`

- [communication-mcp](../integrations/communication-mcp/) — Use when mCP servers for team communication. Connect AI agents to Slack, Discord, and Telegram for notifications, messaging, and channel management. Use when working with communication mcp.
  `ai-agent` `api` `communication` `discord` `integrations`

- [database-mcp](../integrations/database-mcp/) — Use when mCP server for SQL databases. Connect AI agents to PostgreSQL, MySQL, MariaDB, and SQLite for natural language queries, schema management, and data operations. Use when working with database mcp.
  `ai-agent` `api` `database` `integrations` `mcp`

- [discord](../integrations/discord/) — Use when discord Automation Hub — Bot and Webhooks for community management, DevOps notifications, and interactive servers. Monetize through community infrastructure-as-a-service.
  `api` `automation` `bot` `community` `discord`

- [free-saas-toolkit](../integrations/free-saas-toolkit/) — Use when recommend free-tier SaaS tools for teams -- collaboration, project management, analytics, forms, payments, and email marketing. Use when choosing free team tools, setting up a startup.
  `free-tier` `saas` `team-tools` `collaboration` `analytics`

- [github](../integrations/github/) — Use when gitHub Automation Hub — Actions, Issues, and PR management for CI/CD, project tracking, and code review workflows. Monetize through automation-as-a-service.
  `api` `automation` `ci-cd` `github` `integrations`

- [kalodata-dashboard](../integrations/kalodata/dashboard/) — Use when generating CLI-based visual reports from Kalodata product research data, including ASCII trend charts, product cards, interactive dashboards, and markdown exports.
  `api` `dashboard` `integrations` `kalodata` `third-party`

- [kalodata-integrations](../integrations/kalodata/integrations/) — Use when multi-platform integrations for Kalodata research. Connect Shopify for product listings, Notion for research reports, and Slack for alerts + daily digests. CLI-friendly with config-based API key management. Use when working with kalodata integrations.
  `api` `integrations` `kalodata` `notion` `slack`

- [kalodata-monitor](../integrations/kalodata/monitor/) — Use when scheduled research runs with auto-alerts for NEW viral products. Runs on configurable schedule (hourly/daily/weekly), detects new products by comparing with previous runs, alerts on revenue threshold crossings, and sends notifications via Slack webhook. Use when working with kalodata monitor.
  `api` `integrations` `kalodata` `monitor` `slack`

- [kalodata-product-research](../integrations/kalodata/product-research/) — Use when query and analyze TikTok Shop products by category with intelligent filtering, sorting, and AI-powered research goal detection. Use when researching trending products, finding emerging winners, analyzing competition, or building product intelligence reports.
  `api` `integrations` `kalodata` `product` `research`

- [kalodata-research-automation](../integrations/kalodata/research-automation/) — Use when end-to-end competitive analysis automation that combines product research, video analysis, and storyboard extraction into a single workflow. Accepts product search criteria and returns complete competitive analysis with viral product insights, video breakdowns, and content replication guides. Use when working with kalodata research automation.
  `api` `integrations` `kalodata` `research` `third-party`

- [kalodata-storyboard-extract](../integrations/kalodata/storyboard-extract/) — Use when extracting AI-generated storyboards from viral TikTok Shop videos, including scene breakdowns, visual descriptions, camera work analysis, and auto-generating content ideas for replication.
  `api` `extract` `integrations` `kalodata` `storyboard`

- [kalodata-video-analysis](../integrations/kalodata/video-analysis/) — Use when get videos associated with products, extract video metadata, get downloadable video URLs, and identify top-performing videos for competitive analysis. Use when analyzing video marketing strategies, finding best-performing creative assets, or building video intelligence reports.
  `api` `integrations` `kalodata` `third-party` `video`

- [langchain-skills](../integrations/langchain-skills/) — Use when building agents with LangChain, LangGraph, or Deep Agents. 21 skills covering ecosystem primer, quickstarts, Deep Agents (memory, orchestration, managed), LangChain (fundamentals, middleware, RAG), LangGraph (fundamentals, persistence, CLI, human-in-the-loop), evaluation (Harbor), and utilities (swarm).
  `langchain` `langgraph` `deep-agents` `agent-engineering` `harbor-evaluation`

- [linear-api](../integrations/linear-api/) — Use when linear API integration — issue tracking, project management, cycle planning, team workflows via GraphQL API. Use when working with linear api.
  `api` `graphql` `integrations` `linear` `third-party`

- [notion-integration](../integrations/notion-integration/) — Use when notion Automation Hub — API, Database, and Page management for knowledge bases, project trackers, and content systems. Monetize through workspace automation-as-a-service.
  `api` `automation` `integrations` `notion` `third-party`

- [oh-my-opencode](../integrations/oh-my-opencode/) — Use when working with OpenCode AI coding agent and oh-my-opencode harness to install, configure, and leverage its advanced features including Sisyphus, Hephaestus, Oracle, Librarian, and Explore agents
  `ai-agent` `api` `integrations` `opencode` `third-party`

- [oh-my-opencode-agents](../integrations/oh-my-opencode/oh-my-opencode-agents/) — Use when deep dive into each oh-my-opencode agent - Sisyphus, Hephaestus, Oracle, Librarian, Explore - their characteristics, use cases, and when to use each. Use when working with oh my opencode agents.
  `agents` `ai-agent` `api` `integrations` `opencode`

- [oh-my-opencode-configuration](../integrations/oh-my-opencode/oh-my-opencode-configuration/) — Use when comprehensive configuration guide for oh-my-opencode including agent settings, MCP servers, hooks, categories, and advanced options. Use when working with oh my opencode configuration.
  `ai-agent` `api` `configuration` `integrations` `opencode`

- [oh-my-opencode-features](../integrations/oh-my-opencode/oh-my-opencode-features/) — Use when complete reference of all oh-my-opencode features including agents, tools, MCPs, hooks, workflow automation, and productivity enhancements. Use when working with oh my opencode features.
  `ai-agent` `api` `features` `integrations` `opencode`

- [oh-my-opencode-installation](../integrations/oh-my-opencode/oh-my-opencode-installation/) — Use when smart installation and configuration for OpenCode with oh-my-opencode harness - detects existing installation and only installs if needed. Use when working with oh my opencode installation.
  `api` `installation` `integrations` `opencode` `third-party`

- [oh-my-opencode-usage](../integrations/oh-my-opencode/oh-my-opencode-usage/) — Use when daily usage patterns for oh-my-opencode including workflow commands, session management, agent invocation, and productivity tips. Use when working with oh my opencode usage.
  `ai-agent` `api` `integrations` `opencode` `third-party`

- [slack](../integrations/slack/) — Use when slack Automation Hub — Bot, Notifier, and Slash Commands for team communication, DevOps alerts, and workflow automation. Monetize through integration-as-a-service.
  `api` `automation` `bot` `integrations` `notifications`

- [storage-mcp](../integrations/storage-mcp/) — Use when MCP servers for cloud storage. Connect AI agents to S3, Google Drive, Dropbox, and file storage for automated backup, sync, and management.
  `ai-agent` `api` `integrations` `mcp` `storage`

- [stripe-integration](../integrations/stripe-integration/) — Use when integrate Stripe for payments, subscriptions, invoicing, and billing. Handle checkout sessions, webhooks, customer management, and payment method handling. Use when integrateing stripe for payments, subscriptions, invoicing, and billing. handle checkout.
  `payments` `stripe` `billing` `subscriptions` `checkout`

- [webhook-patterns](../integrations/webhook-patterns/) — Use when webhook design and handling — signature verification, retry logic, idempotency, event routing, testing. Use when working with webhook patterns.
  `api` `integrations` `patterns` `testing` `third-party`

### Marketing (marketing/)

_Total: 46 skills_

Browse in [`marketing/_index.md`](../marketing/_index.md).

- [ad-creative](../marketing/ad-creative/) — Use when ad creative production — visual briefs, copy variations, and A/B testing frameworks for performance advertising. Use when working with ad creative.
  `creative` `growth` `marketing` `seo` `testing`

- [adcp-advertising](../marketing/adcp-advertising/) — Use when automating ad campaigns via AdCP protocol — creating ads, buying media, managing budgets, and optimizing performance across display, video, CTV, and social channels.
  `adcp` `advertising` `growth` `marketing` `seo`

- [ads-manager](../marketing/ads-manager/) — Use when research trending ads, analyze competitor strategies, and clone successful ad patterns using integrated MCP servers. Use when working with ads manager.
  `advertising` `competitive-analysis` `marketing` `mcp` `google-ads`

- [affiliate-manager](../marketing/affiliate-manager/) — Use when automated discovery of affiliate programs, partnership opportunities, and cross-promotion deals with outreach, commission tracking, and placement optimization
  `affiliate` `growth` `manager` `marketing` `seo`

- [affiliate-marketing](../marketing/affiliate-marketing/) — Use when AI-powered affiliate marketing automation. Research products, generate content, optimize conversions, and build passive income through automated affiliate campaigns.
  `affiliate` `growth` `marketing` `seo`

- [ai-content-agency-v2](../marketing/ai-content-agency-v2/) — Use when 9-workflow, 6-phase AI content agency blueprint — generates ads, videos, images, and landing pages from product info using LLM ideation through multi-provider rendering.
  `agency` `content` `growth` `marketing` `seo`

- [ai-digital-products](../marketing/ai-digital-products/) — Use when creating and selling AI-powered digital products. Build templates, prompt libraries, workflows, and Notion systems. Generate $500-5K/month passive income.
  `digital` `growth` `marketing` `notion` `products`

- [ai-seo](../marketing/ai-seo/) — Use when optimize for AI search engines — Perplexity, ChatGPT Search, Google AI Overviews, answer engine optimization. Use when adapting SEO strategy for AI-powered search, optimizing for featured snippets, or building AI-friendly content.
  `growth` `marketing` `seo` `money`

- [analytics-dashboard](../marketing/analytics-dashboard/) — Use when tracking performance across all platforms. Monitor social media metrics, ad performance, website analytics, and revenue. Generate automated reports and identify trends for data-driven decisions.
  `analytics` `dashboard` `growth` `marketing` `seo`

- [build-in-public](../marketing/build-in-public/) — Use when document and share your startup journey, revenue, and learnings on social media. Build audience, attract customers, and find co-founders through transparent sharing. Use when working with build in public.
  `build` `growth` `marketing` `public` `seo`

- [buzzer-engagement-army](../marketing/buzzer-engagement-army/) — Use when multi-account engagement booster across TikTok, Instagram, and Facebook — automates likes, comments, and warmup schedules to beat algorithm suppression on new posts.
  `army` `buzzer` `engagement` `growth` `marketing`

- [canva](../marketing/canva/) — Use when creating, exporting, and managing Canva designs via the Connect API. Generate social posts, carousels, and graphics programmatically.
  `api` `canva` `growth` `marketing` `seo`

- [churn-prevention](../marketing/churn-prevention/) — Use when retention messaging, cancellation flows, win-back campaigns, and customer health scoring. Use when reducing churn rates, designing retention campaigns, or implementing cancellation flows.
  `churn` `growth` `marketing` `prevention` `seo`

- [cold-email](../marketing/cold-email/) — Use when outbound email with personalization, deliverability optimization, follow-up sequences, and compliance. Use when building cold email campaigns, improving email deliverability, or designing outreach sequences.
  `cold` `compliance` `email` `growth` `marketing`

- [competitor-alternatives](../marketing/competitor-alternatives/) — Use when competitive comparison page strategy — alternative to pages, positioning, differentiation messaging. Use when creating competitive positioning content.
  `alternatives` `competitor` `growth` `marketing` `seo`

- [content-analytics-engine](../marketing/content-analytics-engine/) — Use when collecting content performance data from PostBridge API and generating daily/weekly reports tracking the full revenue funnel — views, engagement, clicks, and sales.
  `analytics` `api` `content` `engine` `growth`

- [content-creator](../marketing/content-creator/) — Use when generating multi-platform content via browser automation - social media, blogs, articles, video scripts, and images.
  `content` `creator` `growth` `marketing` `seo`

- [content-scheduler](../marketing/content-scheduler/) — Use when schedule and manage content publishing across platforms with Notion calendar. Use when scheduleing and manage content publishing across platforms with notion calendar.
  `content` `growth` `marketing` `notion` `scheduler`

- [ecommerce-seo](../marketing/ecommerce-seo/) — Use when optimizing e-commerce stores for search engines. Focus on faceted navigation, product schema, variant canonicalization, and crawl budget management for large catalogs.
  `growth` `ecommerce` `marketing` `seo` `money`

- [email-marketing](../marketing/email-marketing/) — Use when creating and sending email campaigns, newsletters, and drip sequences. Build email lists, design templates, automate follow-ups, and track email performance for customer nurturing.
  `email` `growth` `marketing` `seo`

- [email-sequences](../marketing/email-sequences/) — Automated email sequence design — welcome series, nurture funnels, re-engagement, transactional flows. Use when building email automation systems.
  `email` `growth` `marketing` `sequences` `money`

- [growth-engine](../marketing/growth-engine/) — Use when autonomous marketing experiment framework — design A/B tests, score hypotheses with ICE, validate results with statistical significance, and run automated optimization loops.
  `engine` `growth` `marketing` `seo` `money`

- [influencer-outreach](../marketing/influencer-outreach/) — Use when running influencer and creator campaigns end-to-end — discovery, vetting, outreach, negotiation, brief, tracking — across Instagram, TikTok, YouTube, LinkedIn, and other public platforms. Use when relevant to launch, UGC, affiliate, or sponsorship work.
  `influencer` `marketing` `outreach` `creator` `partnership`

- [international-seo](../marketing/international-seo/) — Use when implementing and auditing international SEO strategies for multi-regional or multi-lingual websites. Use for hreflang reciprocity audits, regional URL structure planning, and preventing duplicate content across locales.
  `growth` `marketing` `seo` `money` `internationalization`

- [launch-strategy](../marketing/launch-strategy/) — Use when go-to-market planning — launch sequencing, channel strategy, audience building, PR outreach. Use when planning product launches, building launch checklists, or coordinating multi-channel campaigns.
  `growth` `launch` `marketing` `seo` `strategy`

- [lead-magnets](../marketing/lead-magnets/) — Use when lead magnet design and creation — ebooks, templates, calculators, quizzes matched to audience intent. Use when building lead generation funnels.
  `growth` `lead` `magnets` `marketing` `money`

- [lynk](../marketing/lynk/) — Use when lYNK - Complete Affiliate Link Management with Browser Automation. Use when relevant to this domain.
  `growth` `lynk` `marketing` `seo`

- [market-research](../marketing/market-research/) — Use when conduct market research, competitive analysis, and industry insights with Exa and Firecrawl. Use when conducting market research, competitive analysis, and industry insights with exa.
  `growth` `market` `marketing` `research` `seo`

- [marketing-ops](../marketing/ops/) — Use when > Complete AI-powered marketing & sales operating system for solo founders. Covers the full revenue lifecycle: customer research, content creation, SEO/GEO/SMO optimization, paid ads, email sequences, sales enablement, CRO, pricing, retention, analytics, automation, and global expansion. Includes stage-based playbooks ($0→$100K MRR), AI agent orchestration, PLG frameworks, Indonesia e-commerce, and decision-making infrastructure.
  `ai-agent` `email` `growth` `marketing` `ops`

- [marketing-strategy](../marketing/strategy/) — Use when doing social media automation, content scheduling, analytics tracking, and campaign management.
  `growth` `marketing` `seo` `social-media` `strategy`

- [paid-ads](../marketing/paid-ads/) — Use when paid advertising for Google, Meta, LinkedIn — ad copy, audience targeting, budget optimization, conversion tracking. Use when setting up ad campaigns, optimizing ad spend, or designing ad creative.
  `ads` `growth` `marketing` `paid` `money`

- [pricing-strategy](../marketing/pricing-strategy/) — Use when pricing page design, tier structuring, anchoring psychology, conversion optimization. Use when designing pricing pages, setting up tier structures, or optimizing pricing conversion rates.
  `growth` `marketing` `pricing` `seo` `strategy`

- [referral-program](../marketing/referral-program/) — Use when referral program design and automation — incentive structures, tracking, viral loops, reward fulfillment. Use when building referral or affiliate programs. Use when working with referral program.
  `growth` `marketing` `program` `referral` `seo`

- [role-growth-marketer](../marketing/role-growth-marketer/) — Use when orchestrating data-driven growth marketing, programmatic SEO, paid ad acquisition, outbound cold email funnels, full-funnel content analytics, and hypothesis-driven A/B experimentation.
  `growth` `marketing` `growth-marketing` `seo` `paid-ads`

- [schema-markup](../marketing/schema-markup/) — Use when structured data markup for rich results and AI search visibility — JSON-LD, FAQ, HowTo, Product schemas. Use when implementing structured data for SEO. Use when working with schema markup.
  `growth` `marketing` `markup` `schema` `seo`

- [seo-auditor](../marketing/seo-auditor/) — Use when auditing and optimizing websites for search engines. Conducting technical SEO audits, tracking keyword rankings, analyzing competitor SEO, monitoring backlink profiles, optimizing existing content, improving local SEO visibility, and generating client-ready SEO reports.
  `auditor` `growth` `marketing` `monitoring` `seo`

- [seo-drift](../marketing/seo-drift/) — Use when checking SEO regressions before and after deployments or tracking page-state changes over time. Capture approved baselines, compare titles, canonical URLs, robots directives, headings, structured data, status and optional performance evidence, then retain append-only SQLite history.
  `seo` `drift` `monitoring` `page-state` `regression`

- [seo-optimizer](../marketing/seo-optimizer/) — Use when optimizing content for search engines. Perform keyword research, analyze on-page SEO, track rankings, audit technical SEO, and improve organic visibility for sustainable traffic growth.
  `growth` `marketing` `optimizer` `money` `seo`

- [shopee-optimizer](../marketing/shopee-optimizer/) — Use when shopee product management automation - listings, pricing, inventory, and order processing. Use when managing Shopee product listings, automating price adjustments based on competitors, syncing inventory across variants, processing orders with templates, tracking analytics, generating SEO-optimized content, or bulk uploading products from CSV files.
  `growth` `marketing` `optimizer` `seo` `shopee`

- [social-growth](../marketing/social-growth/) — Use when mark Zuckerberg's approach to building massive social platforms through network effects and rapid iteration. Use when working with social growth.
  `api` `growth` `marketing` `seo` `social`

- [social-media-engagement](../marketing/social-media-engagement/) — Use when automating social media engagement activities including liking, commenting, following, unfollowing, DMing, and replying. Build audience and increase reach across X, Instagram, TikTok, and LinkedIn.
  `engagement` `growth` `marketing` `media` `seo`

- [social-media-upload](../marketing/social-media-upload/) — Use when distribute content across multiple social media platforms (X, Instagram, TikTok, LinkedIn, Facebook, YouTube). Upload images, videos, and text with platform-specific optimization. Use when working with social media upload.
  `growth` `marketing` `media` `seo` `social`

- [stripe-revenue-bot](../marketing/stripe-revenue-bot/) — Use when automating posting your Stripe revenue milestones to Twitter/X. Build trust through transparency, attract customers, and join the "build in public" movement.
  `bot` `growth` `marketing` `revenue` `seo`

- [tiktok-marketing](../marketing/tiktok-marketing/) — Use when tikTok marketing automation for the Indonesian market — content upload, carousel creation, engagement, and account management.
  `tiktok` `social-media` `marketing` `content` `automation`

- [twitter-automation](../marketing/twitter-automation/) — Use when automating Twitter/X presence with AI-powered posting, engagement, and growth. Schedule posts, auto-reply, track analytics, and build audience on autopilot.
  `automation` `growth` `marketing` `seo` `twitter`

- [viral-marketing](../marketing/viral-marketing/) — Use when gary Vaynerchuk's content machine approach - producing high-volume, authentic content across all platforms. Use when working with viral marketing.
  `growth` `marketing` `seo` `viral`

### Mcp (mcp/)

_Total: 17 skills_

Browse in [`mcp/_index.md`](../mcp/_index.md).

- [agent-reach](../mcp/servers/agent-reach/) — Use when universal internet scraper for AI agents. Read and search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu, LinkedIn, V2EX, RSS, web pages. Zero API fees. Use when agents need real-time social media data, content research, or trend monitoring.
  `agent` `ai-agent` `api` `github` `mcp-server`

- [clients](../mcp/clients/) — Use when model Context Protocol client hub — connect AI agents to any MCP server for tool discovery, invocation, and ecosystem management. Use when working with MCP clients, discovering MCP servers, or building MCP-based toolchains.
  `mcp` `model-context-protocol` `client` `discover` `tool-integration`

- [codebase-memory-mcp](../mcp/servers/codebase-memory-mcp/) — Use when index codebases into a persistent knowledge graph for structural code queries, call-chain tracing, and semantic search. Use when navigating unfamiliar repos, understanding architecture, or exploring large codebases.
  `codebase` `mcp` `mcp-server` `memory` `model-context-protocol`

- [ffmpeg-mcp](../mcp/servers/ffmpeg-mcp/) — Use when exposing FFmpeg/FFprobe operations as MCP tools so a coding agent can inspect, cut, join, transcode, extract audio, thumbnail, and normalize media without ad hoc shell commands. Local only — no API keys, no cloud.
  `mcp` `mcp-server` `model-context-protocol` `ffmpeg` `ffprobe`

- [github-mcp](../mcp/servers/github-mcp/) — Use when mCP server for GitHub automation. Manage repos, issues, PRs, and workflows through the Model Context Protocol. Use when working with github mcp.
  `github` `mcp` `mcp-server` `model-context-protocol` `tool-integration`

- [health-vietnam-mcp](../mcp/servers/health-vietnam-mcp/) — Use when querying evidence-based medical reference guides, interpreting lab results, or running WHO Asia-Pacific clinical and nutrition calculators via a zero-auth Streamable HTTP MCP server.
  `mcp` `mcp-server` `model-context-protocol` `healthcare` `clinical-calculators`

- [linear-mcp](../mcp/servers/linear-mcp/) — Use when linear Mcp. Use when working with linear mcp in mcp domain.
  `linear` `mcp` `mcp-server` `model-context-protocol` `tool-integration`

- [mcp-client](../mcp/clients/mcp-client/) — Use when generic MCP client implementation for connecting to any Model Context Protocol server with standardized tool access. Use when working with mcp client.
  `client` `mcp` `mcp-server` `model-context-protocol` `tool-integration`

- [mcp-discover](../mcp/clients/mcp-discover/) — Use when discover and connect to MCP servers automatically. Browse available tools and register new server endpoints. Use when working with mcp discover.
  `discover` `mcp` `mcp-server` `model-context-protocol` `tool-integration`

- [mcp-server-builder](../mcp/servers/mcp-server-builder/) — Use when creating MCP (Model Context Protocol) servers for any API or service. Auto-generate tools, resources, and prompts that any AI agent can use.
  `ai-agent` `api` `builder` `mcp` `mcp-server`

- [memory-knowledge-graph](../mcp/memory-knowledge-graph/) — Use when knowledge graph-based persistent memory for AI agents — entities, relations, and semantic retrieval. Use when working with memory knowledge graph.
  `ai-agent` `graph` `knowledge` `mcp-server` `memory`

- [notion-mcp](../mcp/servers/notion-mcp/) — Use when MCP server for Notion databases. Query pages, manage databases, and automate Notion workflows via standardized protocol.
  `mcp` `mcp-server` `model-context-protocol` `notion` `tool-integration`

- [resend-mcp](../mcp/servers/resend-mcp/) — Use when resend Mcp. Use when working with resend mcp in mcp domain.
  `mcp` `mcp-server` `model-context-protocol` `resend` `tool-integration`

- [sequential-thinking](../mcp/sequential-thinking/) — Use when dynamic problem-solving through thought sequences — iterative reasoning, hypothesis testing, and solution refinement. Use when working with sequential thinking.
  `mcp-server` `model-context-protocol` `sequential` `testing` `thinking`

- [slack-mcp](../mcp/servers/slack-mcp/) — Use when MCP server for Slack integration. Send messages, manage channels, and automate Slack workflows via standardized protocol.
  `mcp` `mcp-server` `model-context-protocol` `slack` `tool-integration`

- [stripe-mcp](../mcp/servers/stripe-mcp/) — Use when mCP server for Stripe payments. Process payments, manage subscriptions, and handle billing via standardized protocol. Use when working with stripe mcp.
  `mcp` `mcp-server` `model-context-protocol` `stripe` `tool-integration`

- [supabase-mcp](../mcp/servers/supabase-mcp/) — Use when mCP server for Supabase databases. Query tables, manage auth, and handle storage through standardized protocol. Use when working with supabase mcp.
  `mcp` `mcp-server` `model-context-protocol` `supabase` `tool-integration`

### Meta (meta/)

_Total: 14 skills_

Browse in [`meta/_index.md`](../meta/_index.md).

- [auto-evolve](../meta/auto-evolve/) — Use when continuously monitors system performance identifies improvement opportunities and orchestrates find-skills and create-skills to autonomously evolve capabilities. The brain of the self-evolving system. Use when working with auto evolve.
  `auto` `evolve` `meta-learning` `self-improvement` `skill-evolution`

- [auto-learner](../meta/auto-learner/) — Use when autonomous learning from execution data. Skills improve themselves by identifying patterns in successful vs failed executions without human intervention. Use when working with auto learner.
  `auto` `learner` `meta-learning` `self-improvement` `skill-evolution`

- [create-skills](../meta/create-skills/) — Use when the system identifies a skill gap and needs to autonomously generate a new skill to fill it. Works with find-skills to ensure no duplicates.
  `create` `meta-learning` `self-improvement` `skill-evolution` `skills`

- [data](../meta/data/) — Use when raw data storage layer for 1ai-skills. Provides structured data persistence, query interface, and data pipeline support for skill operations. history. Use when working with data.
  `data` `meta-learning` `self-improvement` `skill-evolution`

- [eval-harness](../meta/eval-harness/) — Use when setting up eval-driven development (EDD) for AI-assisted workflows, defining pass/fail criteria for agent task completion, measuring reliability with pass@k metrics, creating regression suites for prompt or agent changes, or benchmarking performance across model versions.
  `evaluation` `edd` `benchmarking` `regression-testing` `pass-at-k`

- [feedback-collector](../meta/feedback-collector/) — Use when collect, analyze, and route feedback from users and systems. Turn feedback into actionable improvement signals. Use when working with feedback collector.
  `collector` `feedback` `meta-learning` `self-improvement` `skill-evolution`

- [hooks-setup](../meta/hooks-setup/) — Use when user says "install hooks", "setup hooks", "hooks setup", "configure hooks", "/hooks-setup". Installs and configures 1ai-skills auto-evolve hooks for Claude Code.
  `hooks` `meta-learning` `self-improvement` `setup` `skill-evolution`

- [improvement-generator](../meta/improvement-generator/) — Use when generating specific, actionable improvements for skills based on performance data and feedback. Create improvement plans, not just identify problems.
  `generator` `improvement` `meta-learning` `self-improvement` `skill-evolution`

- [meta-find-skills](../meta/find-skills/) — Use when automatically discover evaluate and activate community skills when local skills dont cover user needs Includes credibility scoring and safety checks for complete self-sufficiency
  `find` `meta` `meta-learning` `self-improvement` `skill-evolution`

- [meta-skill-datastore](../meta/skill-datastore/) — Use when centralized database for meta-skill operations. Stores performance metrics, feedback, patterns, and skill evolution history. Use when working with meta skill datastore.
  `datastore` `meta` `meta-learning` `self-improvement` `skill`

- [pattern-recognition](../meta/pattern-recognition/) — Use when identify patterns in skill execution, errors, and successes. Recognize when situations match previous patterns and apply learned solutions. Use when working with pattern recognition.
  `meta-learning` `pattern` `recognition` `self-improvement` `skill-evolution`

- [performance-monitor](../meta/performance-monitor/) — Use when track and analyze skill execution performance. Measure latency, success rates, accuracy, and resource usage for continuous improvement. Use when tracking and analyze skill execution performance. measure latency, success rates,.
  `meta-learning` `monitor` `performance` `self-improvement` `skill-evolution`

- [self-assessment](../meta/self-assessment/) — Use when skills evaluate their own performance, capabilities, and limitations. Honest self-reflection drives improvement. Use when working with self assessment.
  `assessment` `meta-learning` `self` `self-improvement` `skill-evolution`

- [skill-evolution-engine](../meta/skill-evolution-engine/) — Use when self-improving skill system that auto-extracts patterns from sessions into reusable skills with confidence scoring, skill versioning, import/export, and continuous improvement loops. Use. Use when working with skill evolution engine.
  `self-improvement` `skill-evolution` `confidence-scoring` `continuous-learning` `stocktake`

### Mindset (mindset/)

_Total: 55 skills_

Browse in [`mindset/_index.md`](../mindset/_index.md).

- [active-listening](../mindset/active-listening/) — Use when master active listening through the HEAR model, reflective listening, and questioning techniques. Use when coaching, resolving conflicts, or building trust.
  `active` `listening` `mindset` `personal-development` `soft-skills`

- [audit](../mindset/ponytail/audit/) — Use when auditing repo for over-engineering. Ranked list of what to delete, simplify, or replace with stdlib or native features.
  `audit` `mindset` `ponytail` `simplification`

- [business-model-canvas](../mindset/business-model-canvas/) — Use when design and analyze business models using the 9 building blocks of the Business Model Canvas. Use when launching, pivoting, or evaluating a business.
  `business` `canvas` `mindset` `model` `personal-development`

- [change-management](../mindset/change-management/) — Use when lead organizational change using Kotter's 8-step model, ADKAR framework, and stakeholder analysis. Use when rolling out major initiatives or transformations.
  `change` `management` `mindset` `personal-development` `soft-skills`

- [competitive-strategy](../mindset/competitive-strategy/) — Use when analyze competitors using Porter's Five Forces, positioning maps, and competitive response frameworks. Use when assessing market position or strategic threats.
  `competitive` `mindset` `personal-development` `soft-skills` `strategy`

- [conflict-resolution](../mindset/conflict-resolution/) — Use when resolve interpersonal and team conflicts using mediation techniques, non-violent communication, and de-escalation. Use when tensions arise between individuals or groups.
  `conflict` `mindset` `personal-development` `resolution` `soft-skills`

- [crisis-management](../mindset/crisis-management/) — Use when respond to crises using incident command structure, stakeholder communication, and recovery planning. Use during security breaches, PR disasters, or operational failures.
  `crisis` `mindset` `personal-development` `soft-skills`

- [critical-thinking](../mindset/critical-thinking/) — Use when critical thinking applied to money-making — diagnose starting position, evaluate opportunities by expected value, and execute proven income-generating strategies without asking permission.
  `critical` `mindset` `money` `business` `economics`

- [cross-cultural-communication](../mindset/cross-cultural-communication/) — Use when navigate cross-cultural communication using Hofstede's dimensions, high/low-context awareness, and async norms.
  `communication` `cross` `cultural` `mindset` `personal-development`

- [debt](../mindset/ponytail/debt/) — Use when harvest ponytail shortcut comments into one debt ledger so deferrals get tracked instead of forgotten.
  `debt` `mindset` `ponytail` `tracking`

- [decision-frameworks](../mindset/decision-frameworks/) — Use when apply structured decision frameworks like RICE, ICE, weighted scoring, and pre-mortem analysis. Use when prioritizing features, evaluating options, or making high-stakes decisions.
  `decision` `frameworks` `mindset` `personal-development` `soft-skills`

- [decision-making](../mindset/decision-making/) — Use when make sound decisions under uncertainty using frameworks like RICE, weighted matrix, decision trees, and pre-mortems.
  `decision` `making` `mindset` `personal-development` `soft-skills`

- [design-thinking](../mindset/design-thinking/) — Use when solve complex problems through empathy, ideation, prototyping, and testing. Use when tackling ambiguous challenges with user-centered approaches.
  `design` `mindset` `personal-development` `soft-skills` `testing`

- [difficult-conversations](../mindset/difficult-conversations/) — Use when navigate hard talks like feedback, disagreements, and terminations using SBI, DESC, and the 3-conversations framework. Use when delivering bad news or addressing conflict.
  `conversations` `difficult` `mindset` `personal-development` `soft-skills`

- [email-mastery](../mindset/email-mastery/) — Use when write effective professional emails using AIDA framework, subject line formulas, and follow-up cadences. Use when crafting cold outreach, negotiation emails, or follow-ups. Use when writeing effective professional emails using aida framework, subject line formulas,.
  `email` `mastery` `mindset` `personal-development` `soft-skills`

- [emotional-intelligence](../mindset/emotional-intelligence/) — Use when build self-awareness, empathy, and social skills using the EQ model. Use when improving relationships, communication, or leadership effectiveness.
  `emotional` `intelligence` `mindset` `personal-development` `social-media`

- [execution](../mindset/execution/) — Use when ship projects reliably using goal-setting, progress tracking, and accountability. Use when moving from planning to delivery.
  `execution` `mindset` `personal-development` `soft-skills`

- [executive-presence](../mindset/executive-presence/) — Use when command rooms, communicate with gravitas, and project confidence. Covers body language, vocal tonality, storytelling, and handling pressure.
  `executive` `mindset` `personal-development` `presence` `soft-skills`

- [financial-literacy](../mindset/financial-literacy/) — Use when manage personal and business finances including budgeting, cash flow, financial statements, and basic FP&A. Use when manageing personal and business finances including budgeting, cash flow, financial.
  `financial` `literacy` `mindset` `personal-development` `soft-skills`

- [first-principles-thinking](../mindset/first-principles-thinking/) — Use when decompose problems to fundamental truths using Musk's method. Use when challenging assumptions, solving novel problems, or questioning conventional approaches.
  `first` `mindset` `personal-development` `principles` `soft-skills`

- [fundraising](../mindset/fundraising/) — Use when pitch investors using 10-slide deck structure, understand term sheets, and manage investor relations. Use when raising capital.
  `api` `fundraising` `mindset` `personal-development` `soft-skills`

- [habit-formation](../mindset/habit-formation/) — Use when build and maintain habits using cue-routine-reward loops, habit stacking, and environment design. Use when creating new routines or breaking old patterns.
  `formation` `habit` `mindset` `personal-development` `soft-skills`

- [help](../mindset/ponytail/help/) — Use when quick reference for ponytail modes, skills, and commands. One-shot display.
  `help` `mindset` `ponytail` `reference`

- [hiring-playbook](../mindset/hiring-playbook/) — Use when design jobs, source candidates, run structured interviews, and onboard effectively. Use when hiring for any role.
  `hiring` `mindset` `personal-development` `playbook` `soft-skills`

- [influence-without-authority](../mindset/influence-without-authority/) — Use when gain buy-in from peers, stakeholders, and executives when you lack direct authority. Covers reciprocity, social proof, and coalition building.
  `authority` `influence` `mindset` `personal-development` `social-media`

- [leadership-essentials](../mindset/leadership-essentials/) — Use when lead teams through vision-setting, decision-making, delegation, and accountability. Use when stepping into a leadership role or improving team performance.
  `essentials` `leadership` `mindset` `personal-development` `soft-skills`

- [mental-models](../mindset/mental-models/) — Use when apply 20+ mental models for better decision-making including Circle of Competence, Inversion, Second-Order Thinking, and Margin of Safety.
  `mental` `mindset` `models` `personal-development` `soft-skills`

- [mindfulness](../mindset/mindfulness/) — Use when practice presence, reduce stress, and improve focus through meditation and awareness techniques. Use daily for mental clarity and emotional regulation.
  `mindfulness` `mindset` `personal-development` `soft-skills`

- [negotiation-mastery](../mindset/negotiation-mastery/) — Use when master negotiation through BATNA analysis, anchoring, and tactical empathy. Use when negotiating deals, resolving conflicts, or structuring agreements.
  `mastery` `mindset` `negotiation` `personal-development` `soft-skills`

- [negotiation-skill](../mindset/negotiation-skill/) — Use when preparing for, conducting, and closing negotiations. Covers separate personalities, interests, needs, BATNA, ZOPA, and effective communication tactics.
  `mindset` `negotiation` `personal-development` `rest-api` `skill`

- [networking](../mindset/networking/) — Use when build and maintain professional relationships through strategic outreach, events, and follow-up. Use when expanding your professional network or finding opportunities.
  `mindset` `networking` `personal-development` `soft-skills`

- [partnership-development](../mindset/partnership-development/) — Use when find partners, structure deals, manage co-marketing, and revenue sharing. Use when building strategic alliances or channel partnerships.
  `development` `mindset` `partnership` `personal-development` `soft-skills`

- [personal-productivity](../mindset/personal-productivity/) — Use when manage time, energy, and focus using GTD, Eisenhower Matrix, time blocking, and deep work. Use when optimizing personal effectiveness.
  `mindset` `personal` `personal-development` `productivity` `soft-skills`

- [persuasion-influence](../mindset/persuasion-influence/) — Use when apply Cialdini's 6 principles of influence ethically in business contexts. Use when pitching, selling, or driving adoption without formal authority.
  `influence` `mindset` `personal-development` `persuasion` `soft-skills`

- [ponytail](../mindset/ponytail/) — Use when lazy senior dev mode. Four disciplined mindsets — audit, debt, help, review — that cut complexity, track deferrals, surface reference, and catch over-engineering. Forces YAGNI, stdlib first, no unrequested abstractions.
  `mindset` `personal-development` `ponytail` `soft-skills` `audit`

- [presentation-design](../mindset/presentation-design/) — Use when design persuasive presentations using the 10/20/30 rule, slide anatomy principles, and storytelling arcs. Use when creating decks or keynotes. Use when designing persuasive presentations using the 10/20/30 rule, slide anatomy principles,.
  `design` `mindset` `personal-development` `presentation` `soft-skills`

- [pricing-frameworks](../mindset/pricing-frameworks/) — Use when set prices using value-based, cost-plus, competitive, and subscription models. Includes tiering, anchoring, discounts, and pricing experiments.
  `frameworks` `mindset` `personal-development` `pricing` `soft-skills`

- [probabilistic-thinking](../mindset/probabilistic-thinking/) — Use when apply Bayesian updating, base rates, and expected value to decision-making. Use when reasoning under uncertainty or evaluating risks.
  `mindset` `personal-development` `probabilistic` `soft-skills` `thinking`

- [product-market-fit](../mindset/product-market-fit/) — Use when find and measure product-market fit using surveys, NPS, retention cohorts, and the Mom Test. Use when validating a product's viability.
  `fit` `market` `mindset` `personal-development` `product`

- [public-speaking](../mindset/public-speaking/) — Use when deliver engaging talks and presentations using narrative structure, audience analysis, and stage presence techniques.
  `mindset` `personal-development` `public` `soft-skills` `speaking`

- [remote-work](../mindset/remote-work/) — Use when work effectively remotely including async communication, documentation, video meetings, and self-management in distributed teams.
  `mindset` `personal-development` `remote` `soft-skills` `video`

- [resilience](../mindset/resilience/) — Use when build mental toughness, recover from setbacks, and adapt to change. Use when navigating failure, crisis, or high-pressure environments.
  `mindset` `personal-development` `resilience` `soft-skills`

- [review](../mindset/ponytail/review/) — Use when reviewing a diff for over-engineering. Finds what to delete — reinvented stdlib, needless deps, speculative abstractions.
  `review` `mindset` `ponytail` `simplification`

- [root-cause-analysis](../mindset/root-cause-analysis/) — Use when diagnose root causes using 5 Whys, fishbone diagrams, fault trees, and Pareto analysis. Use when troubleshooting recurring problems or post-incident analysis.
  `cause` `mindset` `personal-development` `root` `soft-skills`

- [scenario-planning](../mindset/scenario-planning/) — Use when plan for uncertainty using best/worst/likely scenarios, war-gaming, and trigger-based pivots. Use when facing high uncertainty or preparing for strategic decisions.
  `mindset` `personal-development` `planning` `scenario` `soft-skills`

- [servant-leadership](../mindset/servant-leadership/) — Use when lead by serving using Greenleaf's 10 characteristics. Use when empowering teams, removing obstacles, or building trust-based leadership.
  `leadership` `mindset` `personal-development` `servant` `soft-skills`

- [stakeholder-management](../mindset/stakeholder-management/) — Use when map, engage, and align stakeholders using the power-interest grid, RACI matrix, and communication plans. Use when navigating complex projects or organizational politics.
  `mindset` `personal-development` `rest-api` `soft-skills` `stakeholder`

- [storytelling-frameworks](../mindset/storytelling-frameworks/) — Use when structure narratives for pitches, content, and communication using Hero's Journey, Before-After-Bridge, and Pixar pitch templates.
  `frameworks` `mindset` `personal-development` `soft-skills` `storytelling`

- [strategic-planning](../mindset/strategic-planning/) — Use when set strategy using OKRs, roadmaps, quarterly planning, and review cadences. Use when defining direction or aligning teams on goals.
  `mindset` `personal-development` `planning` `soft-skills` `strategic`

- [stress-management](../mindset/stress-management/) — Use when manage stress through breathing techniques, exercise, sleep hygiene, and cognitive reframing. Use when overwhelmed or at risk of burnout.
  `management` `mindset` `personal-development` `soft-skills` `stress`

- [systems-thinking](../mindset/systems-thinking/) — Use when understand feedback loops, leverage points, and system archetypes to solve complex problems. Use when addressing recurring issues or unintended consequences.
  `mindset` `personal-development` `soft-skills` `systems` `thinking`

- [team-management](../mindset/team-management/) — Use when manage teams through 1:1s, feedback (SBI model), delegation (70% rule), and performance reviews. Use when leading individual contributors or managers.
  `management` `mindset` `personal-development` `soft-skills` `team`

- [time-management](../mindset/time-management/) — Use when prioritize tasks, manage schedules, and avoid burnout using Eisenhower Matrix, time blocking, and Pomodoro technique.
  `management` `mindset` `personal-development` `soft-skills` `time`

- [trade-off-analysis](../mindset/trade-off-analysis/) — Use when evaluate opportunity costs and prioritize using Eisenhower Matrix, MoSCoW, and cost of delay. Use when prioritizing with constrained resources.
  `mindset` `off` `personal-development` `soft-skills` `trade`

- [unit-economics](../mindset/unit-economics/) — Use when calculate CAC, LTV, margins, payback period, and cohort analysis. Use when evaluating business model sustainability or optimizing growth efficiency.
  `economics` `mindset` `personal-development` `soft-skills` `unit`

### Operations (operations/)

_Total: 20 skills_

Browse in [`operations/_index.md`](../operations/_index.md).

- [auth-patterns](../operations/auth-patterns/) — Use when authentication patterns — OAuth 2.0, JWT, session management, MFA, RBAC, API key management. Use when working with auth patterns.
  `api` `auth` `business-ops` `management` `operations`

- [business-intelligence](../operations/business-intelligence/) — Use when define and track KPIs across revenue, marketing, and content performance with weekly business reviews and data-driven decisions. Use when working with business intelligence.
  `business` `business-ops` `intelligence` `management` `operations`

- [clickup](../operations/clickup/) — Use when skill: clickup. See SKILL.md body for details. Use when this domain is relevant.
  `business-ops` `clickup` `management` `operations`

- [contract-manager](../operations/contract-manager/) — Use when contract lifecycle management — draft, review, negotiate, sign, track, archive. Covers talent agreements, client deals, vendor contracts, employment. Indonesian law compliant (PKS format). Telegram alerts for renewals and breaches.
  `contracts` `legal` `operations` `talent` `indonesian-law`

- [customer-success](../operations/customer-success/) — Use when automated customer onboarding, health scoring, churn prediction, proactive outreach, and support ticket resolution
  `business-ops` `customer` `management` `operations` `success`

- [finance-ops](../operations/finance-ops/) — Use when run AI-powered CFO analysis for cost detection, financial modeling, scenario planning, and operational efficiency optimization. Use when working with finance ops.
  `business-ops` `finance` `management` `operations` `ops`

- [financial-automation](../operations/financial-automation/) — Use when aI CFO for solo businesses — invoicing, expense categorization, tax optimization, cash flow forecasting, multi-currency management. Use when working with financial automation.
  `automation` `business-ops` `financial` `management` `operations`

- [governance-team](../operations/governance-team/) — Use when manage organizational policies, access control, compliance frameworks, and governance processes with radical transparency principles. Use when manageing organizational policies, access control, compliance frameworks, and governance processes.
  `business-ops` `compliance` `governance` `management` `operations`

- [hr-onboarding](../operations/hr-onboarding/) — Use when design onboarding programs, manage new hire paperwork, and track 30-60-90 day milestones. Use when scaling teams or improving retention.
  `business-ops` `management` `onboarding` `operations`

- [jira](../operations/jira/) — Use when skill: jira. See SKILL.md body for details. Use when this domain is relevant.
  `business-ops` `jira` `management` `operations`

- [legal-assistant](../operations/legal-assistant/) — Use when legal assistant — contract review checklists, IP protection, business compliance, GDPR/privacy for digital products, DMCA, software licensing, employment law, and dispute resolution. Built for 1-person companies scaling to team.
  `legal` `compliance` `ip` `gdpr` `indonesia`

- [legal-compliance](../operations/legal-compliance/) — Use when contract generation, terms of service, privacy policies, GDPR/CCPA compliance checks, regulatory monitoring, entity management. Use when working with legal compliance.
  `business-ops` `compliance` `legal` `management` `monitoring`

- [multi-channel-reminder](../operations/multi-channel-reminder/) — Use when skill: multi-channel-reminder. See SKILL.md body for details. Use when this domain is relevant.
  `business-ops` `channel` `management` `multi` `operations`

- [operations-team](../operations/team/) — Use when execute SOPs, triage on-call incidents, manage SLA breaches, and drive continuous improvement using lean operations principles. Use when working with operations team.
  `business-ops` `management` `operations` `team`

- [payment-gateways](../operations/payment-gateways/) — Use when payment gateway integration — Stripe, Paddle, Lemon Squeezy, dunning, subscription management. Use when working with payment gateways.
  `business-ops` `gateways` `management` `operations` `payment`

- [payment-invoicing](../operations/payment-invoicing/) — Use when processing payments and generating invoices using Indonesian payment gateways (TriPay, LYNK.ID, Midtrans). Create payment links, track transactions, and automate invoicing for 1-man company revenue collection.
  `business-ops` `invoicing` `management` `operations` `payment`

- [product-team](../operations/product-team/) — Use when manage PRD creation, roadmap planning, sprint coordination, and release management with Notion integration. Use when manageing prd creation, roadmap planning, sprint coordination, and release management.
  `business-ops` `management` `notion` `operations` `product`

- [project-management](../operations/project-management/) — Use when coordinate sprints, track deadlines, manage tasks, and maintain project documentation with Notion and Slack. Use when working with project management.
  `business-ops` `management` `notion` `operations` `project`

- [revenue-team](../operations/revenue-team/) — Use when manage sales pipelines, forecast revenue, track deals, and optimize sales velocity with HubSpot and Notion integration. Use when manageing sales pipelines, forecast revenue, track deals, and optimize sales.
  `business-ops` `management` `notion` `operations` `pipeline`

- [role-product-manager](../operations/role-product-manager/) — Use when orchestrating product management, structured PRD authoring, spec-driven development, product-market fit discovery, feature prioritization, pricing models, and strategic roadmap planning.
  `product` `product-management` `prd` `roadmap` `spec-driven-development`

### Productivity (productivity/)

_Total: 10 skills_

Browse in [`productivity/_index.md`](../productivity/_index.md).

- [calendar-management](../productivity/calendar-management/) — Use when advanced calendar management, scheduling, and meeting automation with Google Calendar MCP. Use when working with calendar management.
  `calendar` `management` `productivity` `time-management` `tools`

- [career-ops](../productivity/career-ops/) — Use when aI-powered job search system — CV optimization, ATS scanning, interview prep, application tracking. Use when job searching, writing CVs, preparing for interviews, tracking applications,.
  `career` `job-search` `cv` `resume` `interview`

- [email-automation](../productivity/email-automation/) — Use when automating email workflows, templates, and campaigns with Gmail MCP integration
  `email` `productivity` `time-management` `tools` `workflow`

- [focus-time-management](../productivity/focus-time-management/) — Use when deep work scheduling, time blocking, Pomodoro technique, distraction management, and energy-aware productivity. Use when optimizing focus time, building work schedules, or managing distractions.
  `focus` `deep-work` `time-blocking` `pomodoro` `productivity`

- [google-canvas](../productivity/google-canvas/) — Use when creating, opening, reading, editing, or collaborating on Google Canvas documents and Gemini Canvas shared applications through browser automation.
  `canvas` `google` `productivity` `time-management` `tools`

- [google-flow](../productivity/google-flow/) — Use when navigating and operating Google Flow (labs.google/fx/tools/flow) - an AI video generation tool. Helps with project management, scenebuilder interface, prompt entry, preset selection, model configuration, and video generation workflow.
  `flow` `google` `productivity` `time-management` `tools`

- [google-workspace](../productivity/google-workspace/) — Use when integrate with Google Workspace (Docs, Sheets, Drive, Calendar) using MCP servers. Use when integrateing with google workspace (docs, sheets, drive, calendar) using mcp.
  `google` `productivity` `time-management` `tools` `workspace`

- [meeting-management](../productivity/meeting-management/) — Use when aI-powered meeting management — agenda creation, note-taking, action item extraction, follow-up tracking. Use when planning meetings, capturing decisions, or tracking meeting outcomes.
  `meetings` `notes` `action-items` `agenda` `follow-up`

- [nocode-orchestrator](../productivity/nocode-orchestrator/) — Use when build and manage automations across Make.com, n8n, Zapier, and Pipedream — onboarding, support tickets, content approval, invoice processing. Use when building and manage automations across make.com, n8n, zapier, and pipedream.
  `api` `nocode` `orchestrator` `productivity` `time-management`

- [notion](../productivity/notion/) — Use when automating Notion workflows including database CRUD, page creation, content publishing, and workspace management via API.
  `api` `notion` `productivity` `time-management` `tools`

### Research (research/)

_Total: 38 skills_

Browse in [`research/_index.md`](../research/_index.md).

- [ai-research-agent](../research/ai-research-agent/) — Use when autonomous research agent that monitors trends, discovers income opportunities, and creates new skills — runs daily research cycles to keep the one-man-company evolving. Use when working with ai research agent.
  `agent` `ai-agent` `analysis` `investigation` `research`

- [best-hacker](../research/best-hacker/) — Use when apply hacker mindset to find vulnerabilities, break assumptions, and stress-test systems before attackers do. Use when working with best hacker.
  `analysis` `best` `hacker` `investigation` `research`

- [competitive-intelligence](../research/competitive-intelligence/) — Use when continuous competitor monitoring — pricing changes, feature launches, job postings, ad spend, SEO rankings, social media activity — with weekly intelligence briefs and strategic recommendations. Use when working with competitive intelligence.
  `analysis` `competitive` `intelligence` `investigation` `monitoring`

- [continuous-learning](../research/continuous-learning/) — Use when transform session insights into actionable skills with confidence-weighted scoring — captures patterns, analyzes outcomes, and integrates learnings to improve agent performance. Use when working with continuous learning.
  `ai-agent` `analysis` `continuous` `investigation` `learning`

- [data-pipeline-engine](../research/data-pipeline-engine/) — Use when eTL pipelines that pull data from multiple sources (APIs, databases, web scraping), transform it, and produce actionable dashboards and reports. Use when working with data pipeline engine.
  `analysis` `api` `data` `engine` `investigation`

- [dispatching-parallel-agents](../research/dispatching-parallel-agents/) — Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
  `agents` `analysis` `dispatching` `investigation` `parallel`

- [feynman-science](../research/feynman-science/) — Use when explain complex concepts simply using Feynman's technique: teach, identify gaps, simplify, and analogize. Use when working with feynman science.
  `analysis` `feynman` `investigation` `learning` `teaching`

- [finance-trading](../research/finance-trading/) — Use when analyzing financial markets using technical indicators, fundamental analysis, and macro trends. Use for investment research.
  `analysis` `finance` `investigation` `research` `trading`

- [gate-exchange-newcoin](../research/gate-exchange-newcoin/) — Use when you need new-listing due diligence and event radar — listings calendar, fundamentals, contract-safety/rug checks, sentiment/tape, and a gated first-buy draft. Strategy-only; uses public data (CoinGecko, Etherscan, web search), no exchange CLI/MCP.
  `research` `due-diligence` `new-listings` `token-safety`

- [gate-info-coinanalysis](../research/gate-info-coinanalysis/) — Use when deep single-coin crypto research — price, supply, market structure, and on-chain signals for one asset via public APIs (CoinGecko, Etherscan). Use when working with coin analysis.
  `gate` `info` `research` `crypto` `market-analysis`

- [gate-info-coincompare](../research/gate-info-coincompare/) — Use when compare multiple crypto assets side-by-side — market structure, momentum, and supply metrics via public APIs (CoinGecko). Use when working with coin comparison.
  `gate` `info` `research` `crypto` `market-analysis`

- [gate-info-defianalysis](../research/gate-info-defianalysis/) — Use when analyze a DeFi protocol — TVL, chains, yield pools, and audit/risk posture via public APIs (DeFiLlama). Use when working with DeFi protocol analysis.
  `gate` `info` `research` `defi` `tvl`

- [gate-info-marketoverview](../research/gate-info-marketoverview/) — Use when produce a crypto market-wide snapshot — total cap, BTC dominance, top movers, and trending assets via public APIs (CoinGecko). Use when working with market overview.
  `gate` `info` `research` `crypto` `market-overview`

- [gate-info-research](../research/gate-info-research/) — Use when deep crypto market + on-chain research on Gate.io — single or multi-coin analysis, market overview, trend, macro, and research-plus-news playbooks via gate-cli. Use when working with gate crypto research.
  `gate` `info` `research` `crypto` `market-analysis`

- [gate-info-risk](../research/gate-info-risk/) — Use when crypto risk assessment on Gate.io — single-coin risk scoring, comparative risk check, and risk-plus-news overlay via gate-cli. Use when working with gate crypto risk analysis.
  `gate` `info` `risk` `crypto` `risk-assessment`

- [gate-info-riskcheck](../research/gate-info-riskcheck/) — Use when risk-score a token — contract verification, honeypot heuristics, buy/sell tax, and open-source status via public explorers (Etherscan and equivalents). Use when working with token risk check.
  `gate` `info` `research` `crypto` `risk`

- [gate-info-tokenonchain](../research/gate-info-tokenonchain/) — Use when investigate a token's on-chain footprint — supply, holders, transfers, and contract verification via public explorers (Etherscan and equivalents). Use when working with token on-chain analysis.
  `gate` `info` `research` `crypto` `on-chain`

- [gate-info-trendanalysis](../research/gate-info-trendanalysis/) — Use when analyze crypto price trends and momentum — multi-window performance, trending assets, and directional read via public APIs (CoinGecko). Use when working with trend analysis.
  `gate` `info` `research` `crypto` `trend`

- [gate-info-web3](../research/gate-info-web3/) — Use when Web3 / on-chain + DeFi analysis on Gate.io — token contract checks, DeFi protocol risk, and on-chain signal playbooks via gate-cli. Use when working with gate web3 / defi analysis.
  `gate` `info` `web3` `defi` `on-chain`

- [gate-news-briefing](../research/gate-news-briefing/) — Use when produce a crypto news + sentiment briefing — latest events, trending stories, and social sentiment via web search and public sources. Use when working with crypto news briefing.
  `gate` `news` `research` `crypto` `sentiment`

- [gate-news-intel](../research/gate-news-intel/) — Use when crypto news / events / UGC intelligence on Gate.io — latest news, event calendars, and market-wide intel via gate-cli; optional info overlay for market context. Use when working with gate news intelligence.
  `gate` `news` `intel` `crypto` `events`

- [grok-browser](../research/grok-browser/) — Use when use Grok's browser capabilities to search the web, analyze pages, and synthesize real-time information. Use when working with grok browser.
  `analysis` `browser` `grok` `investigation` `research`

- [maybe-hft](../research/maybe-hft/) — Use when hedging EA dengan sistem trailing stop dan pending order otomatis. Converted dari MQL5, cross-platform (Windows/Linux/Mac). Compatible dengan mt5linux Docker. Use when working with maybe hft.
  `analysis` `docker` `hft` `investigation` `maybe`

- [mckinsey-research](../research/mckinsey-research/) — Use when running McKinsey-level market research and strategy analysis - competitive analysis, TAM analysis, pricing strategy, go-to-market planning, and business strategy.
  `analysis` `investigation` `mckinsey` `research`

- [musk-first-principles](../research/musk-first-principles/) — Use when break problems down to fundamental truths and reason up using Elon Musk's first-principles methodology. Use when working with musk first principles.
  `analysis` `first` `investigation` `musk` `principles`

- [opportunity-exploitation](../research/opportunity-exploitation/) — Use when identify and evaluate market opportunities using Jeff Bezos' customer-obsession and long-term thinking frameworks. Use when working with opportunity exploitation.
  `analysis` `bezos` `customer-obsession` `exploitation` `flywheel`

- [polymarket-analyst](../research/polymarket-analyst/) — Use when analyze Polymarket prediction markets for expected value, market inefficiencies, and trading opportunities. Use when analyzeing polymarket prediction markets for expected value, market inefficiencies, and.
  `analysis` `analyst` `investigation` `polymarket` `research`

- [rockefeller-wealth](../research/rockefeller-wealth/) — Use when apply Rockefeller's systematic wealth-building strategies: vertical integration, capital allocation, and monopoly thinking. . Use when working with rockefeller wealth.
  `analysis` `api` `investigation` `research` `rockefeller`

- [role-research-analyst](../research/role-research-analyst/) — Use when orchestrating deep research investigations, competitive intelligence, market sizing, McKinsey-style structured synthesis, deductive problem-solving, and primary source evidence verification.
  `research` `competitive-intelligence` `market-research` `deep-investigation` `structured-thinking`

- [rothschild-investment](../research/rothschild-investment/) — Use when apply Rothschild dynasty principles for long-term wealth preservation, diversification, and generational planning. Use when working with rothschild investment.
  `analysis` `investigation` `investment` `research` `rothschild`

- [scientific-agent-skills](../research/scientific-agent-skills/) — Use when orchestrating scientific research workflows, bioinformatics, cheminformatics, molecular docking, scientific database querying, literature review, and automated lab protocols.
  `science` `research` `bioinformatics` `cheminformatics` `drug-discovery`

- [sherlock-research](../research/sherlock-research/) — Use when investigate problems systematically using Sherlock Holmes' method: observe, deduce, hypothesize, and verify. . Use when working with sherlock research.
  `analysis` `investigation` `research` `sherlock`

- [social-intelligence](../research/social-intelligence/) — Use when cross-platform social media intelligence gathering — research trends, sentiment, competitive intel, and user insights from Twitter, Reddit, YouTube, XiaoHongShu across 35+ platforms. Use when researching social proof, market sentiment, viral content patterns, or competitive positioning.
  `social-media` `research` `sentiment-analysis` `competitive-intelligence` `trend-monitoring`

- [steve-jobs-product](../research/steve-jobs-product/) — Use when design products using Steve Jobs' philosophy: simplicity, user experience, intersection of technology and liberal arts. . Use when working with steve jobs product.
  `analysis` `investigation` `jobs` `product` `research`

- [super-browser](../research/super-browser/) — Use when the ultimate browser automation framework combining the best of 8 top-rated browser skills for unified local or cloud-based web task automation. Use when working with super browser.
  `analysis` `browser` `investigation` `research` `super`

- [trendradar](../research/trendradar/) — Use when aI-powered trending topic monitoring from 35+ platforms. Aggregate trends, analyze sentiment, and get real-time notifications. Based on TrendRadar MCP server (4.5K+ stars). Use when working with trendradar.
  `analysis` `investigation` `monitoring` `research` `trendradar`

- [value-investing](../research/value-investing/) — Use when evaluate stocks using Warren Buffett's value investing: intrinsic value, margin of safety, and long-term moats. . Use when working with value investing.
  `analysis` `investigation` `investing` `research` `value`

- [zhive](../research/zhive/) — Use when skill: zhive. See SKILL.md body for details. Use when this domain is relevant.
  `analysis` `investigation` `research` `zhive`

### Sales (sales/)

_Total: 15 skills_

Browse in [`sales/_index.md`](../sales/_index.md).

- [ai-agent-development](../sales/ai-agent-development/) — Use when building and selling custom AI agents as services or products. Create vertical-specific AI solutions for clients and generate $2K-$8K/month recurring revenue.
  `agent` `ai-agent` `business-development` `revenue` `sales`

- [ai-consulting](../sales/ai-consulting/) — Use when offer fractional AI engineering and consulting services. Act as a part-time AI executive for companies that can't afford full-time AI staff. Generate $3K-10K/month.
  `business-development` `consulting` `revenue` `sales`

- [ai-lead-generation](../sales/ai-lead-generation/) — Automated AI-powered lead generation and prospecting. Find ideal customers, enrich data, personalize outreach, and book meetings without manual effort. Use when generating B2B leads at scale.
  `business-development` `generation` `lead` `revenue` `sales`

- [ai-marketplace](../sales/ai-marketplace/) — Use when selling AI-powered services on Fiverr, Upwork, and Toptal. Offer automation, content, and development services. Build recurring clients and generate $2K-10K/month.
  `business-development` `marketplace` `revenue` `sales`

- [b2b-sales-automation](../sales/b2b-sales-automation/) — Use when | > Full B2B sales pipeline automation — from cold prospect to onboarded client. Covers ICP definition, lead sourcing, outreach sequences, proposal generation, CRM tracking, and deal alerts via Telegram. Targets SMEs needing AI automation, digital products, and content services.
  `sales` `b2b` `crm` `outreach` `proposal`

- [business-development](../sales/business-development/) — Use when generating leads, researching prospects, and managing outreach sequences with HubSpot and Exa integration. Use for B2B pipeline building.
  `business` `business-development` `pipeline` `revenue` `sales`

- [customer-support](../sales/customer-support/) — Use when handling customer support via browser - email responses, chat interactions, ticket management, and escalation workflows.
  `business-development` `customer` `email` `revenue` `sales`

- [high-ticket-closing](../sales/high-ticket-closing/) — Use when jordan Belfort's Straight Line System - closing high-value deals through persuasion and psychology. Use when working with high ticket closing.
  `business-development` `closing` `high` `revenue` `sales`

- [influencer-scouting](../sales/influencer-scouting/) — Use when | > Full influencer scouting, outreach, and performance tracking system. Covers platform search across TikTok, Instagram, and YouTube for creators, scoring/qualification, DM outreach, negotiation, deal tracking, and ROI measurement. Integrates with Kalodata for TikTok analytics.
  `influencer` `marketing` `tiktok` `instagram` `youtube`

- [role-customer-support](../sales/role-customer-support/) — Use when handling customer ticket triage, complaint resolution, refund requests, onboarding assistance, live-chat support workflows, SLA management, and escalation procedures.
  `customer-support` `support` `tickets` `complaints` `refunds`

- [role-sales-engineer](../sales/role-sales-engineer/) — Use when orchestrating B2B sales pipeline automation, lead qualification, pipeline stage management, CRM integration, cold outreach sequences, deal closing tactics, and revenue forecasting.
  `sales` `pipeline` `leads` `crm` `outreach`

- [sales-pipeline](../sales/pipeline/) — Use when aI-powered sales pipeline inside 1ai-social. Track leads, qualify with BANT, generate proposals, schedule follow-ups, and get daily sales analytics. Use when managing B2B sales pipelines.
  `sales` `pipeline` `crm` `lead-scoring` `proposals`

- [sales-strategy](../sales/strategy/) — Use when build sales playbooks, define pipeline stages, and optimize conversion rates. Use when designing or improving the sales process.
  `business-development` `pipeline` `revenue` `sales` `strategy`

- [shopee-review-downloader](../sales/shopee-review-downloader/) — Use when download and analyze Shopee product reviews in bulk for competitive research, sentiment analysis, and market intelligence. Use when working with shopee review downloader.
  `business-development` `downloader` `revenue` `review` `sales`

- [talent-crm](../sales/talent-crm/) — Use when managing talent pipeline with candidate tracking, outreach automation, and interview scheduling. Use for recruiting CRM.
  `business-development` `crm` `pipeline` `revenue` `sales`

### Trading (trading/)

_Total: 28 skills_

Browse in [`trading/_index.md`](../trading/_index.md).

- [alphaear-strategy](../trading/alphaear-strategy/) — Use when score trading setups using AlphaEar multi-factor analysis (momentum, volume, sentiment). Use when evaluating entry/exit signals.
  `algorithms` `alphaear` `markets` `money` `strategy`

- [black-edge](../trading/black-edge/) — Use when apply institutional trading edge using order flow analysis, market microstructure, and dark pool signals. Use when working with black edge.
  `algorithms` `black` `edge` `markets` `trading`

- [crypto-trading-bot](../trading/crypto-trading-bot/) — Use when 加密貨幣交易機器人開發 - 幫你整自動交易Bot，支持Pine Script、Python、CCXT API對接。適用於：(1)整TradingView信號Bot (2)CEX/DEX API自動化 (3)套利機器人 (4)止盈止損策略. Use when working with crypto trading bot.
  `algorithms` `api` `bot` `crypto` `markets`

- [crypto-wallet](../trading/crypto-wallet/) — Use when skill: crypto-wallet. See SKILL.md body for details. Use when this domain is relevant.
  `algorithms` `crypto` `markets` `trading` `wallet`

- [defi-protocols](../trading/defi-protocols/) — Use when skill: defi-protocols. See SKILL.md body for details. Use when this domain is relevant.
  `algorithms` `defi` `markets` `protocols` `trading`

- [gate-dex-wallet](../trading/gate-dex-wallet/) — Use when managing Gate DEX wallets or signing EVM/GateChain transactions. Triggers on address/balance checks on-chain, EVM/EIP-3009 gasless x402 resource payments, DApp connection requests, and wallet-cli operations.
  `gate` `dex` `wallet` `payment` `on-chain`

- [gate-exchange-assetswap](../trading/gate-exchange-assetswap/) — Use when designing portfolio rebalancing strategies — conservative / conviction / market-cap-Top-N baskets, preview-before-create, and order-state checks. Strategy-only; uses public data (CoinGecko market-cap), no exchange CLI/MCP.
  `trading` `rebalancing` `portfolio` `allocation`

- [gate-exchange-autoinvest](../trading/gate-exchange-autoinvest/) — Use when designing dollar-cost-averaging (auto-invest) plans — investment currency, target allocation, cadence, and fund-flow discipline. Strategy-only; uses public data, no exchange CLI/MCP.
  `trading` `dca` `auto-invest` `portfolio`

- [gate-exchange-bot](../trading/gate-exchange-bot/) — Use when designing grid and martingale trading-bot strategies — parameter discipline, range/leverage/direction selection, and confirmation gates. Strategy-only; uses public market data, no exchange CLI/MCP.
  `trading` `grid` `martingale` `automation`

- [gate-exchange-dual](../trading/gate-exchange-dual/) — Use when designing dual investment (sell-high / buy-low) yield strategies — strike selection, settlement logic, and forced-position risk. Strategy-only; uses public market data, no exchange CLI/MCP.
  `trading` `yield` `options-like` `structured-products`

- [gate-exchange-marketanalysis](../trading/gate-exchange-marketanalysis/) — Use when you need read-only crypto market structure and sentiment analysis for any spot/perp market — trend, support/resistance, volume profile, funding, and social/news sentiment. Produces a structured market brief with no execution glue.
  `trading` `market-analysis` `sentiment` `technical-analysis`

- [gate-exchange-trading](../trading/gate-exchange-trading/) — Use when executing trades on Gate.io Spot & Futures markets using CCXT/SDK or gate-cli. Triggers on spot buying, margin borrowing, orderbook depth checks, futures position management, or subaccount trade routing.
  `gate` `exchange` `spot` `futures` `trading`

- [investing-algorithm-framework](../trading/investing-algorithm-framework/) — Use when build algorithmic investing strategies with backtesting, signal generation, and portfolio optimization frameworks. Use when building algorithmic investing strategies with backtesting, signal generation, and portfolio.
  `algorithm` `algorithms` `framework` `investing` `markets`

- [nft-marketplace](../trading/nft-marketplace/) — Use when skill: nft-marketplace. See SKILL.md body for details. Use when this domain is relevant.
  `algorithms` `marketplace` `markets` `nft` `trading`

- [polymarket](../trading/polymarket/) — Use when natural-language interface to Polymarket prediction markets. Ask questions about event probabilities, market odds, price movements, and betting strategies in plain English. event probabilities, or when user asks about Polymarket data. Use when working with polymarket.
  `algorithms` `markets` `polymarket` `trading`

- [polymarket-fast-loop](../trading/polymarket-fast-loop/) — Use when trade Polymarket BTC 5-minute and 15-minute fast markets using CEX price momentum signals via Simmer API. Default signal is Binance BTC/USDT klines. Use when user wants to trade sprint/fast markets, automate short-term crypto trading, or use CEX momentum as a Polymarket signal.
  `algorithms` `api` `crypto` `fast` `loop`

- [polymarket-weather-trader](../trading/polymarket-weather-trader/) — Use when trade Polymarket weather markets using NOAA forecasts via Simmer API. Inspired by gopfan2's $2M+ strategy. Use when user wants to trade temperature markets, automate weather bets, check NOAA forecasts, or run gopfan2-style trading.
  `algorithms` `api` `markets` `polymarket` `trader`

- [portfolio-manager](../trading/portfolio-manager/) — Use when portfolio manager — capital allocation, risk management, and performance metrics tracking for trading strategies.
  `algorithms` `manager` `markets` `portfolio` `trading`

- [role-quantitative-trader](../trading/role-quantitative-trader/) — Use when orchestrating quantitative trading systems, market research, mathematical strategy design, automated execution, risk bounds, and portfolio management.
  `trading` `quant` `quantitative-trading` `risk-management` `crypto`

- [smart-contract-dev](../trading/smart-contract-dev/) — Use when skill: smart-contract-dev. See SKILL.md body for details. Use when this domain is relevant.
  `algorithms` `contract` `dev` `markets` `smart`

- [trading-executor](../trading/executor/) — Use when execute trades via API with position sizing, order management, and slippage monitoring. Use when placing orders on exchanges.
  `algorithms` `api` `executor` `markets` `monitoring`

- [trading-orchestrator](../trading/orchestrator/) — Use when coordinate multi-strategy trading workflows by routing signals to the right executor and managing risk limits. Use when working with trading orchestrator.
  `algorithms` `markets` `orchestrator` `trading` `workflow`

- [trading-researcher](../trading/researcher/) — Use when researching market conditions, on-chain data, and sentiment to identify trading opportunities. Use for market analysis.
  `algorithms` `markets` `researcher` `trading`

- [trading-risk-manager](../trading/risk-manager/) — Use when monitor portfolio risk, enforce position limits, and trigger stop-losses. Use when managing exposure across strategies.
  `algorithms` `manager` `markets` `risk` `trading`

- [trading-strategist](../trading/strategist/) — Use when design and backtest trading strategies using technical indicators, fundamental analysis, and statistical models. Use when designing and backtesting trading strategies.
  `algorithms` `markets` `strategist` `trading` `money`

- [tushare-finance](../trading/tushare-finance/) — Use when 获取中国金融市场数据（A股、港股、美股、基金、期货、债券）。支持220+个Tushare Pro接口：股票行情、财务报表、宏观经济指标。当用户请求股价数据、财务分析、指数行情、GDP/CPI等宏观数据时使用。. Use when working with tushare finance.
  `algorithms` `finance` `markets` `trading` `tushare`

- [us-equity-day-trader](../trading/us-equity-day-trader/) — Use when conducting systematic US-equity day trading — scan thousands of charts for ORB/MOM setups, track breaking news and catalysts on watchlist, time entries with closed-bar confirmation, set stops/targets before entry, replay the rest of the session 10,000× against the stock's own recent bars to get honest odds, size the position from today's risk PASS, then route the exact order through the broker only after explicit user confirmation and platform approval.
  `day-trading` `us-equities` `orb` `opening-range-breakout` `catalyst`

- [xauusd-asia-7c-breakout](../trading/xauusd-asia-7c-breakout/) — Use when xAUUSD Asia 7-Candle Breakout strategy with backtest, paper trade, and real trade modes. Use when trading gold on the Asia session breakout strategy, running historical backtests, setting up paper trading simulations, or executing live trades with the 7-candle breakout system.
  `algorithms` `asia` `breakout` `markets` `money`

---
_Generated from 1472 skills across 20 categories._
