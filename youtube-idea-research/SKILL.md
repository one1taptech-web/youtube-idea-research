---
name: "youtube-idea-research"
description: "Research what people actually search on YouTube in a niche (autocomplete demand + views of top and newest videos), rank the most-searched phrases, turn the best into video ideas and write the script for the chosen one. Use for \"find video ideas\", \"what's trending in my niche\", \"most searched topics\", \"research and write a script\"."
---

# YouTube Idea Research

Finds the most-searched phrases in a niche on YouTube, shows proof (views of the top and the newest videos), turns them into ranked video ideas, and writes the script for the idea the user picks. Free, no API key.

## Honest measurement (say this in the results)
YouTube does not publish search counts. This skill uses two real signals:
- **Search strength (0-100):** start at 100, take off 6 for every letter you must type after the first word before YouTube suggests the exact phrase, and 2 for every place it sits below the top of the suggestion list. Fewer letters and a higher place = more people search it. Phrase length doesn't count, so short popular phrases aren't pushed down by long ones. This is the same signal YouTube's own suggestions are built from.
- **Video proof:** views of the top 20 results (proven audience), median views of the 20 newest (is it hot right now?), and how many 100k+ videos exist (competition).
- **Opportunity** = strength × momentum, lowered when the top results are crowded.
Never invent numbers. If a source failed, say which one and show what you have.

## Step 1 - Ask (one AskUserQuestion call)
1. **Niche / seed topics** (2-5 seeds, e.g. "iphone tricks, battery drain, whatsapp tips"). If the user named a niche, propose seeds yourself and confirm.
2. **Region + language** of the audience (e.g. India + English/Hindi; YouTube results differ by country).
3. **Format:** Shorts/Reels (30-60 s) · Long YouTube video (3-10 min) · Both.
4. **Angle filter** (optional): e.g. only problems that can be solved with a phone feature/automation; exclude topics (e.g. gaming, politics).
Use sensible defaults when the user is away and say which ones you used.

## Step 2 - Run the research (pick the first route that works)
Write `ytresearch.py` from the Appendix (verbatim) to the working folder.
1. **A shell that can reach YouTube** (Claude Code on the user's computer, or any machine with internet): test with `curl -s -o /dev/null -w "%{http_code}" "https://suggestqueries.google.com/complete/search?client=firefox&ds=yt&q=a"` (200 = OK). Video stats also need `yt-dlp` (`pip install yt-dlp` or `brew install yt-dlp`).
   `python3 ytresearch.py --seeds "seed one,seed two" --gl IN --hl en --top 25 --out research` (add `--include "iphone|shortcut"` / `--exclude "game|free fire"` to stay on-topic; `--quick` for a fast first pass). It takes 3-10 minutes. Output: `research/research.md` + `research.json`.
2. **The user's computer through the desktop app** (`mcp__remote-devices__device_bash`, when present): run the same command there.
3. **A browser tool** (Claude in Chrome or the built-in browser), when no shell can reach YouTube (for example Claude's cloud workspace): open **https://example.com** (a plain page; don't run it on the suggestqueries page itself - browsers block `fetch` there, the script loads YouTube's suggestions as `<script>` JSONP instead). With the javascript tool run `window.__R = {seeds: ["seed one","seed two"], hl: "en", gl: "IN", top: 25, include: "", exclude: ""}` and then the whole `research_browser.js` from the Appendix. Poll `JSON.stringify({s: window.__R.status, p: window.__R.progress, f: window.__R.failed || 0})` every ~20 s until `done` (about 30-60 s per seed), then read `JSON.stringify(window.__R.results.map(d => [d.phrase, d.strength, d.letters_typed, d.rank, d.seen]))`. If the built-in browser blocks the script requests, use Claude in Chrome. For video proof of the top 8 phrases, open `https://www.youtube.com/results?search_query=<phrase>` and run `JSON.stringify([...document.querySelectorAll('ytd-video-renderer')].slice(0, 20).map(e => e.querySelector('#video-title')?.textContent.trim() + ' | ' + [...e.querySelectorAll('#metadata-line span')].map(x => x.textContent).join(' · ')))` (title | views · age). For recent momentum, also open the same search with `&sp=EgIIBA%3D%3D` (YouTube's "Upload date: This month" filter; YouTube no longer sorts search results by upload date) and take the median views of those. Or read the page text, or use a connected search/scrape tool on that URL.
4. If none of these exist, say so plainly and ask the user to open the chat in the Claude desktop app (or Claude Code). Don't guess demand from memory.

## Step 3 - Turn data into ideas (your judgment + the data)
- Group phrases that mean the same problem; the group's strength is its best phrase.
- For each of the top 5-10 groups write: the exact search phrase (use it as the title start), why people search it (the real problem), the solution/angle that fits the creator (e.g. built-in feature → tutorial; automation; NFC tag), a hook line, proof numbers (strength, top/median/recent views, 100k+ count) and a verdict (🔥 go now / ✅ solid / ⚠️ crowded / ❌ skip and why).
- Prefer: high strength + high recent views + not too crowded + something the creator can genuinely solve and show. Say if the creator's angle is weaker than existing videos.
- Present a ranked table, then your top pick and one alternate. Ask which one to script.

## Step 4 - Write the script (for the picked idea)
Ask first only what changes the script (spoken language mix, length, CTA); otherwise use the defaults below.
**Short / Reel (30-60 s):** hook in the first 1.5 s that names the search problem (no "hi guys") → why it matters (a real, specific consequence) → the solution in 2-4 visual beats → proof/demo moment → one CTA (comment a keyword / DM / follow). Include a "save this" line with a practical reason. Make the "send this to …" line fresh each time.
**Long video (3-10 min):** 0-15 s hook + promise using the exact search phrase → 15-40 s credibility/demo of the result → chapters with one step each (what to tap, what you'll see) → common mistakes / FAQ → recap + CTA + "watch next".
Format every script as a table or list with columns: time · spoken line · on-screen text (2-5 words, ALL CAPS) · visual/B-roll/screen recording to capture. Then add: 3 title options (search phrase first), a thumbnail idea (describe only; don't make it unless asked), description first 2 lines, 10-15 tags from the research phrases, and chapters for long videos.
Writing rules: sound like a real person talking, short sentences, no AI filler ("In today's fast-paced world", "Let's dive in", "game-changer"), no fake stats, first person from the creator's own perspective (gender and voice as the creator, never as someone in the story). Write the script in the language the creator speaks on camera; ask if unsure.
Deliver the script in the reply (or as a doc if the user wants to keep/share it).

## Help - when you're stuck
- **`curl` gives 000/403 or "blocked":** that shell has no internet access to YouTube (normal in Claude's cloud workspace). Use route 2 or 3.
- **yt-dlp errors ("Sign in to confirm you're not a bot", HTTP 429):** wait 10-15 min, update it (`pip install -U yt-dlp`), lower `--top`, or skip video stats with `--no-videos` and collect proof for the top 5 through the browser.
- **All strengths are 0:** the phrases are too long/rare. Use shorter seeds ("iphone battery" not "how to fix iphone battery drain fast 2026").
- **Results in the wrong language/region:** set `--gl` (country code, e.g. IN, US, GB) and `--hl` (en, hi).
- **Too many off-topic phrases:** use `--include` with a regex of must-have words and `--exclude` for unwanted ones.
- **Browser route: no results / `failed` count high:** run it from https://example.com, not the suggest page. If the built-in browser blocks the script requests, switch to Claude in Chrome. If a site asks for access, approve it in the browser prompt.

## Appendix

### ytresearch.py
```python
#!/usr/bin/env python3
"""ytresearch - free YouTube demand research (no API key). Needs internet to YouTube + yt-dlp for the video stats.
Usage: python3 ytresearch.py --seeds "iphone tricks,battery drain" [--hl en --gl IN --top 25 --out research] [--no-videos]
What it measures (YouTube publishes no search volumes, so these are honest proxies):
  strength  0-100  100 minus 6 per letter typed after the first word before YouTube suggests the exact phrase, minus 2 per place below the top
  seen      how many different expansions suggested it (breadth of demand)
  top_views / median_views   views of the top 20 results for that phrase (proven audience)
  recent_views               median views of the 20 newest videos (is it trending NOW?)
  big_videos                 results with 100k+ views (competition / proof)
  opportunity                strength x momentum, discounted when the top results are already very crowded
"""
import json, os, re, sys, time, argparse, statistics, subprocess, string, urllib.parse, urllib.request
from concurrent.futures import ThreadPoolExecutor

UA = {"User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/124 Safari/537.36"}
_cache = {}
def suggest(q, hl, gl):
    k = (q, hl, gl)
    if k in _cache: return _cache[k]
    url = "https://suggestqueries.google.com/complete/search?client=firefox&ds=yt&hl=%s&gl=%s&q=%s" % (hl, gl, urllib.parse.quote(q))
    for i in range(3):
        try:
            raw = urllib.request.urlopen(urllib.request.Request(url, headers=UA), timeout=15).read().decode("utf-8", "replace")
            out = [s.lower().strip() for s in json.loads(raw)[1]]; _cache[k] = out; time.sleep(.12); return out
        except Exception as e:
            err = e; time.sleep(1.5 * (i + 1))
    print("  ! suggest failed for %r: %s" % (q, err), file=sys.stderr); _cache[k] = []; return []

TEMPLATES = ["{s}", "{s} {l}", "how to {s}", "{s} kaise", "best {s}", "{s} for", "{s} not working", "why {s}", "{s} tips", "{s} vs", "{s} hindi", "{s} 2026"]
def expand(seeds, hl, gl, deep=True):
    pool = {}
    qs = []
    for s in seeds:
        for t in TEMPLATES:
            if "{l}" in t:
                if deep: qs += [t.format(s=s, l=l) for l in string.ascii_lowercase]
            else: qs.append(t.format(s=s))
    print("expanding %d queries ..." % len(qs), file=sys.stderr)
    with ThreadPoolExecutor(6) as ex:
        for q, res in zip(qs, ex.map(lambda q: suggest(q, hl, gl), qs)):
            for pos, p in enumerate(res):
                d = pool.setdefault(p, {"phrase": p, "seen": 0, "best_pos": 99}); d["seen"] += 1; d["best_pos"] = min(d["best_pos"], pos)
    return pool

def strength(phrase, hl, gl):
    """typed letters needed before YouTube suggests this exact phrase (strict). 0-100, higher = more searched."""
    # 100, minus 6 per letter typed after the first word, minus 2 per place below the top of the list.
    # Phrase length doesn't count, so long phrases aren't favoured over short popular ones.
    first = min(len(phrase), max(3, len(phrase.split()[0]) if phrase.split() else 3))
    for L in range(first, len(phrase) + 1):
        res = suggest(phrase[:L], hl, gl)
        if phrase in res:
            pos = res.index(phrase)
            return float(max(0, 100 - 6 * (L - first) - 2 * pos)), L, pos
    return 0.0, None, None

def ytsearch(q, n=20, by_date=False):
    pre = "ytsearchdate%d:" % n if by_date else "ytsearch%d:" % n
    try:
        r = subprocess.run(["yt-dlp", "--encoding", "utf-8", "--flat-playlist", "-J", pre + q], capture_output=True, text=True, timeout=180)
        es = json.loads(r.stdout).get("entries", [])
    except Exception as e:
        print("  ! yt-dlp failed for %r: %s" % (q, e), file=sys.stderr); return []
    return [{"id": e.get("id"), "title": e.get("title"), "channel": e.get("channel") or e.get("uploader"), "views": e.get("view_count") or 0,
             "duration": e.get("duration") or 0} for e in es if e]

def video_stats(phrase):
    top = ytsearch(phrase); new = ytsearch(phrase, by_date=True); v = [x["views"] for x in top]; nv = [x["views"] for x in new]
    return {"top_views": max(v) if v else 0, "median_views": int(statistics.median(v)) if v else 0, "big_videos": sum(1 for x in v if x >= 100000),
            "recent_views": int(statistics.median(nv)) if nv else 0, "shorts_share": round(sum(1 for x in top if 0 < x["duration"] <= 60) / max(1, len(top)), 2),
            "examples": [{"title": x["title"], "channel": x["channel"], "views": x["views"], "url": "https://youtu.be/%s" % x["id"]} for x in sorted(top, key=lambda x: -x["views"])[:5]]}

def opportunity(r):
    import math
    mom = math.log10(1 + r.get("recent_views", 0)) / 6; crowd = 1 / (1 + r.get("big_videos", 0) / 10)
    return round(r["strength"] * (0.55 + 0.45 * min(1, mom)) * (0.6 + 0.4 * crowd), 1)

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", required=True); ap.add_argument("--hl", default="en"); ap.add_argument("--gl", default="IN")
    ap.add_argument("--top", type=int, default=25); ap.add_argument("--out", default="research"); ap.add_argument("--no-videos", action="store_true")
    ap.add_argument("--include", default="", help="regex: keep only phrases matching (e.g. 'iphone|shortcut')"); ap.add_argument("--exclude", default="")
    ap.add_argument("--quick", action="store_true", help="skip the a-z expansion (faster, less complete)")
    a = ap.parse_args(); seeds = [s.strip().lower() for s in a.seeds.split(",") if s.strip()]; os.makedirs(a.out, exist_ok=True)
    pool = expand(seeds, a.hl, a.gl, deep=not a.quick)
    cand = [p for p in pool.values() if (not a.include or re.search(a.include, p["phrase"])) and not (a.exclude and re.search(a.exclude, p["phrase"]))]
    cand.sort(key=lambda d: (-d["seen"], d["best_pos"])); cand = cand[:max(a.top * 3, 40)]
    print("scoring %d phrases (pool %d) ..." % (len(cand), len(pool)), file=sys.stderr)
    with ThreadPoolExecutor(4) as ex:
        for d, (s, L, pos) in zip(cand, ex.map(lambda d: strength(d["phrase"], a.hl, a.gl), cand)): d.update(strength=s, letters_typed=L, rank_at_that_point=pos)
    cand = [d for d in cand if d["strength"] > 0]; cand.sort(key=lambda d: (-d["strength"], -d["seen"])); cand = cand[:a.top]
    if not a.no_videos:
        print("collecting video stats for %d phrases ..." % len(cand), file=sys.stderr)
        with ThreadPoolExecutor(3) as ex:
            for d, st in zip(cand, ex.map(lambda d: video_stats(d["phrase"]), cand)): d.update(st)
    for d in cand: d["opportunity"] = opportunity(d)
    cand.sort(key=lambda d: -d["opportunity"])
    meta = {"seeds": seeds, "hl": a.hl, "gl": a.gl, "date": time.strftime("%Y-%m-%d %H:%M"), "pool_size": len(pool), "queries": len(_cache)}
    json.dump({"meta": meta, "results": cand}, open(os.path.join(a.out, "research.json"), "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    with open(os.path.join(a.out, "research.md"), "w", encoding="utf-8") as f:
        f.write("# YouTube demand research - %s\nSeeds: %s | region %s | language %s | %d autocomplete queries, %d unique phrases\n\n" % (meta["date"], ", ".join(seeds), a.gl, a.hl, meta["queries"], meta["pool_size"]))
        f.write("| # | Search phrase | Strength | Letters typed | Seen | Top views | Median views | Recent median | 100k+ videos | Opportunity |\n|---|---|---|---|---|---|---|---|---|---|\n")
        for i, d in enumerate(cand, 1):
            f.write("| %d | %s | %s | %s | %d | %s | %s | %s | %s | %s |\n" % (i, d["phrase"], d["strength"], d["letters_typed"], d["seen"], "{:,}".format(d.get("top_views", 0)),
                    "{:,}".format(d.get("median_views", 0)), "{:,}".format(d.get("recent_views", 0)), d.get("big_videos", "-"), d["opportunity"]))
        f.write("\nStrength = 100, minus 6 per letter typed after the first word before YouTube suggests the exact phrase, minus 2 per place below the top (a proxy: YouTube does not publish search counts).\n")
    print(open(os.path.join(a.out, "research.md"), encoding="utf-8").read())

if __name__ == "__main__": main()
```

### research_browser.js
```javascript
// Run in a browser tab opened at https://example.com (a plain page; YouTube's suggest service is loaded as <script> JSONP, which browsers allow - fetch() from the suggest page is blocked).
// 1st call: window.__R = {seeds:["iphone tricks"], hl:"en", gl:"IN", top:25, include:""}; then paste this whole script. Poll window.__R.status until "done".
(async () => {
  const R = window.__R; R.status = "expanding"; R.cache = R.cache || {}; const L = "abcdefghijklmnopqrstuvwxyz".split(""); let cbn = 0;
  const jsonp = q => new Promise(res => { const name = "__sq" + (cbn++); const s = document.createElement("script"); let fin = false;
    const done = v => { if (fin) return; fin = true; window[name] = () => {}; s.remove(); res(v); };
    window[name] = d => done(d[1].map(x => (Array.isArray(x) ? x[0] : x).toLowerCase().trim())); s.onerror = () => done(null); setTimeout(() => done(null), 8000);
    s.src = `https://suggestqueries.google.com/complete/search?client=youtube&ds=yt&hl=${R.hl}&gl=${R.gl}&jsonp=${name}&q=${encodeURIComponent(q)}`; document.head.appendChild(s); });
  const sug = async q => { if (R.cache[q]) return R.cache[q]; for (let i = 0; i < 3; i++) { const v = await jsonp(q); if (v) return R.cache[q] = v; await new Promise(r => setTimeout(r, 1500 * (i + 1))); } R.failed = (R.failed || 0) + 1; return R.cache[q] = []; };
  const T = ["{s}", "how to {s}", "{s} kaise", "best {s}", "{s} for", "{s} not working", "why {s}", "{s} tips", "{s} vs", "{s} hindi"];
  let qs = []; for (const s of R.seeds) { T.forEach(t => qs.push(t.replace("{s}", s))); L.forEach(l => qs.push(s + " " + l)); }
  const pool = {}; for (let i = 0; i < qs.length; i += 8) { const res = await Promise.all(qs.slice(i, i + 8).map(sug));
    res.forEach(arr => arr.forEach((p, pos) => { const d = pool[p] = pool[p] || {phrase: p, seen: 0, best_pos: 99}; d.seen++; d.best_pos = Math.min(d.best_pos, pos); })); R.progress = `${i + 8}/${qs.length}`; }
  let c = Object.values(pool).filter(d => (!R.include || new RegExp(R.include).test(d.phrase)) && !(R.exclude && new RegExp(R.exclude).test(d.phrase)))
    .sort((a, b) => b.seen - a.seen || a.best_pos - b.best_pos).slice(0, Math.max((R.top || 25) * 3, 40));
  R.status = "scoring";
  // Strength 0-100: 100, minus 6 for every letter typed after the first word, minus 2 for every place below the top of the list.
  // Phrase length does not count, so long phrases aren't favoured over short popular ones.
  for (let i = 0; i < c.length; i += 4) { await Promise.all(c.slice(i, i + 4).map(async d => { const p = d.phrase, first = Math.min(p.length, Math.max(3, p.split(" ")[0].length)); d.strength = 0;
    for (let n = first; n <= p.length; n++) { const r = await sug(p.slice(0, n)); const k = r.indexOf(p);
      if (k >= 0) { d.letters_typed = n; d.rank = k + 1; d.strength = Math.max(0, 100 - 6 * (n - first) - 2 * k); break; } } })); R.progress = `scored ${Math.min(i + 4, c.length)}/${c.length}`; }
  R.results = c.filter(d => d.strength > 0).sort((a, b) => b.strength - a.strength || b.seen - a.seen).slice(0, R.top || 25);
  R.pool_size = Object.keys(pool).length; R.queries = Object.keys(R.cache).length; R.status = "done";
})().catch(e => { window.__R.status = "error: " + e; });
```