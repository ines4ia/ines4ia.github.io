---
title: "Third Pernambuco Summer School on Software Engineering (AI×SE 2026)"
date: 2026-10-09
dateLabel: "December 7–11, 2026"
pinned: true
pinnedUntil: 2026-12-11T23:59:59-03:00
tag: "Summer School"
image: "/img/events/summer-school-2026.svg"
summary: "AI-Driven Software Engineering: Challenges and Opportunities — December 7–11, 2026, Japaratinga, Alagoas, Brazil."
---

<div class="notice" id="boat-tour">
  <div class="notice-qr">
    <a href="https://forms.gle/H1fDabyrWiHdsgqi8" target="_blank" rel="noopener"><img src="/img/events/boat-tour-confirmation-qr.png" alt="QR code for the boat tour confirmation form" width="132" height="132"></a>
    <p><strong>Please confirm</strong> your participation:<br><a href="https://forms.gle/H1fDabyrWiHdsgqi8" target="_blank" rel="noopener">open the form</a></p>
  </div>
  <p class="notice-label">Important · Boat Tour, Wednesday, Dec 9</p>
  <p class="notice-lead"><strong>Meet at 08:00 · the boat leaves at 09:00.</strong> The earlier we board, the better, so please be on time.</p>
  <div class="notice-cols">
    <div>
      <p class="notice-head">Itinerary</p>
      <ol>
        <li><strong>Natural pool:</strong> our first stop, where we stay for about 60 minutes.</li>
        <li><strong>Restaurant stop:</strong> a break to rehydrate with water, coconut water, juice, and more.</li>
        <li><strong>Back to the boat</strong> and return to the hotel (around 12:00, before lunch).</li>
      </ol>
    </div>
    <div>
      <p class="notice-head">What to bring</p>
      <ul>
        <li>Water</li>
        <li>Sunscreen</li>
        <li>A cap or hat, and a shirt with UV protection</li>
        <li>Comfortable sandals</li>
      </ul>
    </div>
  </div>
</div>

## Overview

The **Third Pernambuco Summer School on Software Engineering (AI×SE 2026)** is a five-day intensive school bringing together leading researchers and practitioners to explore the rapidly evolving intersection between Artificial Intelligence and Software Engineering. The school welcomes **academic researchers, PhD and MSc students, and industry practitioners** who are interested in understanding and shaping how AI is transforming software engineering practice and research.

The school is organized by the **Informatics Center (CIn)** of the **Federal University of Pernambuco (UFPE)**.

AI is fundamentally reshaping how software is conceived, built, tested, and maintained. Large language models now generate, explain, and refactor code; autonomous agents navigate complex engineering workflows with minimal human supervision; and empirical studies are increasingly powered by AI-based analysis pipelines. At the same time, Software Engineering methods (formal specification, testing theory, program analysis, and human factors) provide the rigorous foundations that AI-based systems urgently need. This school addresses *both* directions: AI as a tool for engineering software, and Software Engineering as a discipline for building trustworthy AI.

## Goals

- Expose researchers and practitioners to cutting-edge topics at the AI×SE intersection.
- Foster interactions between participants and invited lecturers from academia and industry.
- Provide a forum for participants to present and receive feedback on their research and practical experiences.
- Stimulate new research collaborations and industry–academia partnerships within the Brazilian and international communities.

## Invited Lecturers

<div class="lecturers">
<div class="lecturer" id="lecturer-abreu">
  <h3 class="lecturer-name"><a href="https://ruimaranhao.com/">Rui Abreu</a></h3>
  <p class="lecturer-affil">Meta &amp; University of Porto, Portugal</p>
  <p class="lecturer-talk">Risk-Aware Software Engineering: Predicting Failure Before Code Lands</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>Every code change is a bet on production. Most land safely; a few cause severe incidents (SEVs) that are expensive, disruptive, and hard to anticipate from the pull request (diff) alone. This course presents the Diff Risk Score (DRS), an AI-powered system developed at Meta that predicts, before a change lands, how likely it is to cause a production incident. Built on fine-tuned Llama models, DRS reads the diff and its metadata and assigns a continuous risk score, highlighting the lines and hunks that drive it. We cover the full pipeline: formulating SEV prediction as a learning problem, calibration and percentile-based gating, and deployment at scale. Low-risk diffs bypass traditional bottlenecks such as code freezes, while the riskiest changes are routed to deeper review and specialised workflows such as the Risky Diff Reviewer. We then turn to explainability, using attention to show why a change is flagged, and close with open problems: configuration risk, agentic mitigation, and the fundamental trade-off between shipping fast and staying reliable.</p>
  </details>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Rui Abreu is with Meta and the University of Porto (FEUP), Portugal, where he is a Full Professor of Software Engineering. His research focuses on software testing and fault diagnosis, software security and vulnerability detection, AI-assisted software engineering — including risk prediction for code changes at scale — and quantum software engineering. He was previously an Associate Professor at Instituto Superior Técnico (University of Lisbon), a Visiting Researcher at Google NYC, a Member of Research Staff at Xerox PARC, a Visiting Faculty Member at Carnegie Mellon University, and the founding Head of Engineering at DashDash/Rows. He holds a Ph.D. in Computer Science from Delft University of Technology (2009). His work has received several best paper awards, including an ACM SIGSOFT Distinguished Paper Award at ESEC/FSE 2019, and he is an IEEE Senior Member.</p>
  </details>
</div>
<div class="lecturer" id="lecturer-monperrus">
  <h3 class="lecturer-name"><a href="http://monperrus.net">Martin Monperrus</a></h3>
  <p class="lecturer-affil">KTH Royal Institute of Technology, Sweden</p>
  <p class="lecturer-talk">Software Engineering in the Latent Space</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>Programs are symbolic objects, discrete, structured and executable. Yet inside large language models, programs, bugs, patches, tests and specifications exist implicitly as vectors. This course introduces software engineering in the latent space, which revisits core software engineering problems by working directly on these internal representations. The guiding hypothesis is a duality between symbolic programs and their continuous counterparts, in which latent geometry faithfully captures program semantics. If the duality holds, a gradient step could move toward a bug fix before a single token is written. We cover representation: the residual stream, the linear representation hypothesis, and rigorous probing. We then ask what code models encode about types, data flow, execution state and bugs, and whether those encodings stay stable across models, languages and semantics-preserving rewrites.</p>
  </details>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Martin Monperrus is Professor of Software Technology at KTH Royal Institute of Technology, Sweden, where he holds a Chair from the Wallenberg Autonomous Systems and Software Program (WASP). His research focuses on AI-assisted coding, automated program repair, and software engineering. He was previously an associate professor at the University of Lille and affiliated researcher at Inria (France), and a research associate at Darmstadt University of Technology (Germany). He holds a Ph.D. from the University of Rennes (2008). His 2009 paper on learning-based code completion, co-authored with Marcel Bruch and Mira Mezini, laid the foundations for tools such as GitHub Copilot and received the ACM SIGSOFT Impact Paper Award (2024); he was elevated to IEEE Fellow (Class of 2026).</p>
  </details>
</div>
<div class="lecturer" id="lecturer-lammel">
  <h3 class="lecturer-name"><a href="https://www.softlang.org/rlaemmel:home">Ralf Lämmel</a></h3>
  <p class="lecturer-affil">University of Koblenz, Germany</p>
  <p class="lecturer-talk">AI-Based Software Vulnerability Detection</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>The increasing adoption of Artificial Intelligence (AI) in software engineering is reshaping how software vulnerabilities are identified and assessed. Learning-based approaches, ranging from pretrained code representations to Large Language Models (LLMs), promise to complement traditional static analysis by capturing complex patterns in source code. Yet, despite impressive benchmark results, fundamental questions remain about what these models actually learn, how reliably they distinguish vulnerable from secure code, and whether their capabilities generalize beyond the data on which they were trained.</p>
    <p>This lecture series provides a structured exploration of AI-based software vulnerability detection, progressing from foundational concepts and practical methods to advanced research on model representations and generalization. We begin by comparing learning-based vulnerability detection with conventional static analysis, examining their respective strengths, limitations, and underlying assumptions. We then discuss the construction and characteristics of vulnerability datasets, common evaluation pitfalls, and baseline detection approaches using CodeBERT and LLMs.</p>
    <p>Interactive hands-on lab sessions accompany the lectures, allowing participants to directly inspect models, datasets, and representation metrics in code.</p>
    <p>Building on these foundations, the lectures introduce deeper concepts in representation learning, including embedding geometry, contrastive learning, and out-of-distribution (OOD) detection. Particular attention is given to how the structure of learned representations can reveal model behaviour that, for example, internal LLM confidence metrics fail to capture.</p>
    <p>The series culminates in a detailed case study investigating the <strong>generalization boundaries of AI-based vulnerability detection</strong>. Through carefully controlled experiments involving vulnerable and patched code pairs, we examine how CodeBERT and Qwen2.5-Coder behave under shifts in vulnerability patterns, software projects, and time. We explore how calibrated embedding geometry can expose unfamiliar inputs, characterize degradation in detection reliability, and explain characteristics of false positives.</p>
    <p>Ultimately, the lecture series aims to bridge practical AI-based vulnerability detection with a deeper understanding of <strong>when, why, and how learned models fail to generalize</strong>.</p>
    <p><em>Acknowledgement:</em> The material for the lecture series was prepared jointly with Konstantin Ievtushenko (SoftLang Team), also drawing from his recently completed MSc thesis. The final study on the generalization boundaries in AI-based vulnerability detection is available as a preprint: <a href="https://arxiv.org/abs/2610.14296">arXiv:2610.14296</a> (Konstantin Ievtushenko, Ralf Lämmel, and Jan Jürjens; under review).</p>
  </details>
  <p class="lecturer-material"><a href="https://cloud.uni-koblenz.de/s/AALD6q4yMMsBqsq" target="_blank" rel="noopener">Lecture material</a> <span>(slides and resources, University of Koblenz cloud)</span></p>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Ralf Lämmel is Professor of Computer Science at the University of Koblenz, Germany, where he leads the Software Languages research group. His research focuses on software language engineering, program transformation, reverse and re-engineering, program comprehension, and model-driven engineering, and more recently on knowledge graphs, ontologies, and the use of AI in software engineering. He has held research and engineering positions at Facebook (Meta), Microsoft, Vrije Universiteit Amsterdam, CWI (the Netherlands), the University of L'Aquila, and the University of Rostock. He is a co-founder of the Software Language Engineering (SLE) conference and the GTTSE summer school series, and the author of <em>Software Languages: Syntax, Semantics, and Metaprogramming</em> (Springer, 2018), a Choice Outstanding Academic Title in 2019.</p>
  </details>
</div>
<div class="lecturer" id="lecturer-soares">
  <h3 class="lecturer-name"><a href="https://gustavoasoares.github.io/">Gustavo Soares</a></h3>
  <p class="lecturer-affil">Google</p>
  <p class="lecturer-talk">Software Engineering in the Age of AI+SE: Building Agents with Agents</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>Is it AI for Software Engineering, or Software Engineering for AI? Today, that boundary is disappearing into AI+SE. Software itself looks different now: building agents is part of modern software engineering, not just writing traditional code, and we increasingly use agents alongside classic SE tools to build and improve other agents. In this short course, we will cover core agent concepts and key papers, get hands-on experience building a simple agent, and explore real-world research challenges and techniques for benchmarking, debugging agents, evaluating human-AI interaction, and supporting continuous learning.</p>
  </details>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Gustavo Soares is with Google. His research focuses on program synthesis techniques and tools to help developers, students, and end users, including learning program transformations from examples. He was previously a Researcher at Microsoft, working in the PROSE team, an assistant professor at the Federal University of Campina Grande (UFCG), Brazil, and a postdoctoral visiting researcher at UC Berkeley. He holds a Ph.D. in Computer Science from UFCG (2014), during which he visited North Carolina State University and interned at Microsoft Research. His work on programming-by-example contributed to tools deployed in Windows as PowerShell commands and to the Microsoft PROSE framework.</p>
  </details>
</div>
<div class="lecturer" id="lecturer-vasilescu">
  <h3 class="lecturer-name"><a href="https://bvasiles.github.io/">Bogdan Vasilescu</a></h3>
  <p class="lecturer-affil">Carnegie Mellon University, USA</p>
  <p class="lecturer-pending">Title to be announced.</p>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Bogdan Vasilescu is an Associate Professor in the School of Computer Science at Carnegie Mellon University, USA, and a member of the Software and Societal Systems Department, where he leads the STRUDEL lab (Socio-Technical Research Using Data Excavation). His research focuses on the socio-technical aspects of software development, including the health and sustainability of open-source ecosystems, diversity and human factors, and the impact of AI on software development practices. He was previously a postdoctoral researcher at UC Davis. He holds a Ph.D. in Computer Science from Eindhoven University of Technology (2014), whose dissertation received the Best Dissertation Award from the Institute for Programming Research and Algorithmics. He co-chaired the MSR 2023 program committee, is an Associate Editor of ACM TOSEM, and received Distinguished Reviewer Awards at ASE 2018 and ESEC/FSE 2021.</p>
  </details>
</div>
<div class="lecturer" id="lecturer-pinto">
  <h3 class="lecturer-name"><a href="https://www.gustavopinto.org">Gustavo Pinto</a></h3>
  <p class="lecturer-affil">Federal University of Pará (UFPA) &amp; iFood, Brazil</p>
  <p class="lecturer-talk">Building Agent Harnesses We Can Trust</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>Much of what looks like agent failure is harness failure: the agent does what its surroundings declare, reward, and reveal, and those surroundings are often wrong in ways that mislead the people overseeing it. This talk draws on three empirical studies, each examining one point in the loop with industrial data from a large company. Before the agent acts, skills declare what it may do: in 502 skills from an enterprise catalog, one in three describes a different level of autonomy than its body encodes, and the riskiest commands sit in skills whose labels do not advertise them. After it acts, coverage reports what tests check: across eight agent-assisted repositories, up to 30 percent of tests assert only that a value exists, and files with full line coverage kill no mutants, yet we find no sign that the agent weakens tests to pass; it writes what coverage rewards. When something breaks, diagnosis depends on production state the agent cannot see: in eight database incidents, every concurrency-related fix was later withdrawn, and each lacked access to live locks, full deadlock reports, or environment context. These gaps sit outside the model, so closing them means fixing what the harness declares, measures, and exposes, until its signals are ones we can trust.</p>
  </details>
  <details class="lecturer-abstract">
    <summary>Bio</summary>
    <p>Gustavo Pinto is an Assistant Professor at the Federal University of Pará (UFPA), Brazil, and a Staff Engineer at iFood. He holds a PhD in Software Engineering from the Informatics Center at the Federal University of Pernambuco (UFPE), Brazil. His interests span Open Source Software, Human Aspects of Software Engineering, and Empirical Software Engineering, with current work focusing on machine learning and LLMs applied to software engineering. He has published over 100 research papers, some in the most important venues in his field (e.g., ICSE, ASE, CSCW, TSE, CACM), accumulating 5,200+ citations (h-index: 40). He won several international research and service awards, including the MSR Ric Holt Early Career Achievement Award, in 2022, one ACM SIGSOFT Distinguished Paper award in ICSE 2021, and one JSS Paper of the Year in 2019.</p>
  </details>
</div>
<div class="lecturer" id="lecturer-woodcock">
  <h3 class="lecturer-name">Jim Woodcock</h3>
  <p class="lecturer-affil">Southwest University, China &amp; Aarhus University, Denmark</p>
  <p class="lecturer-talk">Can We Trust AI-Generated Proofs? From Interactive Theorem Proving to Contract-Preserving LLM Agents</p>
  <details class="lecturer-abstract">
    <summary>Abstract</summary>
    <p>Large language models can increasingly generate mathematical arguments, formal specifications, and machine-checkable proofs. But what does it mean for an AI-generated proof to be correct? And can we trust an autonomous agent to preserve the theorem it has been asked to prove?</p>
    <p>This lecture introduces interactive theorem proving using Isabelle/HOL, starting with elementary examples that require no prior knowledge of formal methods. We will see how proof assistants check mathematical arguments and how LLMs can construct and repair formal proofs.</p>
    <p>The second part introduces CAPRI, an approach to contract-preserving AI-assisted proof repair, in which independently checked constraints prevent an agent from changing the problem it has been asked to solve. We will examine examples from proof-repair experiments and audits of AI-assisted formal developments, including Fermat's Last Theorem and a cascaded double-tank control system.</p>
    <p>The lecture concludes by exploring the wider assurance challenges of AI-assisted formal verification: specification fidelity, trusted assumptions, reproducibility, and the distinction between proving a theorem correctly and proving the correct theorem.</p>
    <p>No prior knowledge of Isabelle or interactive theorem proving is required.</p>
  </details>
</div>
</div>

## Preliminary Schedule

<p class="schedule-note">This is a <strong>preliminary schedule</strong> and may still change. Click a lecturer’s name to see the talk abstract. We welcome feedback from participants — please write to <a href="mailto:psse_2026@cin.ufpe.br">psse_2026@cin.ufpe.br</a>.</p>

<div class="schedule-wrap">
<p class="schedule-note"><strong>Update (Thursday, Dec 10):</strong> the morning slot of Gustavo Soares (09:00–10:30) is now dedicated to student short talks; his lecture moves to 14:00–15:00, sharing the afternoon slot with Bogdan Vasilescu (13:30–14:00). All other sessions are unchanged.</p>

<table class="schedule">
<thead>
<tr><th scope="col">Time</th><th scope="col">Mon, Dec 7</th><th scope="col">Tue, Dec 8</th><th scope="col">Wed, Dec 9</th><th scope="col">Thu, Dec 10</th><th scope="col">Fri, Dec 11</th></tr>
</thead>
<tbody>
<tr>
  <th scope="row">09:00</th>
  <td class="s-special">Opening<span class="s-kind">09:00–09:30</span></td>
  <td class="s-lecture" rowspan="2"><a class="s-link" href="#lecturer-lammel" data-lecturer="lecturer-lammel">Ralf Lämmel</a><span class="s-kind">Lecture<span class="s-time">09:00–10:00</span></span></td>
  <td class="s-social" rowspan="6">Social Event<span class="s-kind"><a class="s-link" href="#boat-tour">Boat Tour</a><span class="s-time">Meet 08:00 · boat 09:00–12:00</span></span></td>
  <td class="s-special" rowspan="3">Student short talks<span class="s-kind">09:00–10:30</span></td>
  <td class="s-handson" rowspan="2"><a class="s-link" href="#lecturer-soares" data-lecturer="lecturer-soares">Gustavo Soares</a><span class="s-kind">Hands-on<span class="s-time">09:00–10:00</span></span></td>
</tr>
<tr>
  <th scope="row">09:30</th>
  <td class="s-lecture" rowspan="3"><a class="s-link" href="#lecturer-abreu" data-lecturer="lecturer-abreu">Rui Abreu</a><span class="s-kind">Lecture<span class="s-time">09:30–11:00</span></span></td>
</tr>
<tr>
  <th scope="row">10:00</th>
  <td class="s-lecture" rowspan="4"><a class="s-link" href="#lecturer-woodcock" data-lecturer="lecturer-woodcock">Jim Woodcock</a><span class="s-kind">Lecture<span class="s-time">10:00–12:00</span></span></td>
  <td class="s-tba">Break<span class="s-kind">10:00–10:30</span></td>
</tr>
<tr>
  <th scope="row">10:30</th>
  <td class="s-lecture" rowspan="3"><a class="s-link" href="#lecturer-monperrus" data-lecturer="lecturer-monperrus">Martin Monperrus</a><span class="s-kind">Lecture<span class="s-time">10:30–12:00</span></span></td>
  <td class="s-special" rowspan="3">Student Forum &amp; Closing<span class="s-kind">10:30–12:00</span></td>
</tr>
<tr>
  <th scope="row">11:00</th>
  <td class="s-lecture" rowspan="2"><a class="s-link" href="#lecturer-soares" data-lecturer="lecturer-soares">Gustavo Soares</a><span class="s-kind">Lecture<span class="s-time">11:00–12:00</span></span></td>
</tr>
<tr>
  <th scope="row">11:30</th>
</tr>
<tr class="s-break"><th scope="row">12:00–13:30</th><td colspan="5">Lunch</td></tr>
<tr>
  <th scope="row">13:30–15:00</th>
  <td class="s-lecture"><a class="s-link" href="#lecturer-lammel" data-lecturer="lecturer-lammel">Ralf Lämmel</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-vasilescu" data-lecturer="lecturer-vasilescu">Bogdan Vasilescu</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-monperrus" data-lecturer="lecturer-monperrus">Martin Monperrus</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture s-split-cell"><a class="s-link" href="#lecturer-vasilescu" data-lecturer="lecturer-vasilescu">Bogdan Vasilescu</a><span class="s-kind">Lecture<span class="s-time">13:30–14:00</span></span><span class="s-split"></span><a class="s-link" href="#lecturer-soares" data-lecturer="lecturer-soares">Gustavo Soares</a><span class="s-kind">Lecture<span class="s-time">14:00–15:00</span></span></td>
  <td class="s-tba" rowspan="4">Free afternoon<span class="s-kind">Optional return to Recife</span></td>
</tr>
<tr class="s-break"><th scope="row">15:00–15:30</th><td colspan="4">Coffee Break</td></tr>
<tr>
  <th scope="row">15:30–17:00</th>
  <td class="s-lecture"><a class="s-link" href="#lecturer-pinto" data-lecturer="lecturer-pinto">Gustavo Pinto</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-soares" data-lecturer="lecturer-soares">Gustavo Soares</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-lammel" data-lecturer="lecturer-lammel">Ralf Lämmel</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-abreu" data-lecturer="lecturer-abreu">Rui Abreu</a><span class="s-kind">Lecture</span></td>
</tr>
<tr>
  <th scope="row">17:00–18:00</th>
  <td class="s-lecture"><a class="s-link" href="#lecturer-monperrus" data-lecturer="lecturer-monperrus">Martin Monperrus</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-abreu" data-lecturer="lecturer-abreu">Rui Abreu</a><span class="s-kind">Lecture</span></td>
  <td class="s-lecture"><a class="s-link" href="#lecturer-vasilescu" data-lecturer="lecturer-vasilescu">Bogdan Vasilescu</a><span class="s-kind">Lecture</span></td>
  <td class="s-handson"><a class="s-link" href="#lecturer-lammel" data-lecturer="lecturer-lammel">Ralf Lämmel</a><span class="s-kind">Hands-on</span></td>
</tr>
</tbody>
</table>
</div>

<p class="schedule-note"><strong>Arrival:</strong> Sunday (Dec 6), from 14:00. Transfers from Recife Airport to Japaratinga leave in the afternoon and in the evening; exact times will be announced soon.<br>
<strong>Return:</strong> participants can return to Recife on Friday afternoon (Dec 11) or on Saturday (Dec 12). On Saturday, the transfer to Recife leaves at 14:00. Departure times on Friday will be announced soon.</p>

<dialog class="talk-dialog" id="talk-dialog" aria-labelledby="talk-dialog-title">
<button type="button" class="talk-dialog-close" aria-label="Close">&times;</button>
<div class="talk-dialog-body"></div>
</dialog>
<script>
(function () {
  var dlg = document.getElementById('talk-dialog');
  if (!dlg || typeof dlg.showModal !== 'function') return; // fallback: plain anchor jump
  var body = dlg.querySelector('.talk-dialog-body');
  function text(el) { return el ? el.textContent.trim() : ''; }
  function add(tag, cls, content, html) {
    var el = document.createElement(tag);
    if (cls) el.className = cls;
    if (html) el.innerHTML = content; else el.textContent = content;
    body.appendChild(el);
    return el;
  }
  document.querySelectorAll('.schedule .s-link').forEach(function (a) {
    a.addEventListener('click', function (e) {
      var card = document.getElementById(a.dataset.lecturer);
      if (!card) return;
      e.preventDefault();
      body.innerHTML = '';
      add('h3', 'talk-dialog-name', text(card.querySelector('.lecturer-name'))).id = 'talk-dialog-title';
      add('p', 'talk-dialog-affil', text(card.querySelector('.lecturer-affil')));
      var talk = card.querySelector('.lecturer-talk');
      add('p', talk ? 'talk-dialog-talk' : 'talk-dialog-pending', talk ? text(talk) : text(card.querySelector('.lecturer-pending')));
      card.querySelectorAll('.lecturer-abstract').forEach(function (d) {
        if (text(d.querySelector('summary')) !== 'Abstract') return;
        d.querySelectorAll('p').forEach(function (p) { add('p', 'talk-dialog-abstract', p.innerHTML, true); });
      });
      if (!body.querySelector('.talk-dialog-abstract')) add('p', 'talk-dialog-pending', 'Abstract to be announced.');
      var material = card.querySelector('.lecturer-material');
      if (material) add('p', 'talk-dialog-material', material.innerHTML, true);
      dlg.showModal();
      dlg.scrollTop = 0;
    });
  });
  dlg.querySelector('.talk-dialog-close').addEventListener('click', function () { dlg.close(); });
  dlg.addEventListener('click', function (e) { if (e.target === dlg) dlg.close(); });
})();
</script>

## Registration

Registration is now **closed**. Thank you to everyone who registered!

<p><button type="button" class="btn btn-primary" disabled aria-disabled="true">Registration closed</button></p>

## Venue and Location

The school takes place at the **Bitingui Praia Hotel**, in **Japaratinga**, a small coastal town in the state of Alagoas, Brazil, renowned for its crystal-clear warm waters, coral reefs, and preserved natural beauty.

- **Nearest airports:** Maceió/Zumbi dos Palmares International Airport (MCZ), approximately 90 km from Japaratinga; and Recife/Guararapes–Gilberto Freyre International Airport (REC), approximately 260 km from Japaratinga.
- **Access:** A transfer will be provided only from Recife to Japaratinga. Details will be communicated to registered participants.

Japaratinga is part of the Costa dos Corais (Coral Coast) environmental protection area. The town is known for its tranquil atmosphere, natural pools formed by coral reefs at low tide, and pristine beaches. December brings warm, sunny weather, ideal for an immersive research retreat.

## Organizing Committee

- Augusto Sampaio (CIn / UFPE)
- Paulo Borba (CIn / UFPE)
- Sergio Soares (CIn / UFPE)
- Guilherme Cavalcanti (IFPE)
- Leo Fernandes (IFAL)
- Paola Accioly (CIn / UFPE)
- Rodrigo Bonifácio (CIn / UFPE)
- Thais Burity (UFAPE)

## Contact

For questions regarding the school or registration, please contact the organizing committee at [psse_2026@cin.ufpe.br](mailto:psse_2026@cin.ufpe.br).
