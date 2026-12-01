# Sascha Egerer
 
**Security · TYPO3 and PHP engineering · Agentic coding · Agentic pipelines**
 
I am a full-stack architect at [Flowd](https://www.flowd.de), responsible for architecture, infrastructure and security-critical enterprise projects. Security is the focus of my work: I build and harden TYPO3 and PHP applications, and I build the pipelines that let AI coding agents do that work reliably. Flowd is a team of specialized developers and consultants near Frankfurt, Germany, with more than 20 years of TYPO3 experience and official [TYPO3 Consultant Partner](https://typo3.com/partner/flowd-gmbh) status.
 
## Security
 
Many PHP projects cannot put a web application firewall in front of the application. My work closes that gap.
 
- **Phirewall:** I created [Phirewall](https://github.com/flowd/phirewall-src), an application firewall that runs inside the PHP application: rate limiting, Fail2Ban, blocklists, OWASP Core Rule Set and bot protection, without root access or special hosting.
- **TYPO3:** [Firewall for TYPO3](https://github.com/flowd/typo3-firewall) brings the same protection to TYPO3 sites. I presented both at the TYPO3 Developer Days 2026.
- **Prevention:** Static analysis with [phpstan-typo3](https://github.com/sascha-egerer/phpstan-typo3) and [FluidStan](https://github.com/fluidstan/fluidstan) catches whole classes of bugs before they become vulnerabilities.
- **TYPO3 Core:** I have reported multiple security issues in TYPO3 and am credited in official security advisories. On top of that come more than 140 contributions to the TYPO3 Core.
- **For clients:** Security audits, hardening, fast patching and the technical implementation of ISMS requirements according to ISO/IEC 27001. As a TYPO3 Consultant Partner, Flowd gets advance notice of TYPO3 security releases.
## Agentic coding and agentic pipelines
 
Coding agents write code fast. Whether that code can ship depends on the pipeline around them.
 
- **Agentic coding:** Agents are part of my daily engineering work, from features and refactorings to upgrades of large TYPO3 and PHP codebases. Every change is reviewed and stays under human responsibility.
- **Agentic pipelines:** I design workflows in which agents plan, implement, test and review inside CI, with clear gates, security checks and a human in the loop where it matters.
- **Guardrails agents can verify against:** An agent is only as good as its feedback loop. Strict static analysis tells it within seconds what is wrong, which is why I build tools like [phpstan-typo3](https://github.com/sascha-egerer/phpstan-typo3) and [FluidStan](https://github.com/fluidstan/fluidstan).
Want to introduce agentic coding in your team or build an agentic pipeline for your project? [Get in touch](mailto:hello@flowd.de).
 
## Certifications
 
<p>
  <img src="assets/tccd.svg" height="90" alt="TYPO3 CMS Certified Developer">
  <img src="assets/tcci.svg" height="90" alt="TYPO3 CMS Certified Integrator">
  <img src="assets/tccc.svg" height="90" alt="TYPO3 CMS Certified Consultant">
  <img src="assets/tcce.svg" height="90" alt="TYPO3 CMS Certified Editor">
</p>
I hold all four TYPO3 certifications: Certified Developer, Integrator, Consultant and Editor. In addition, I hold the Foundation Certificate in ISMS according to ISO/IEC 27001 (TÜV SÜD Akademie).
 
<p>
  <a href="https://typo3.com/partner/flowd-gmbh"><img src="assets/typo3-consultant-partner.svg" height="60" alt="TYPO3 Consultant Partner"></a>
  <a href="https://typo3.org/association/membership/directory/silver"><img src="assets/TYPO3_Assoc_Silver_Badge.svg" height="60" alt="TYPO3 Association Silver Member"></a>
</p>
Flowd is a TYPO3 Consultant Partner and a Silver Member of the TYPO3 Association.
 
## Open source
 
| Project | What it does | |
| --- | --- | --- |
| [phpstan-typo3](https://github.com/sascha-egerer/phpstan-typo3) | PHPStan extension for TYPO3: class reflection and framework-specific rules | ![Downloads](https://img.shields.io/packagist/dt/saschaegerer/phpstan-typo3?label=downloads) |
| [FluidStan](https://github.com/fluidstan/fluidstan) | Static analysis for Fluid templates and components, powered by PHPStan | ![Downloads](https://img.shields.io/packagist/dt/fluidstan/fluidstan?label=downloads) |
| [Phirewall](https://github.com/flowd/phirewall-src) | PHP application firewall and rate limiter as PSR-15 middleware. Optional presets for OWASP CRS, bots and bad IPs | ![Downloads](https://img.shields.io/packagist/dt/flowd/phirewall?label=downloads) |
| [Firewall for TYPO3](https://github.com/flowd/typo3-firewall) | Phirewall as a TYPO3 extension, protecting your site against malicious requests | ![Downloads](https://img.shields.io/packagist/dt/flowd/typo3-firewall?label=downloads) |
| [Look](https://github.com/flowd/typo3-look) | Real frontend preview of content elements, right in the TYPO3 page module | ![Downloads](https://img.shields.io/packagist/dt/flowd/typo3-look?label=downloads) |
 
## Latest releases
 
<!-- RELEASES:START -->
- 2026-11-30: [Firewall for TYPO3 0.10.1](https://github.com/flowd/typo3-firewall/releases/tag/0.10.1)
- 2026-11-24: [Phirewall 0.11.1](https://github.com/flowd/phirewall-src/releases/tag/0.11.1)
- 2026-11-12: [Firewall for TYPO3 0.10.0](https://github.com/flowd/typo3-firewall/releases/tag/0.10.0)
- 2026-11-06: [Phirewall 0.11.0](https://github.com/flowd/phirewall-src/releases/tag/0.11.0)
- 2026-11-04: [Look 1.1.1](https://github.com/flowd/typo3-look/releases/tag/1.1.1)<!-- RELEASES:END -->
 
## Latest from the Flowd blog
 
<!-- BLOG:START -->
- 2026-10-30: [FluidStan 0.3: Variablen aus ViewHelpern, Strict Mode, Baseline](https://www.flowd.de/blog/fluidstan-0-3-viewhelper-variablen-strict-mode-baseline/)
- 2026-10-14: [FluidStan: statische Analyse für Fluid-Templates](https://www.flowd.de/blog/fluidstan-statische-analyse-fuer-fluid-templates/)
- 2026-09-17: [Look: Echte Frontend-Vorschau im TYPO3-Seiten­modul](https://www.flowd.de/blog/typo3-look-frontend-vorschau/)
- 2026-09-11: [Wir sind TYPO3 Consultant Partner](https://www.flowd.de/blog/typo3-consultant-partner/)
- 2026-08-10: [T3DD26: Nach neun Jahren zurück auf der TYPO3-Bühne](https://www.flowd.de/blog/t3dd26-phirewall-developer-days/)<!-- BLOG:END -->
 
More articles on [flowd.de/blog](https://www.flowd.de/blog) (German and English).
 
## Work with us
 
A security review, agentic pipelines, a TYPO3 upgrade, or a team that takes over architecture, development and operations of a complex PHP project: that is what we do at Flowd.
 
**[flowd.de](https://www.flowd.de)** · [hello@flowd.de](mailto:hello@flowd.de) · [LinkedIn](https://www.linkedin.com/in/egerer/) · [Mastodon](https://phpc.social/@Sascha)
 
If my open source work saves you time, you can [sponsor it](https://github.com/sponsors/sascha-egerer).
 