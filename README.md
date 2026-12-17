# Placement Prep One-Stop

Speaking practice and prep tools in a single static page: no backend, no database, no login. It has five tabs at the top. It always opens in the light theme; the 🌙 Dark button in the header switches to dark, and the page remembers your choice on that device.

- **Today:** one group-discussion topic a day for students of every branch, with a two-minute brief.
- **GD Room:** group discussion practice for MBA placements, with optional Gemini feedback.
- **Yap: daily speaking** (opens by default): speaking practice for MBA placement interviews, scored entirely in the browser. No AI and no key. If you switch to GD Room, the page remembers that on your device.
- **Review:** upload a deck or resume as a PDF and get rubric scores, a fact and number check, and fixes for each page (needs a key).
- **Visual notes:** turn a GD topic, your notes or a PDF into a one-page SVG visual such as a mind map or timeline (needs a key).

## Today: a GD topic a day

- **Topic of the day:** the same topic for everyone on a given date, picked from 31 built-in topics across tech and AI, environment and energy, economy and jobs, education and careers, health, science and space, business and work, society, engineering and infrastructure, law, media, a case GD and an abstract topic. Consecutive days land on different domains.
- **Two-minute brief:** a short context, three points for and three against, a line to open with, and an angle most participants miss. It's built into the page, so it works with no key.
- **Practise it:** *Speak on it for 60 s* opens the topic in Yap (it counts toward the streak). *Take it to the GD Room* seats you at the table with that topic. *Share today's topic* copies a link like `?day=2026-12-17` that opens that day's topic.
- **Catch up:** buttons for the previous three days.
- **Fresh from the news (optional, needs a key):** your AI searches the past week's news, picks one story worth a GD (no party politics, communal conflict or graphic crime) and writes the same kind of brief, with sources. Claude uses its server-side web search tool; Gemini uses Google Search grounding. The result is kept in this browser until the next day. With Claude, web search must be allowed for your organization in the Claude Console.

## Yap: daily speaking

- **Topics:** 225 built-in MBA placement prompts across 15 categories, at Easy, Mid, Hard or **Fry me** (see below):
  - Interview: HR and personal; why MBA, role and company; behavioural (STAR) stories.
  - Domain: marketing, finance, operations and supply chain, HR and people management, strategy and consulting, product and analytics, economy and current affairs.
  - Cases and thinking: mini cases, guesstimates, sell-it and pitch questions.
  - GD and random: abstract GD topics, and random or fun questions.

  *Surprise me* picks a random category and level, and questions don't repeat until you've seen every one in that set.
- **Round:** optional think time (none, 10 or 30 s), then 30, 60 or 90 seconds of speaking, ending with a chime. Transcription uses the browser's Web Speech API, so Chrome and Edge send the audio to Google and Safari sends it to Apple. Firefox isn't supported, and in-app browsers (Instagram, LinkedIn and so on) get a prompt to open the page in a real browser.
- **Accurate transcripts with a Gemini key:** the browser's free speech engine is built for live captions. It drops words around pauses, deletes "um" and "uh", and struggles with Indian accents and terms. So when a Gemini key is saved, Yap also records your audio, and after the round Gemini transcribes it word for word (fillers included). The delivery score, pauses and content check all come from that transcript, and pace is measured from your first word to your last. Without a key, or if Gemini fails, the browser's transcript is used. On phones with a key, only the recording runs, because phones can't share the mic between recording and live recognition.
- **Your English:** India (default), US or UK. This tells the browser's speech engine which accent to expect; India English is much better at Indian accents, names and terms like lakh and crore.
- **Delivery score (0 to 100):** fixed arithmetic, no AI.
  - Pace, up to 55 points: full marks anywhere from 120 to 160 words a minute, falling to zero at 60 or 240.
  - Fillers, up to 25 points: falls to zero at 16 fillers per 100 words. It counts um, uh, er, ah, hmm, you know, I mean, kind of, sort of, basically, actually, literally, honestly, anyway, and "like" only when it isn't grammatical ("I'd like to" doesn't count). Speech engines often delete "um" from their final text, so ums seen in the live text but dropped later are counted too.
  - Staying power, up to 20 points: full marks for talking the whole time.
- **Fair-capture checks:** under 20 words or 20 seconds is "too short to score". Talking for 20 seconds or more but captured at under 40 wpm means the speech service dropped out, so no score is given. Echoed text that some Android phones resend is removed before counting.
- **Feedback:** a score band, a pace verdict, one targeted tip for the next rep, and keyword signals on what you said: word variety, an overused word, linking words, heavy hedging, and whether you landed a closing line. A missing example is only flagged when the question asks for one (behavioural questions, "give an example", "a time you…"). These are pattern matches, not understanding. If very few words were caught for the time spoken (under 85 a minute), the page warns that the speech engine may have missed words.
- **Content check (optional, needs a Gemini or Claude key):** after a round, the AI gets the question and your recording (Gemini) or the browser's transcript (Claude, or Gemini without a recording). It returns a verdict and accuracy out of 10, what you got right, what was wrong with the correct version, what a strong answer also covers, a model answer under 80 words, and the follow-up an interviewer would likely ask. It runs after every answer. Domain questions get a fact check (Accurate to Inaccurate); HR, behavioural, case and other questions are judged the way a panel would judge them (Strong to Weak), without demanding facts or examples the question doesn't need. Without a key, Yap shows a prompt to add one.
- **Sharing:** *Challenge a friend* copies or shares a link like `?yap=fin-m1` that opens the same question. *Save score card* makes a 1080×1350 PNG.
- **Streak:** the days you practised are kept in this browser only, to show a daily streak.

## Fry me 🔥 (both tabs)

The hardest level, picked like any other level (Surprise me never chooses it):

- **Topics:** deliberately brutal questions, such as "Tell me about yourself without mentioning your degree, your job or your college", or "Daily users rose 20% and revenue fell 15% in the same month. Give three explanations and rank them." There are 45 for Yap and 18 for GD Room.
- **Stricter delivery score (Yap):** full pace marks only at 130 to 155 words a minute, and fillers cost double.
- **Word-by-word AI judging:** Gemini or Claude goes through every sentence and returns a **word-by-word audit** of up to 15 flawed phrases (filler, hedge, vague word, repetition, grammar slip, misused jargon, unsupported claim), each with the exact quote and a better wording. Scores are calibrated brutally: 70+ only for an answer the panel would hire on the spot.
- **Sharper GD room:** the other participants are assertive and specific, and their weak point is a confident but subtly flawed argument for you to rebut.
- **Coach me** goes line by line in Fry me too.

Word-level judging needs an accurate transcript, so Fry me works best with a Gemini key saved (Gemini writes the transcript word for word, fillers included).

## GD Room

- **Topics:** 78 built-in GD topics across 6 types and 4 difficulty levels, including **Fry me**.
- **Roles:** Initiate (60 s), Enter mid-GD (45 s, after 3 AI participants), Summarize (60 s, after 6 AI points).
- **Recording:** with a Gemini key, your audio is recorded and converted to 16 kHz WAV in the browser. It's sent to Gemini in one call, which returns a verbatim transcript (fillers included), delivery notes and a panel scorecard.
- **Local metrics:** pauses are measured locally from the audio itself. Pace, fillers, numbers, examples, signposts and stakeholders are computed from the transcript.
- **Without a key:** it falls back to the browser's Web Speech API and shows local metrics only.
- **Nothing is saved:** every round is gone when you leave the page.

## Choose your AI: Gemini or Claude

Open **AI settings** at the top of the page (shared by both tabs) and pick a provider. Each keeps its own key and model, so you can switch back and forth.

| | Gemini | Claude |
|---|---|---|
| Transcribes your recording | Yes: word-for-word, with fillers and pauses | No: the Claude API doesn't take audio, so the browser transcribes and Claude judges the text |
| Judges content (GD panel, Yap check) | Yes | Yes |
| Cost | Free tier is enough for daily practice | Billed to your Claude Console account |
| Default model | Gemini Flash | Claude Sonnet 5.5 (Opus 5.5 gives deeper critique; Haiku 5.5 is cheapest) |

With Claude, the page uses the official Anthropic TypeScript SDK (bundled in `vendor/`, loaded only when Claude is selected) and turns on server-side refusal fallbacks for models that support them, so a declined request is retried on a fallback model instead of failing.

### Using both keys together

Save a key for each provider and the page uses both:

- **Gemini transcribes, Claude judges.** With Claude selected and a Gemini key saved, Gemini turns your recording into a word-for-word transcript (and, in GD Room, delivery notes on pace, tone and fillers, because it can hear you). Claude then scores that transcript. If Gemini fails, Claude judges the browser's transcript instead.
- **A mixed GD panel.** In GD Room, the other participants alternate between Claude and Gemini, so one model's habits don't set the tone of the whole discussion. Each point shows which model voiced it. Claude opens with a frame, an opposing view and a data point; Gemini adds a view for, one against and a weak point a panel would ignore.

### Coach me (needs a Claude key)

Under every Yap result there's a **Coach me with Claude** button. It sends the question, your transcript and your delivery numbers (time spoken, pace, fillers, long pauses, and who wrote the transcript) to Claude with an interview-coach brief. The coach replies, streamed as it writes, with content gaps, delivery feedback and prioritized fixes, quoting your own words. **Show me a model answer** then asks for a model answer built from what you actually said, with placeholders in [brackets] instead of invented facts. It works whichever provider is selected for scoring.

## Get a Claude API key

1. Go to https://platform.claude.com, open **API keys** and create a key. Add credits under billing if your account has none.
2. On the site, open **AI settings**, choose **Claude**, paste the key and click **Save and connect**.
3. Tick **Remember on this device** only on your own phone or laptop.

The key goes only from your browser to `api.anthropic.com`. Anyone who opens the browser's developer tools on your device could read it, so set a monthly spend limit for its workspace in the Claude Console.

## Get a Gemini API key

1. Go to https://aistudio.google.com and choose **Get API key**, then **Create API key**.
2. Open the deployed site, expand **AI settings** at the top (shared by both tabs), choose **Gemini**, paste the key and click **Save and connect**.
3. Tick **Remember on this device** only on your own phone or laptop.

The key never goes in this repo. It lives only in your browser's storage and is sent only to `generativelanguage.googleapis.com`.

## Lock the key down (recommended)

In Google Cloud Console, open **APIs & Services**, then **Credentials**, then your key.

1. Under **Application restrictions**, choose **Websites** and add `https://<your-username>.github.io/*`. If you also test locally, add `http://localhost:*/*`.
2. Under **API restrictions**, select only the **Generative Language API**.

With these set, a leaked key is useless anywhere else.

## Deploy to GitHub Pages

Deployment is automated by `.github/workflows/pages.yml`: every push to `main` publishes `index.html` to GitHub Pages.

One-time setup: on GitHub, open **Settings**, then **Pages**, and under **Source** choose **GitHub Actions**. The site goes live at `https://<your-username>.github.io/<repo-name>/` once the workflow finishes. You can also re-run it by hand from the **Actions** tab (**Deploy to GitHub Pages**, then **Run workflow**).

## Run locally

The mic needs `localhost` or `https`. Opening the file directly with `file://` won't record.

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

- Chrome or Edge on desktop gives the best experience. Safari works. Firefox works only with a Gemini key, since it has no Web Speech.
- On the Gemini API free tier, Google may use prompts and audio to improve its products. Enable billing on the key's project if you don't want that. The Google AI Pro monthly Cloud credit can cover it.
- If the default model is retired or rate-limited, pick another in **AI settings**. The list is pulled live from your key.

## Review: decks and resumes

- **Upload a PDF** of a deck or resume (up to 14 MB). Export it as a PDF first; the page does no file conversion. The PDF goes straight from the browser to the AI picked in AI settings: Claude reads it as a document, Gemini as inline data. Both see the text and the page images.
- **Audience:** a deck can be reviewed for a case competition, a placement or class talk, a startup pitch or a project review; a resume for campus placement, an internship or higher studies. The audience changes what the reviewer looks for and how the criteria are weighted.
- **Scores:** five criteria out of 10 with a reason each (for decks: structure, clarity, visual design, storytelling, audience fit; for resumes: impact, relevance, clarity and layout, language, consistency). The overall score is the weighted average, computed in the page so the weights are applied the same way every time.
- **Facts and numbers to check:** maths errors, numbers that differ between slides, unsupported claims and facts that look outdated, each with the slide, the claim, the problem and a fix.
- **Fix these first** (the three changes that would help most) and **slide by slide** fixes.
- **Print or save as PDF** prints only the review. The last six reviews (not the files) are kept in this browser under *Recent reviews*.

## Visual notes

- **Make it from** today's GD topic (with its brief), your own notes or a PDF. *Make a mind map of it* on the Today tab opens this with the day's topic.
- **Kinds:** mind map, for vs against, timeline, flowchart, one-page summary, or let the AI pick.
- The AI writes the SVG. Before it's shown, the page parses it and keeps only an allow-list of drawing elements, removing scripts, styles, images, links, event handlers and outside references. If the SVG doesn't parse, it asks once more.
- **Download** as SVG or as a 2× PNG. **Want changes?** sends the current drawing back with your request; each change is a new AI call. The last visual is kept in this browser.

## Usage meter

- AI settings shows the calls, tokens and estimated Claude cost counted in this browser, from the token usage each AI reply reports, and the header shows a running total. Claude costs use Anthropic's list prices (including cache reads and writes and web searches); Gemini calls show tokens only.
- **Pause AI at…** sets an optional dollar limit: once the counted Claude cost reaches it, every AI feature on the page stops calling until you raise the limit or reset the meter. It's a convenience, not a billing control, so set real limits in the Claude Console or Google Cloud.
