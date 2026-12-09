# Awesome Launch Videos

A curated list of tools, skills, examples, music sources and guides for making **product launch videos**: the 15 to 60 second films founders post when they ship. It covers the new way (a coding agent writes the video as code and renders it) and the established tools.

> Maintained by the maker of [TeaserKit](https://teaserkit.com), which is listed below with the others. Every entry is described from its own site or README. Prices were checked on 8 December 2026 and change often. Pull requests welcome, especially for tools we've missed.

## Contents

- [Agent skills and tools for coding agents](#agent-skills-and-tools-for-coding-agents)
- [Renderers: video as code](#renderers-video-as-code)
- [Launch video makers](#launch-video-makers)
- [Screen recording](#screen-recording)
- [Interactive demos](#interactive-demos)
- [Checking a finished film](#checking-a-finished-film)
- [Music](#music)
- [Examples and research](#examples-and-research)
- [Guides](#guides)
- [Launch platforms](#launch-platforms)

## Agent skills and tools for coding agents

Skills that teach Claude Code, Codex, Cursor and other agents to make launch videos.

- [HyperFrames skills](https://github.com/heygen-com/hyperframes) - HeyGen's official skills for making any video in HTML and GSAP. Free, Apache 2.0.
- [Remotion Agent Skills](https://www.remotion.dev/docs/ai/skills) - Official skills for building videos as React components with Remotion. Free; Remotion itself needs a company licence above 3 people.
- [TeaserKit](https://teaserkit.com) - A director for coding agents: concept, house style, a human-made song cut to the beat, timed sound and checks before render. Paid, one-time. Built on HyperFrames.
- [Launch Motion Library](https://github.com/acooldora/launch-video-skills) - Claude Code skill that turns a product URL into a 20 s, 60 fps launch film in Remotion, with automated checks. MIT.
- [Showreel (product-demo-playbook)](https://github.com/Anshgrover23/product-demo-playbook) - Product demo videos from your repo's real components, with captions and a voiceover plan.
- [product-launch-video-skill (memex-lab)](https://github.com/memex-lab/product-launch-video-skill) - Storyboarded launch videos in Remotion from a brief and screenshots. MIT.
- [launch-video (harish-anumula)](https://github.com/harish-anumula/launch-video-skill) - Launch videos in Remotion with eight named looks and a 6 s sample first. MIT.
- [launch-video (vood)](https://github.com/vood/claude-launch-video-skill) - A 45 to 60 s walkthrough from Playwright screenshots with an AI voice-over, published to YouTube. MIT.
- [product-launch-video-skill (kh-bikash)](https://github.com/kh-bikash/product-launch-video-skill) - Codex skill for premium launch films on HyperFrames, with a generated score. MIT.
- [Videowright](https://github.com/scosman/videowright) - Animated explainer videos with Playwright and FFmpeg, from Kiln. MIT.
- [huashu-motion](https://github.com/alchaincyf/huashu-motion) - HTML launch films with a composed score; click a frame to change it. MIT.
- [cinetic](https://github.com/Leonxlnx/cinetic) - Short films your agent directs.
- [launch-video-checklist](https://github.com/Addy2055/teaserkit/tree/main/skills/launch-video-checklist) - A free director's checklist skill with a one-command MP4 checker. MIT.

## Renderers: video as code

- [HyperFrames](https://github.com/heygen-com/hyperframes) - HTML, CSS and GSAP to MP4, rendered in headless Chrome. Free, Apache 2.0, with a Studio app.
- [Remotion](https://www.remotion.dev) - React components to MP4, with Remotion Studio and Lambda rendering. Free for individuals and companies up to 3 people.

## Launch video makers

- [Synthesia](https://www.synthesia.io) - AI-presenter videos, screen recording and dubbing. Free plan (10 min/month, watermark); paid from $19/month.
- [HeyGen](https://www.heygen.com) - AI-avatar and AI-generated videos. Free plan (3 videos/month, watermark); paid from $29/month.
- [Arcade](https://www.arcade.software) - AI-generated product videos. Free credits (watermark); paid from $23/month billed yearly.
- [Higgsfield](https://higgsfield.ai) - Generated AI video, animations and ads. Paid from $19/month.
- [InVideo AI](https://invideo.io) - Prompt-to-video with stock footage and avatars. Paid from $9 per seat/month.
- [Descript](https://www.descript.com) - Text-based video editing, screen recording and avatars. Free plan.
- [Jitter](https://jitter.video) - Motion design you animate yourself, in the browser. Free plan (720p, watermark).
- [Rotato](https://rotato.app) - 3D device mockup images and videos. One-time licence, free trial.
- [Canva](https://www.canva.com) - Template-based video editing. Free plan.
- [Orkas (VideoStudio)](https://orkas.ai/agents/video-studio/?source=gh_launchvid) - Turns supplied screen recordings into product demos with captions and narration. Free desktop app; model and generation costs depend on the provider.

## Screen recording

- [Screen Studio](https://screen.studio) - Screen recordings with automatic zooms and motion. Mac only; from $9/month billed yearly.
- [Tella](https://www.tella.com) - Screen recordings with AI editing, on Mac, Windows and Chrome. From $16 per user/month billed yearly.

## Interactive demos

- [Supademo](https://supademo.com) - Clickable, interactive product demos. Free plan (5 demos).

## Checking a finished film

- [check-video.mjs](https://github.com/Addy2055/teaserkit/blob/main/skills/launch-video-checklist/scripts/check-video.mjs) - Measures stillness, hard cuts, loudness, true peak, length and frame rate of any MP4 against what viral launch films measure. Node and ffmpeg. MIT.
- [ffmpeg freezedetect](https://ffmpeg.org/ffmpeg-filters.html#freezedetect) - Finds stretches where nothing moves.
- [ffmpeg ebur128](https://ffmpeg.org/ffmpeg-filters.html#ebur128-1) - Measures loudness (aim for about -14 LUFS, true peak at or below -1 dBFS).

## Music

- [Pixabay Music](https://pixabay.com/music/) - Free music with a licence that allows commercial use.
- [YouTube Audio Library](https://studio.youtube.com) - Free music; some tracks require attribution.
- [Epidemic Sound](https://www.epidemicsound.com) - Subscription music library.
- [Artlist](https://artlist.io) - Subscription music library.
- [Music for launch videos](https://teaserkit.com/guides/launch-video-music) - Tempo, beat and bar arithmetic, licensing, cutting on the beat.

## Examples and research

- [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) - 703 prompts behind the viral wave of code-made films, each linked to the original post. MIT.
- [What makes an AI launch video go viral: 74 films measured](https://teaserkit.com/research/viral-ai-launch-videos) - Length, cuts, stillness and loudness of the most-shared films.
- [10 product launch video examples, and what each one teaches](https://teaserkit.com/guides/launch-video-examples)

## Guides

- [How to turn any coding agent into a motion studio](https://teaserkit.com/guides/motion-studio) - Frame-as-function rule, a rules file, six render checks with commands.
- [Sound design for motion graphics, measured](https://teaserkit.com/guides/sound-design-for-motion-graphics)
- [Remotion vs HyperFrames](https://teaserkit.com/guides/remotion-vs-hyperframes)
- [Claude for video editing: model, skills and tools](https://teaserkit.com/guides/claude-video-editing)
- [Remotion: AI and coding agents](https://www.remotion.dev/docs/ai/coding-agents)
- [The best product launch video makers, compared](https://teaserkit.com/guides/launch-video-makers)

## Launch platforms

- [Product Hunt launch guide](https://help.producthunt.com/en/collections/19793093-launch-guide) - Official guide; video is optional but recommended and added by link.
- [The Product Hunt launch video](https://teaserkit.com/guides/product-hunt-launch-video) - What to show, how long, and the image sizes.

## Contributing

Open a pull request with one line in the right section: `- [Name](link) - What it does, in one sentence. Price or licence.` Describe it, don't sell it. Paid tools are welcome if they're about launch videos.

## Licence

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): use this list however you like.
