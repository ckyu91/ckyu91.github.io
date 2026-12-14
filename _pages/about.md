---
layout: splash
permalink: /old/
title: "Kuan Yu Chen"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<style>
  .research-home {
    max-width: 1120px;
    margin: 0 auto;
    padding: clamp(1rem, 4vw, 3rem) 0.75rem 3rem;
  }

  .research-home .home-hero {
    display: grid;
    grid-template-columns: minmax(0, 1.65fr) minmax(0, 1fr);
    align-items: center;
    gap: clamp(1.5rem, 4vw, 3rem);
    padding: clamp(1.5rem, 5vw, 3.5rem);
    border-radius: 1.5rem;
    background: linear-gradient(135deg, #192a3a, #334155);
    color: #fff;
  }

  .research-home .home-name {
    margin: 0 0 0.8rem;
    font-size: clamp(2.4rem, 5.5vw, 4.5rem);
    line-height: 1.05;
    letter-spacing: -0.035em;
  }

  .research-home .home-question {
    max-width: 34ch;
    margin: 0 0 1rem;
    font-size: clamp(1.15rem, 2.4vw, 1.65rem);
    font-weight: 600;
    line-height: 1.35;
  }

  .research-home .home-intro {
    max-width: 55ch;
    margin: 0;
    color: #e2e8f0;
    line-height: 1.65;
  }

  .research-home .home-photo {
    display: block;
    width: 100%;
    max-width: 320px;
    aspect-ratio: 4 / 5;
    object-fit: cover;
    object-position: center;
    justify-self: center;
    border-radius: 1rem;
  }

  .research-home .home-links {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.75rem 1.25rem;
    margin-top: 1.5rem;
  }

  .research-home .home-links a {
    color: #fff;
    text-underline-offset: 0.2em;
  }

  .research-home .home-links .home-cta {
    padding: 0.55rem 0.9rem;
    border-radius: 0.45rem;
    background: #fff;
    color: #192a3a;
    font-weight: 700;
    text-decoration: none;
  }

  .research-home .home-cta:hover {
    background: #dbeafe;
  }

  .research-home a:focus-visible {
    outline: 2px solid currentColor;
    outline-offset: 4px;
  }

  .research-home .home-links a:focus-visible {
    outline-color: #fff;
  }

  .research-home .home-research {
    margin-top: clamp(2rem, 5vw, 3.5rem);
  }

  .research-home .home-projects {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }

  .research-home .home-project {
    display: flex;
    flex-direction: column;
    padding: clamp(1.2rem, 3vw, 1.75rem);
    border: 1px solid #64748b;
    border-radius: 1rem;
  }

  .research-home .home-project h3 {
    margin: 0 0 0.7rem;
    font-size: 1.2rem;
    line-height: 1.35;
  }

  .research-home .home-project p {
    margin: 0 0 1rem;
    line-height: 1.65;
  }

  .research-home .home-project p:last-child {
    margin-bottom: 0;
  }

  .research-home .home-project a {
    align-self: flex-start;
    margin-top: auto;
    text-underline-offset: 0.2em;
  }

  @media (max-width: 720px) {
    .research-home .home-hero,
    .research-home .home-projects {
      grid-template-columns: 1fr;
    }

    .research-home .home-photo {
      justify-self: start;
      max-width: 240px;
    }
  }

  @media (prefers-reduced-motion: no-preference) {
    .research-home .home-hero {
      animation: research-home-enter 450ms ease-out both;
    }

    .research-home .home-research {
      animation: research-home-enter 450ms ease-out 100ms both;
    }

    .research-home .home-cta {
      transition: background-color 150ms ease;
    }

    @keyframes research-home-enter {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  }
</style>

<div class="research-home">
  <header class="home-hero">
    <div>
      <h1 class="home-name">Kuan Yu Chen</h1>

      <p class="home-question">
        How do people make and revise judgments when the evidence is uncertain?
      </p>

      <p class="home-intro">
        I am a master's student in Educational Psychology and Counseling
        (Psychology major) at National Tsing Hua University. I study judgment
        and decision-making in legal contexts, with a focus on sentencing
        and how people respond to evidence that challenges their initial views.
      </p>

      <div class="home-links">
        <a class="home-cta" href="{{ '/cv/' | relative_url }}">View CV</a>
        <a href="{{ '/talks/' | relative_url }}">Talks and Presentations</a>
      </div>
    </div>

    <img
      class="home-photo"
      src="{{ site.author.avatar | prepend: '/images/' | relative_url | escape }}"
      alt="Kuan Yu Chen"
    >
  </header>

  <section class="home-research" aria-labelledby="home-research-title">
    <h2 id="home-research-title">Current Research</h2>

    <div class="home-projects">
      <article class="home-project">
        <h3>What changes a sentencing decision?</h3>
        <p>
          I examine how sentencing anchors, ambiguity in case evidence, and
          time pressure shape sentencing decisions and confidence. I also use
          individual judgments to simulate how different group decision rules
          might affect collective sentencing outcomes.
        </p>
        <a href="{{ '/talks/' | relative_url }}#psychonomic-2026">
          See the Psychonomic presentation
        </a>
      </article>

      <article class="home-project">
        <h3>When does conflicting evidence change someone's mind?</h3>
        <p>
          In an ongoing project, I examine what evidence people choose to seek
          after forming an initial judgment, how they evaluate evidence that
          conflicts with it, and when they revise their beliefs.
        </p>
        <a href="{{ '/files/research-demo/index.html' | relative_url }}">
          Try the research demo (in Mandarin)
        </a>
      </article>
    </div>
  </section>
</div>
