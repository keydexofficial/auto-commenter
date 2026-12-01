---
name: reddit-commenter
description: A skill for writing natural and valuable comments on Reddit communities. Includes the complete workflow from subreddit exploration, comment writing, review, posting, to tracking.
license: MIT
---

# Reddit Commenter Skill

> Reddit Comment Automation - From Exploration to Posting and Tracking

---

## Workflow Modes

- **Single comment** — follow this file (`SKILL.md`), Steps 1-8 below.
- **Batch mode** (e.g. "Fill today's quota", "Run in batch mode", "Consume all remaining quota") — read `BATCH.md` in this skill directory and follow it instead.

---

## Required Tool: Chrome MCP (mcp-chrome)

This skill uses **mcp-chrome** (Chrome MCP Server) to interact with Reddit. It drives your real Chrome browser, so your existing Reddit login session is reused automatically.

### Main MCP Tools
| MCP Tool | Purpose |
|----------|---------|
| `chrome_navigate` | Navigate to Reddit pages |
| `chrome_read_page` | Capture page structure (accessibility tree with `ref_*`) |
| `chrome_click_element` | Click elements (comment box, buttons, etc.) |
| `chrome_computer` | Type text (`action="type"`) and wait (`action="wait"`) |
| `chrome_fill_or_select` | Fill simple form inputs / selects |

### ⚠️ Important Notes When Using mcp-chrome
- **Minimize tokens**: When calling MCP, don't pass entire conversation context—only concisely summarize the essential information needed for that action
- **Direct navigation**: Navigate directly to URLs with `chrome_navigate` rather than clicking elements (prevents click errors, saves tokens)
- **Concise instructions**: Pass only minimal instructions like "Navigate to [URL]", "Click [element]", "Type: [text]"
- **Element refs**: `chrome_read_page` returns elements with `ref_*` identifiers; pass that `ref` to `chrome_click_element` / `chrome_computer`
- **Refs expire**: `ref_*` values are tied to the current snapshot. After any navigation, scroll, or click that changes the page, call `chrome_read_page` again to get fresh refs before the next action
- **⚠️ No screenshots**: Do NOT use `chrome_screenshot`. Always use only `chrome_read_page` for page verification (accessibility tree is sufficient)
- **⚠️ Rich-text editors**: Reddit's comment box is a contenteditable editor. Use `chrome_computer` with `action="type"` (real typing) — `chrome_fill_or_select` sets `.value` and may not work on contenteditable

---

## Execution Workflow

### Step 1: Check Activity Status and Select Subreddit

```
1. Check today's date file in tracking/reddit/ folder
   → File name: YYYY-MM-DD.md (e.g., 2026-01-12.md)
   → If file doesn't exist, create new one referencing template.md

2. Check activity status table by subreddit:
   - How many comments posted in each subreddit today
   - Check subreddits under their per-subreddit Daily Limit (see resources/subreddits.md)
   - Check last comment time (minimum 5-10 minute interval within the same subreddit)

3. Select next subreddit for commenting:
   - Prioritize subreddits with no activity today or under limit
   - Prioritize subreddits with oldest last activity time

4. Check subreddit specifics in resources/subreddits.md:
   - Core community rules
   - Community nature
   - Good topics to answer
   → Reflect this information when selecting posts
```

### Step 2: Access Reddit and Explore Posts

```
1. Access Reddit with mcp-chrome
   → chrome_navigate("https://www.reddit.com/r/{selected_subreddit}/new/")
   or
   → chrome_navigate("https://www.reddit.com/r/{selected_subreddit}/rising/")

2. Page snapshot
   → chrome_read_page()

3. Criteria for selecting posts to comment on:
   • Posts where you can share insights or provide feedback
   • ⚠️ CRITICAL: Posts you haven't commented on today
     - Check activity log in tracking/reddit/today's-date.md file
     - Extract list of post URLs from today's comments
     - Verify selected post URL is NOT in that list
     - Absolutely NO duplicate comments on same post
   • OK even if not related to your service/field
   • Relevance to "good topics to answer" from Step 1
   • Avoid posts with already hundreds of comments

4. Secure URL of selected post
   → Check and record post link in snapshot
   → Navigate directly to this URL in next Step
```

### Step 3: Deep Analysis of Post Content and Existing Comments

```
⚠️ CRITICAL: Must perform this step before writing comment

0. Navigate directly to post
   → chrome_navigate(post URL secured in Step 2)
   → Navigate directly to URL, don't click on post (prevents click errors)
   → chrome_read_page()

1. Read post content accurately:
   - Understand what OP is actually asking
   - Don't react only to keywords—understand full context
   - Distinguish between hypothetical questions and actual problem complaints

2. Understand OP's intent:
   - Seeking specific help? (problem solving)
   - Seeking opinions/discussion? (hypothetical scenario)
   - Information sharing? (experience story)

3. Analyze existing comments:
   - Check how others interpreted
   - Understand how community is receiving this post
   - Check tone and answering style

4. Decide comment direction:
   - Is this post worth answering?
   - From what angle should I answer?
   - Can I naturally answer in my style?

5. ⚠️ CRITICAL: Determine if site/link verification needed:
   - Did OP provide website/app link?
   - Are there expressions like "feedback requested", "honest feedback", "looking for feedback"?
   - Is feedback requested on UX, design, performance that requires actual verification?

   → If YES:
     • Visit actual site with chrome_navigate(provided link)
     • Check UI/UX with chrome_read_page()
     • Write feedback based ONLY on what you actually saw
     • Absolutely NO speculative feedback on things you didn't see

   → If NO:
     • Can answer from post content alone
     • General advice or experience sharing

⚠️ Proceed to Step 4 only after clearly verifying analysis results
```

### Step 4: Write Comment

```
1. Draft comment based on Step 3 analysis results:
   - Answer matching OP's actual question
   - Practically helpful content
   - Match subreddit tone
   - Focus on 1-2 points (don't try to explain everything)
```

### Step 5: Personalization Review (Loop)

```
1. Check resources/personalization_reddit.md file
   → Sequentially check 16 personalization checklist items based on actual comment style
   → Especially important: #4 personal experience, #13 experience pattern, #15 question intent understanding, #16 site verification

2. Check style patterns:
   • Which pattern (1-8) is it closest to?
   • Does it capture that pattern's characteristics well?
   • Does it look like you wrote it?

3. Review process:
   • All items PASS → Proceed to Step 6
   • Any violation → Revise comment and re-review (max 3 rounds)
   • Still failing after 3 rounds → skip this post (or ask the user); never loop indefinitely

```

**Detailed personalization guide**: See `resources/personalization_reddit.md`

### Step 6: Post Comment

```
1. Click comment input box
   → Check comment input element after chrome_read_page()
   → chrome_click_element(comment box ref)

2. Input comment content
   → chrome_computer(action="type", ref=comment box ref, text=reviewed comment)
   (Reddit uses a contenteditable editor — use chrome_computer typing, not chrome_fill_or_select)
   → chrome_read_page() and confirm the editor content matches the reviewed comment before submitting

3. Click post button
   → chrome_click_element(post button ref)

4. ⚠️ Verify the comment actually posted (do NOT assume success)
   → chrome_computer(action="wait") to wait for the new comment or a result toast
   → chrome_read_page() and confirm the comment now appears under the post
   → If an error toast appears (e.g. "Something went wrong" / rate limit), treat as failure — go to error handling, do NOT record as success

5. Secure comment URL
   → Copy the real comment permalink from the rendered comment (not a guess)
```

### Step 7: Judge Potential Customer (Optional)

```
⚠️ CRITICAL: Judge accurately by referring to Step 3 analysis again

→ Refer to "Lead Selection Criteria" in leads/reddit.md
→ Classify as lead only users with actual problems (not hypothetical questions)

When lead discovered, update leads/reddit.md:
  - Username, subreddit, post URL
  - Post summary, selection reason, relevance
```

### Step 8: Update Tracking

```
Update tracking/reddit/[today's-date].md file:

1. Activity status table by subreddit:
   - Increment comment count for that subreddit by +1
   - Update last comment time

2. Add to activity log:
   ### [HH:MM] r/subreddit
   - **Post**: [Title](URL)
   - **Topic Summary**: One-line summary of post content
   - **Comment Link**: [Comment URL]
   - **Comment Content**:
   ```
   Full comment written
   ```

3. When potential customer discovered:
   - Update 'leads/reddit.md' when potential customer discovered
```

---

## File Reference Rules (Token Savings)

| File | Reference Timing |
|------|------------------|
| `resources/subreddits.md` | Step 1 (subreddit selection) |
| `resources/personalization_reddit.md` | Step 5 (review) |
| `resources/product.md` | Step 7 (potential customer judgment) |
| `leads/reddit.md` | Step 7 (lead criteria check) |

→ Reference only at relevant Step, don't read in advance

---

## Cautions

1. **Login Required**: Check Reddit account login status
2. **Rate Limiting**: Too fast activity risks account restrictions
3. **Community Rules**: Must follow each subreddit's rules
4. **Spam Prevention**: Absolutely NO copy-pasting same content
5. **Review Required**: Rewrite if any checklist item violated
6. **⚠️ Step 3 Required**: NEVER write comment without analyzing post content. Judging only by keywords can cause serious errors
7. **⚠️ Minimize mcp-chrome tokens**:
   - Don't pass entire context when calling mcp-chrome
   - Concisely summarize only essential information needed for each MCP call
   - E.g.: Only minimal instructions like "Navigate to [URL]", "Click comment box", "Type: [text]"
   - Prevent errors from excessive input tokens
8. **⚠️ Post Navigation**: Use chrome_navigate directly with URL instead of clicking post (prevents click errors)
9. **⚠️ Promotion blacklist**: In subreddits marked `Forbidden` in `resources/subreddits.md`, NEVER mention or link your product — provide value only. Violating strict communities (e.g. r/LocalLLaMA) gets you banned
