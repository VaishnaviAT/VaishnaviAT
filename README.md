<!-- ───────────────── HEADER ───────────────── -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:0f2937,100:0d1117&height=130&section=header&text=Vaishnavi%20A%20Tibeli&fontSize=38&fontColor=e2e8f0&fontAlignY=42&desc=Software%20Engineer%20%E2%80%A2%20Backend%20%26%20Full-Stack%20Systems&descAlignY=68&descSize=15&descColor=22d3ee" width="100%" />

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3200&pause=1200&color=22D3EE&center=true&vCenter=true&width=640&height=30&lines=Designing+systems+that+don%27t+drop+events+when+things+break.;TypeScript+%C2%B7+Node.js+%C2%B7+React+%C2%B7+PostgreSQL+%C2%B7+Redis;Clean+interfaces+on+top.+Fault+tolerance+underneath." alt="Tagline" />

  <br />

  <a href="mailto:vaishnavi.tibeli2@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=flat-square&logo=gmail&logoColor=22d3ee" alt="Email" /></a>
  &nbsp;
  <a href="https://github.com/VaishnaviAT?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0d1117?style=flat-square&logo=github&logoColor=22d3ee" alt="Repositories" /></a>
</div>

---

<!-- ───────────────── TERMINAL INTRO ───────────────── -->
```bash
$ whoami
> Vaishnavi A Tibeli — engineer who cares about what happens on the failure path.

$ cat philosophy.txt
> Most apps work on the happy path.
> Good engineering shows up when the network drops, a service returns 503,
> or a request arrives twice. I build for those moments.
```

---

<!-- ───────────────── FEATURED BUILD SPOTLIGHT ───────────────── -->
### Featured Build — [HookRelay](https://github.com/VaishnaviAT/hookrelay)

<table>
  <tr>
    <td width="62%" valign="top">
      <strong>Fault-Tolerant Webhook Delivery &amp; Replay Engine</strong><br /><br />
      Inspired by Stripe &amp; Svix. Replaces fragile <code>fetch()</code> calls with a durable pipeline that guarantees zero silent event loss under downstream outages.
      <ul>
        <li><strong>Transactional Outbox</strong> — atomic writes prevent dual-write bugs</li>
        <li><strong>HMAC-SHA256 Signing</strong> — timestamped + constant-time replay guard</li>
        <li><strong>Backoff + Jitter</strong> — smooth recovery without thundering herds</li>
        <li><strong>Circuit Breaker &amp; DLQ</strong> — fast-fail protection + 1-click replay</li>
      </ul>
      <a href="https://github.com/VaishnaviAT/hookrelay"><strong>→ View Repository &amp; Live Architecture</strong></a>
    </td>
    <td width="38%" valign="top" align="center">
      <strong>Resilience Benchmark</strong><br />
      <sub>120 events · 33% HTTP 503 fault rate</sub>
      <br /><br />
      <table>
        <tr>
          <td align="left">Naive <code>fetch()</code></td>
          <td align="right"><code>66.7%</code> (40 lost)</td>
        </tr>
        <tr>
          <td align="left"><strong>HookRelay</strong></td>
          <td align="right"><strong><code>100%</code> (0 lost)</strong></td>
        </tr>
      </table>
      <br />
      <sub><code>TypeScript</code> · <code>Node.js</code> · <code>React</code><br /><code>Redis/BullMQ</code> · <code>PostgreSQL</code></sub>
    </td>
  </tr>
</table>

---

<!-- ───────────────── ENGINEERING WORKFLOW (NATIVE MERMAID) ───────────────── -->
### How I Build

```mermaid
flowchart LR
    A["01 · Problem\nFind the real failure mode"] --> B["02 · Design\nKeep boundaries simple"]
    B --> C["03 · Build\nType-safe & testable"]
    C --> D["04 · Stress-Test\nBreak it & measure recovery"]
```

---

<!-- ───────────────── CLEAN ICON STACK ───────────────── -->
### Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,express,react,vite,postgres,redis,sqlite,docker,git,githubactions,vitest&theme=dark&perline=7" alt="Tech Stack" />
</div>

<br />

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>Backend &amp; APIs</strong><br />
      <sub>TypeScript · Node.js · Express · REST APIs · Webhook Security (HMAC)</sub>
    </td>
    <td width="33%" valign="top">
      <strong>Data &amp; Reliability</strong><br />
      <sub>PostgreSQL · SQLite · Redis · BullMQ · Outbox · Retries · DLQ</sub>
    </td>
    <td width="33%" valign="top">
      <strong>Frontend &amp; Delivery</strong><br />
      <sub>React · Vite · Docker · GitHub Actions CI · Vitest</sub>
    </td>
  </tr>
</table>

---

<!-- ───────────────── STATS ───────────────── -->
<div align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=VaishnaviAT&show_icons=true&hide_border=true&bg_color=0d1117&title_color=22d3ee&icon_color=22d3ee&text_color=cbd5e1&ring_color=22d3ee" alt="GitHub Stats" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VaishnaviAT&layout=compact&hide_border=true&bg_color=0d1117&title_color=22d3ee&text_color=cbd5e1" alt="Top Languages" />
</div>

<div align="center">
  <sub><i>Simple interfaces. Resilient systems. Always learning.</i></sub>
</div>
