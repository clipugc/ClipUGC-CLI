# Hook Lines

The hook is the line of text on screen while the face reacts (`videos merge --hook "…"`). The face is silent, so this line does all the talking. Then the app footage answers it.

The canonical copy of this standard lives in the website repo at `docs/product/hooks/HOOK_STYLE.md`. The server's hook suggestions already follow it, so `clipugc hooks suggest` (and the `list_hooks` MCP tool) returns lines in this style. Use this file when you write or fix lines yourself.

## The evidence

- The standard comes from a library of about 26,000 real app UGC videos, sorted by views.
- The top lines are one specific moment from the viewer's life. None of them describes the product.
- They read like a text to a friend: lowercase, messy, sometimes one word in caps.
- They are longer than old advice says. Most run 45 to 100 characters, not 5 words.
- Relatable struggle and curiosity lines sit near 1M median views. "pov:" lines sit at 200 to 280K. Product talk is at the bottom.
- Tidy benefit lines ("this saved me 3 hours"), Title Case and "POV:" on everything are what make a line read as written by a model.

## The rules

- Write as ONE real person from the app's audience, typing a text to a friend. Not a brand, not a copywriter.
- Mostly lowercase. At most one word in caps for stress. No full stop at the end. "???", "…" and "!!!" are fine.
- Texting shorthand where it is natural: u, bc, rn, wdym, literally, ngl. A little rough is good.
- One very specific gripe, habit, confession or tease from that person's life, in the words that community really uses. Students say "the exam on friday". Comics readers say "raws" and "chapter 187".
- Concrete nouns and numbers beat feelings. "43 tabs open" beats "so overwhelmed".
- The line sets up. The app footage pays off. A line may end on the problem or on the tease.
- Never polished, poetic, a pun, a slogan, a benefit pitch or a question pitch ("tired of …?").

## Hard rules, and why

- **Never a testimonial.** The person on screen is an AI influencer who has never used the app. So no "i use", "i tried", "i found this app", "this app changed…", "it got me…", and no results claims. First person about the PROBLEM is wanted ("literally been doing this by hand for 5 years 😭"). A tease that claims nothing is fine ("dont tell other … u saw this 🤫").
- **Never name the app or a real brand, show, company or website** in a line you write. Generic words only: "a translator app", "the group chat", "my bank". A user may type their own app name into their own hook. That is their call.
- **No hashtags, no @, no links, no prices.** They read as marketing and platforms punish them.
- **No long dashes.** Nobody types them in a text.
- These videos are UGC videos or AI influencer videos. Do not call them anything else in copy you write.

## Length and emoji

- Most lines: 45 to 100 characters. One or two short ones in a set are fine.
- Hard max for lines you write: 110 characters. `--hook` still accepts up to 150 as input.
- Never under 12 characters.
- Zero or one emoji, only at the very end, one of 🤮 😭 🤫 💀 😩. About half the lines in a set have none.
- Long lines are fine on screen. The server sizes the text down and wraps it. Keep headroom above the face (see prompts.md).

## The shapes

Vary them. In a set of ten, no shape more than twice. The example lines below are ours, written for different kinds of app. Write new ones for the user's app. Never reuse these.

**A quoted bad habit the face reacts to**
- “i'll start tracking my spending next month” 💀
- “i still write my gym sets on the back of my hand” 🤮
- “i just keep 43 tabs open so i dont forget anything” 😩

**literally been … for N years**
- literally been screenshotting recipes into my camera roll for 6 years
- literally been guessing my cycle off a paper calendar for 4 years 😭
- literally been naming my invoices final_v7 for 3 years

**dont tell other … u saw this 🤫**
- dont tell other nursing students u saw this 🤫
- dont tell other dog moms u saw this before the next vet bill 🤫
- dont tell other freelancers u saw this until tax week is over 🤫

**when the … app has …**
- when the workout app has a rest timer that doesnt judge u
- when the recipe app has a button for "i only have eggs and rice"
- when the study app has the exact flashcards for the exam on friday

**nobody understands how serious … is for …**
- nobody understands how serious a 2am chapter drop is for someone with work at 8 😭
- nobody understands how serious leg day is for a girl who lives on the 4th floor
- nobody understands how serious one missed day is for a guy on a 90 day streak

**wait… …**
- wait… u can scan the whole receipt and it splits it by person???
- wait… it reads the chords off the song while it plays???
- wait… the sleep app knows i was on my phone till 3???

**TO EVERYONE WHO …!!!** (the only shape in all caps, at most one per set)
- TO EVERYONE WHO STILL HAS 2,847 UNREAD EMAILS!!!
- TO EVERYONE WHO SAID "ILL MEAL PREP ON SUNDAY" AND ORDERED PIZZA!!!
- TO EVERYONE WHO FAILED THE THEORY TEST BY ONE QUESTION!!!

**they made an app for … i'm dying**
- they made an app for people who forget to drink water i'm dying 💀
- they made an app for couples who fight about whose turn the dishes are i'm dying
- they made an app for people who cant parallel park i'm dying 💀

**why did no one tell me …**
- why did no one tell me u can check a used car's history before the test drive
- why did no one tell me a robot reads my resume before any human does
- why did no one tell me a sourdough starter needs feeding like a pet

**me bc …**
- me bc my screen time said 9 hours and it was a tuesday 😩
- me bc the group trip is in 4 days and nobody has booked anything
- me bc i'm paying for 3 subscriptions i forgot existed 😭

**new obsession: …**
- new obsession: knowing the name of every bird on my balcony before coffee
- new obsession: color coding a week i will not follow
- new obsession: guessing my share of the bill to the cent before it comes

**pov: …** (at most one per set)
- pov: its 11pm sunday and the lesson plan for monday is still a blank doc
- pov: the waiter asks who had the extra guac and 6 people look at the table
- pov: ur plant was "fine" for 3 weeks and just dropped every leaf

## Pair the line with a reaction mood

Each line sits on one face. Pick the mood first, then the archetype (numbers refer to formats.md).

| Mood | Lines it fits | Archetypes |
|------|---------------|------------|
| shock | "wait… …", "TO EVERYONE WHO …!!!" | Jaw-Drop (2), Hand-Over-Mouth (3), Speed-Shock (10) |
| disgust | a quoted bad habit | Head-Shake (7), Side-Eye (5) |
| laugh | "they made an app for … i'm dying" | Hand-Over-Mouth (3), Smirk (1) |
| annoyed | "why did no one tell me …", "me bc …" | Head-Shake (7), Deadpan Stare (8) |
| disbelief | "when the … app has …", "wait… …" | Side-Eye (5), Jaw-Drop (2) |
| sad | "literally been … for N years", "nobody understands …" | Crying Girl (4), Head-Shake (7) |
| smug | "dont tell other … u saw this", "new obsession: …" | Smirk (1), Nod-Along (9), Point-at-Text (6) |
| bored | "pov: …", "me bc …" | Deadpan Stare (8), Mid-Task Glance-Up (11) |

The face reacts TO the line. A quoted bad habit needs a face that judges it. A confession needs a face that feels it. If the mood and the face disagree, change the line, since a new line on the same clip is free.

## Rewrite it

Check every line before it ships. One yes means rewrite.

- Could it be a brand's caption or sit on a greeting card?
- Does it state a benefit or promise a result?
- Does the person claim to use the app, or name it?
- Is it Title Case, or does it end in a full stop?
- Is it a tidy slogan of 5 words with no detail from anyone's real life?
- Does it say a feeling ("so stressed") where a thing would do ("43 tabs open")?
- Is it the third "pov:" in the set?
- Would a real person from this audience type it to a friend, typos and all? If not, rewrite.

Before and after:

| Reads as written by a model | Rewritten |
|-----|-----|
| POV: You Finally Found The Budgeting App That Works | “i'll check my balance after the weekend” 💀 |
| this saved me 3 hours this week | literally been copying my shifts into my calendar by hand for 2 years |
| Stop scrolling if you love plants! | why did no one tell me yellow leaves means i'm the problem |

## With `clipugc hooks suggest`

`clipugc hooks suggest --context "<what the app does and who it is for>"` returns lines in this style. Give it real context: the audience and the one thing the app does. Run the checklist on what comes back, pick 2 or 3 with different shapes and moods, and make one finished video per line. A new line on the same clip costs nothing, so lines are the cheapest thing to test.

## Closing lines (last 2 to 3 seconds)

Same voice. Soft, like a friend. The closing line is the one place the user's own app name can appear, typed by them.

- it's called [AppName] btw
- its on the app store if u deal with this too
- ok thats it thats the video
- thank me later 🤫

Never "DOWNLOAD NOW". Never a price.
