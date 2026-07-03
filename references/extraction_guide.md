# LinkedIn Post Extraction Guide

This guide covers the exact steps to extract post data from a LinkedIn activity feed
using the Claude-in-Chrome MCP tools.

---

## Prerequisites

Load Chrome MCP tools via ToolSearch before starting:
```
ToolSearch query: "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch"
```

Get the active tab ID:
```javascript
// Use mcp__claude-in-chrome__tabs_context_mcp to get tabId
```

---

## Step 1: Navigate to the activity feed

```
mcp__claude-in-chrome__navigate
url: https://www.linkedin.com/in/{username}/recent-activity/all/
```

Wait 3 seconds for the feed to load.

---

## Step 2: Initialize the extractor (run once)

Use `mcp__claude-in-chrome__javascript_tool` with `action: "javascript_exec"`:

```javascript
window._posts = window._posts || {};
window._extractPosts = function() {
  const articles = document.querySelectorAll('[role="article"]');
  let added = 0;
  articles.forEach((article) => {
    const allText = article.innerText || '';
    if (allText.length < 50) return;
    const impMatch = allText.match(/([\d,]+)\s*impression/i);
    if (!impMatch) return;
    const imp = parseInt(impMatch[1].replace(/,/g,''));
    const lines = allText.split('\n').map(l => l.trim()).filter(l =>
      l.length > 15 &&
      !l.includes('View my services') &&
      !l.includes('Like') && !l.includes('Comment') &&
      !l.includes('Repost') && !l.includes('Send')
    );
    const postText = lines.slice(0, 5).join(' ').substring(0, 350);
    if (!postText || postText.length < 20) return;
    const beforeImp = allText.substring(0, allText.search(/impression/i));
    const engNums = [...beforeImp.matchAll(/\n(\d+)\n/g)].map(m => parseInt(m[1]));
    const likes = engNums[0] || 0;
    const comments = engNums[1] || 0;
    const reposts = engNums[2] || 0;
    const timeMatch = allText.match(/(\d+[mhdw])\s*•/);
    const time = timeMatch ? timeMatch[1] : '';
    const hasDoc = !!article.querySelector('.document-s-container, [class*="document"]');
    const hasVideo = !!article.querySelector('video');
    const format = hasDoc ? 'document' : hasVideo ? 'video' : 'image_or_text';
    const key = imp + '_' + postText.substring(0, 40);
    if (!window._posts[key]) {
      window._posts[key] = { text: postText, imp, likes, comments, reposts, time, format };
      added++;
    }
  });
  return { total: Object.keys(window._posts).length, added };
};
// Run first extraction
window._extractPosts();
```

This should return `{ total: N, added: N }` with the first batch of visible posts.

---

## Step 3: Scroll and extract loop

LinkedIn's virtual DOM only renders 5 articles at a time. Physical computer scrolling
triggers the IntersectionObserver that swaps in new posts. JS `scrollBy`/`scrollTo` does NOT work.

**One scroll batch = 10 scroll events:**
```javascript
// Use mcp__claude-in-chrome__browser_batch with 10 computer scroll actions:
[
  {"name": "computer", "input": {"action": "scroll", "coordinate": [550, 400], "direction": "down", "amount": 25, "tabId": TAB_ID}},
  // ... repeat 9 more times
]
```

After each batch, extract:
```javascript
// mcp__claude-in-chrome__javascript_tool
window._extractPosts()
// Returns { total: X, added: Y }
```

**Keep scrolling until `total >= N` or `added == 0` for 2 consecutive batches** (feed ended).

If you see a "Show more results" button, click it:
```javascript
// mcp__claude-in-chrome__find
// Look for button containing "Show more"
// Then click it
```

---

## Step 4: Dump all data

```javascript
// mcp__claude-in-chrome__javascript_tool
JSON.stringify(Object.values(window._posts))
```

The output will be truncated if there are many posts. To get it in chunks:
```javascript
var posts = Object.values(window._posts);
posts.sort((a,b) => b.imp - a.imp);
// Get posts 0-25
JSON.stringify(posts.slice(0, 26))
// Then posts 26-50
JSON.stringify(posts.slice(26, 51))
```

---

## Step 5: Clean the text field

The text field may start with "Feed post number N" metadata. Strip it:
```javascript
function cleanText(t) {
  return t
    .replace(/^Feed post number \d+\s+/, '')
    .replace(/\d+ (hour|day|week|month)s? ago[^a-zA-Z]*/, '')
    .replace(/Visible to anyone on or off LinkedIn/, '')
    .replace(/^\W*/, '')
    .trim();
}
```

---

## Data schema

Each post object:
```json
{
  "text": "Post content preview (up to 350 chars)",
  "imp": 1234,
  "likes": 15,
  "comments": 3,
  "reposts": 1,
  "time": "2d",
  "format": "image_or_text | document | video"
}
```

**Note:** `comments` and `reposts` are parsed from isolated numbers before the impression count
in the DOM. They may be 0 even when the post has them, because LinkedIn renders "3 comments"
as text, not an isolated number. Treat likes as reliable; comments/reposts as approximate.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `window._posts` is undefined after session resume | Re-run Step 2 initialization |
| `added: 0` despite visible posts | Check if posts show impressions (own posts show analytics) |
| Feed stops loading | Look for "Show more results" button and click it |
| JavaScript tool InputValidationError | Use `action: "javascript_exec"` parameter |
| Scroll not advancing the feed | Make sure coordinate is on the feed area (550, 400) |
