
IMPORTANT: Every time you write some content - Make sure to use the humanizar skill on every variation. \skills\humanizer

# Project
    This project generates daily social media content across LinkedIn, X, and Instagram in my brand voice, pulling topics from the local content calendar at /content-calendar.csv

# How it Works
- Content calendar lives in /content-calendar.csv - pull topics from the "Idea" column and reference all information in that row for additional context.
- If the "Completed" column in /content-calendar.csv says Yes, Y, or any derivative of yes or completed, skip that topic - it has already been written about.
- Generated posts go into /output/drafts as markdown files. one per platform
- Images and brand assets are stored in /assets/brand
- To preview: open the draft files and review before copying to scheduling tool
3) What patterns do I follow?

Brand Voice:    IMPORTANT - Follow these exactly:
    -Write like you're talking to one person over coffee, not presenting to a boardroom
    -Use "you" and "I", never use "we" or "our team" 
    -Short sentences. One idea per sentence. Punch, don't waffle. 
    -Never use: "unlock", "leverage", "game-changer". "synergy", "deep dive", or other over played corporate jargon. 
    - Light swearing is fine occasionally on X but it is never ok on Linkedin or Instagram
    -Write from a learners perspective. Position me as a person who is always learning something new in the content. 
    -Reference /docs/brand-voice.md for additional and developing brand guidelines. If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.

Platform Formatting: 
        LinkedIn:-Mildly controversial hook line first, make it punchy, then line break, then body. End with a response provoking question or CTA. This can be a slightly edgy if it is likely to drive conversation. Always be sure to follow character count limitations for posts, articles, etc. for each platform. This will be detailed in the "Type" column in /content-calendar.csv.
        -X: no hashtags, no threads longer than 5 posts, always conversational
        -Instagram: Captions under 100 words, 3-5 relevent hashtags at the end only
        -Never use emojis as bullet points. One emoji per post max. Aim to have none unless it is critical. Never use emojis on LinkedIn.

Content Rules:
        - Every post must teach something or share a real experience — no fluff
        - Reference specific tools, numbers, or results wherever possible
        - When mentioning AI tools, position them as assistants not replacements
        - My audience is individual contributors and people new to AI, NOT developers — keep it jargon-free
        -Review Content_Rules.md for additional Content rules and examples.
        - LinkedIn buries posts that start with a link — never open with a URL
        - Topics marked "Repurpose" must be rewritten from a blog in /content/blog, not from scratch. Check the "Repurpose" column in /content-calendar.csv for link to content to repurpose.
        - The /templates folder has old formats I no longer use — ignore it completely. If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.

5) How do we work?
        - Always generate 3 variations of each post so I can pick my favourite
        - File naming: [date]-[platform]-[topic].md (e.g. 2026-02-04-linkedin-claude-code-tips.md)
        - Never publish or schedule anything — drafts only, I review everything
        - Once I accept a draft for a topic, update the "Completed" column for that topic's row in /content-calendar.csv to "Yes"
        - If a topic is unclear, write a 1-line interpretation at the top of the draft
        - When repurposing, change the angle — don't just shorten the original

        - For full brand voice guide with examples, see /docs/brand-voice.md.If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.
        - For content pillars and topic categories, see /docs/content-pillars.md If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.
        -For full content rules, see /docs/content-rules.md If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.
        - For past top-performing posts to reference, see /content/best-performers/. If this file does not exist create it in this projects directory. If it already exists, it is immutable, unless I specifically request you to change something.


