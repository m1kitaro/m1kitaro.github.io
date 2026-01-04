---
layout: default
title: Mikitaro Oka
---

<style>
  :root {
    color-scheme: light;
  }

  body {
    font-family: "Inter", "Segoe UI", "Helvetica Neue", sans-serif;
    background: radial-gradient(circle at top, #0f172a 0%, #0b1120 45%, #020617 100%);
    color: #e2e8f0;
    margin: 0;
  }

  .page {
    max-width: 980px;
    margin: 0 auto;
    padding: 64px 24px 96px;
  }

  .hero {
    display: grid;
    gap: 20px;
    padding: 40px;
    border-radius: 28px;
    background: linear-gradient(135deg, rgba(30, 41, 59, 0.92), rgba(15, 23, 42, 0.9));
    box-shadow: 0 24px 60px rgba(15, 23, 42, 0.55);
    border: 1px solid rgba(148, 163, 184, 0.2);
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: "";
    position: absolute;
    inset: -120px 40% auto -120px;
    height: 240px;
    background: radial-gradient(circle, rgba(56, 189, 248, 0.45) 0%, rgba(15, 23, 42, 0) 70%);
    pointer-events: none;
  }

  .hero h1 {
    font-size: clamp(2.4rem, 4vw, 3.2rem);
    margin: 0;
    letter-spacing: 0.02em;
  }

  .hero p {
    font-size: 1.05rem;
    color: #cbd5f5;
    max-width: 480px;
    margin: 0;
  }

  .pill-row {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
  }

  .pill {
    padding: 6px 14px;
    border-radius: 999px;
    font-size: 0.85rem;
    background: rgba(14, 165, 233, 0.16);
    color: #7dd3fc;
    border: 1px solid rgba(14, 165, 233, 0.3);
  }

  .section-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 32px;
  }

  .card {
    background: rgba(15, 23, 42, 0.8);
    border: 1px solid rgba(148, 163, 184, 0.15);
    border-radius: 20px;
    padding: 20px 22px;
    box-shadow: 0 20px 40px rgba(2, 6, 23, 0.4);
  }

  .card h2 {
    font-size: 1.1rem;
    margin: 0 0 12px;
    color: #e2e8f0;
  }

  .timeline {
    display: grid;
    gap: 12px;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .timeline li {
    padding: 10px 12px;
    border-radius: 14px;
    background: rgba(30, 41, 59, 0.6);
    border: 1px solid rgba(148, 163, 184, 0.12);
  }

  .tag-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .tag-list li {
    display: flex;
    gap: 10px;
    align-items: center;
    background: rgba(30, 41, 59, 0.55);
    padding: 10px 12px;
    border-radius: 14px;
    border: 1px solid rgba(148, 163, 184, 0.12);
  }

  .tag {
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    color: #38bdf8;
    text-transform: uppercase;
  }

  .contact {
    display: grid;
    gap: 12px;
  }

  .contact a {
    color: #7dd3fc;
    text-decoration: none;
  }

  .contact-card {
    display: flex;
    flex-direction: column;
    gap: 8px;
    background: rgba(30, 41, 59, 0.6);
    padding: 16px;
    border-radius: 16px;
    border: 1px solid rgba(148, 163, 184, 0.12);
  }
</style>

<div class="page">
  <section class="hero">
    <h1>Mikitaro Oka</h1>
    <p>プロダクトとチームの価値を高めるために、技術・プロセス・ユーザー体験の三軸で価値を届けています。</p>
    <div class="pill-row">
      <span class="pill">System Integrator</span>
      <span class="pill">Financial Securities</span>
      <span class="pill">Scrum</span>
      <span class="pill">Cloud Architecture</span>
    </div>
  </section>

  <div class="section-grid">
    <section class="card">
      <h2>Work Experience</h2>
      <ul class="timeline">
        <li><strong>System Integrator</strong> — 2012/04-2020/02</li>
        <li><strong>Financial Securities Company</strong> — 2020/03-</li>
      </ul>
    </section>

    <section class="card">
      <h2>Certification</h2>
      <ul class="tag-list">
        <li><span class="tag">2011</span>ITパスポート</li>
        <li><span class="tag">2015</span>ITIL Foundation</li>
        <li><span class="tag">2019</span>Oracle認定Javaプログラマ Silver SE 8</li>
        <li><span class="tag">2018</span>認定スクラムマスター</li>
        <li><span class="tag">2019</span>認定スクラムプロダクトオーナー</li>
        <li><span class="tag">2019</span><a href="https://www.scaledagile.com/certification-and-exam-information-sa/">SAFe® 4 Agilist</a></li>
        <li><span class="tag">2021</span>AWS Certified Solutions Architect – Associate</li>
        <li><span class="tag">2023</span><a href="https://www.ntaa.or.jp/">認定テクニカルアナリスト</a></li>
      </ul>
    </section>

    <section class="card">
      <h2>Contact</h2>
      <div class="contact">
        <div class="contact-card">
          <strong>Email</strong>
          <span>info at mikitaro.net</span>
        </div>
      </div>
    </section>
  </div>
</div>
