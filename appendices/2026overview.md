---
title: The State of Python Security 2026
short_title: The State of Python Security 2026
---


+++{"no-pdf": true}
## Table Of Content
:::{toc}
:context: page
:::

+++


## Summary over 2026

*Python Security 2026:Trends and Risks*

Python has become one of the most widely used programming languages in scientific computing, data analysis, web services, and automation. Its extensive standard library and dynamic nature, however, introduce a large attack surface, and Python applications have become an increasingly attractive target for malicious actors.

### Key observations from 2026

- The majority of new packages published daily on PyPI definitely do not comply with the PyPI Acceptable Use Policy.
- In 2026, PyPI received an average of more than **270 malware** reports each month.
- The number of projects (packages) hosted on PyPI is **964,184** and is still rising.
- The number of registered CVEs (Common Vulnerabilities and Exposures) involving Python software remains disproportionately low.
- The popularity of a Python package is no indication of whether the module contains security weaknesses that could lead to vulnerabilities.

### Popularity and adoption

- Python remains highly popular:
  - The number of Python repositories on [github.com](https://github.com) (excluding forks) is approximately **7.7 million**.
  - [Docs.Python.org](https://docs.python.org) received **52.1 million** unique visitors over a 12-month period.
  - A conservative estimate puts the number of Python programmers worldwide actively writing Python code, scripts, and applications at **12 million**.

### Security concerns

- Many Python applications use Python exception statements in an insecure way. Using `pass` or `continue` is inherently dangerous, as it creates silent failure conditions that can mask security vulnerabilities and enable attacks.
- Far too many Python applications use `assert` (assertions) in production code, which can [introduce serious security risks](https://nocomplexity.github.io/pythonsecurity/assert/).
- AI tools generate insecure Python code almost by default.
- Many popular Python CLI modules and frameworks have not been updated within a reasonable time frame, which is a risk from a security point of view.


## Python Popularity and State of the Ecosystem

From a security risk perspective, the popularity of a programming language is a double-edged sword. Widely adopted, actively maintained languages inevitably attract threat actors looking for maximum reach. Python is stewarded by a non-profit organisation, the Python Software Foundation (PSF). From a security perspective this gives the following advantages:

* **Structured and Open Governance:** Maintenance is well-organised and governed by established, strictly followed security procedures. All procedures, and decisions made are archived can be read by anyone.
* **Open Collaboration:** A global community of contributors can openly inspect code, propose patches, and drive security enhancements.  
* **Aligned Ecosystem:** Both commercial enterprises and non-profit organisations actively invest in the same core objective: keeping the language secure and strengthening its defences.

### Global Developer Reach

Various studies attempt to measure the global Python developer base. Synthesising these publications yields a conservative consensus estimate of **12 million Python programmers worldwide** actively writing Python code, scripts, and applications.

The end-user footprint of users of Python applications is much larger. Countless enterprise systems, data pipelines, and major web applications rely entirely—or in substantial part—on Python under the hood. 

Multiple industry benchmarks confirm that Python remains the most popular programming technology globally, with its adoption and impact continuing to outpace competing languages.

Most people are not aware that they are using Python applications or websites created with Python based software frameworks. Which is good. Anyone can use Python applications. On every device, without knowing it is created using Python code.

### Community and Code Hosting Footprint

Python’s scale is clearly visible across major developer communities and public code repositories:

* **Reddit Communities:**  
  * **r/Python:** 90,000 members, 216,000 weekly visitors, and 2,400 weekly contributors.  
  * **r/learnpython:** 1,000,000 members, 458,000 weekly visitors, and 3,000 weekly contributions.  
* **GitHub (the world’s largest code-hosting platform):**  
  * **Python Repositories (excluding forks):** 7.7 million ([GitHub Search](https://github.com/search?q=python&type=Repositories&ref=advsearch&l=&l=))  
  * **Notebook Repositories:** 339,000 repositories explicitly tagged as notebooks—the vast majority of which rely on Python ([GitHub Search](https://github.com/search?q=notebook&type=repositories))  
* **Codeberg:**  
  * **Python Repositories:** Approximately 8,000 ([codeberg.org](http://codeberg.org))


### PyPI and Other Package Repositories in 2026

The official [Python Package Index](PyPI.org) (https://pypi.org/)) illustrates the immense scale of reusable open-source components available to Python developers:

* **Hosted projects (packages):** 964,184  
* **Registered users:** 1,147,126

These numbers capture only a **fraction** of the Python software in existence:

* **Proprietary software** — Commercial and internal enterprise Python applications are rarely published to public indexes.  
* **Alternative repositories** — Scientific and data-science ecosystems rely heavily on alternative package managers and registries such as Conda, Conda-Forge and Mamba.  
* **Unpackaged code** — Publishing to PyPI or similar registries requires dedicated packaging effort. Consequently, millions of scripts and applications are distributed directly via source-code repositories rather than through formal package indexes.

The number of projects hosted on PyPI is rising sharply: in under three years, the number of hosted Python projects has almost doubled.

![hostedPyPIpackages](/images/hosted_pypi_packages2026.png)



### PyPI malware handling in 2026

In 2026, PyPI received an average of more than 270 malware reports each month while employing only one full-time security engineer. These reports ranged from typosquatting to the hijacking of releases for popular projects.

![malicious_packages](/images/malicious_packages_stats2026.png)

![malicious_packages_plot2](/images/pypi_malicious_2026.png)

*source: https://ossf.github.io/malicious-packages/stats/*

:::{attention} **PyPI is a distribution repository — not a security auditor.**
PyPI does not audit uploaded packages, nor does it guarantee the quality or security of the code within any given package. 

Adopting robust preventive measures — such as using a reputable [Python SAST tool](https://nocomplexity.com/codeaudit/) and following established [security checklists](../guidelines/secure_use.md) — is therefore essential before installing and using any Python package. 
:::


### Global Search Trends and the AI Shift

Google Trends data confirms that Python’s adoption is genuinely global, with search interest remaining notably high in China compared to other regions:

* 5-Year Global Comparison: Python vs. TypeScript vs. PHP:

![trends_plot1](/images/trends_plot1.png)

*Blue is Python - Source: https://trends.google.com/trends/explore?date=today%205-y&q=%2Fm%2F05z1_,Typescript,php&hl=en-US*


* 5-Year Regional Breakdown: Python Worldwide

![trends_plot2](/images/trends_plot2.png)

*Source: https://trends.google.com/trends/explore?date=today%205-y&q=%2Fm%2F05z1_&hl=en-US*

When interpreting search data, it is important to account for a structural shift in developer behaviour. In the pre-AI era, developers relied heavily on search engines to troubleshoot errors and find documentation. Today, programmers increasingly turn to AI coding assistants and chatbots for instant answers, making traditional search engine volume a less direct proxy for day-to-day Python usage than it once was.

### PSF site statistics

One straightforward indicator of the popularity of the Python language is to examine site visits to the key websites hosted by the Python Software Foundation (PSF). Most of these statistics are publicly available at [analytics.python.org](https://analytics.python.org/).

![python_analytics](/images/python_analytics_2026.png)

*source: https://analytics.python.org/*

**docs.python.org:**

* 52.1 million unique visitors over a rolling 12-month period  
* 11.2 million unique visitors in the last three months (September–December 2026\)  
* 25.5 million page views in the last three months (September–December 2026\)

Despite people increasingly using search engines and AI assistants to answer their questions, the number of visits to Python's official documentation remains impressive.

**peps.python.org:**

* 7.5 million unique visitors in the last three months (September–December 2026)  
* 68.2 million total visits in the same period  
* An average visit duration of almost 20 minutes

This shows that a large number of people remain actively engaged in creating, reading, and reviewing Python Enhancement Proposals (PEPs). The language and its community are very much alive.


### CPython activity

CPython is the reference implementation of Python and the most widely used Python runtime. From a security perspective, a brief review of community activity is therefore worthwhile.

Active contributors for CPython:

![contributors](/images/securityreport/cpython_contributors_2026.png)

([source](https://insights.linuxfoundation.org/project/python-cpython/contributors?timeRange=past365days&start=2025-12-22&end=2026-12-22&widget=active-contributors))

An Active contributor is someone who did some activities such as commits, issues, or pull requests.

![cpython_commits2026](/images/cpython_commits_2026.png)


Over the year from December 2025 to December 2026, CPython averaged **116 commits per week**.


| Item | Open | Closed |
| :---- | :---- | :---- |
| Issues | 6,771 | 72,591 |
| Issues labelled “security” | 67 | 646 |
| Pull requests | 2,466 | 78,545 |



Given the number of architectures, platforms and Python versions that CPython supports, the open security-issue backlog does not, by itself, indicate cause for alarm. Many reported security issues relate to third-party dependencies, such as TLS implementations, or to design ambiguity in specifications, where incomplete definitions can lead to implementations behaving inconsistently when they interact with other systems or applications. A closer look at CPython’s open security issues suggests that items labelled “security issue” are mostly long-running or lower-impact reports rather than any evidence of problems in the community involved with maintenance.


## Python CVEs

The vast majority of security weaknesses and real-world vulnerabilities in Python applications and scripts **are never** formally reported or recorded as Common Vulnerabilities and Exposures (CVEs). This under-reporting stems largely from the administrative complexity of the CVE registration process and the considerable time required to coordinate, validate, and publish an advisory.

![cve_count_2026](/images/python_cve_count_2026.png)

Consequently, the volume of registered CVEs involving Python software remains disproportionately low—particularly when weighed against the nearly one million packages hosted on [PyPI.org](https://pypi.org/), alternative package registries, and the immense estate of closed-source enterprise Python applications.

### AI-Assisted CVE Submissions

In 2026, data shows a noticeable uptick in newly registered Python CVEs. This increase is largely driven by researchers leveraging AI tools to rapidly scan open-source repositories and file low-severity or borderline advisories—often motivated by "CVE farming" to build public portfolios and gain recognition within the security community.

Despite this artificial spike in filings, formal CVE counts still capture only a fraction of actual exposure. Relative to the sheer volume of real-world flaws across the Python ecosystem, official CVE records remain remarkably low—reinforcing why organisations cannot rely on CVE databases alone to measure Python risk.

### 2025 Python CVEs

- In 2025 17 CVEs are published by the Python Software Foundation (14 in 2024). This CVEs are directly related with Standard Python modules and/or CPython implementation.
- In 2025 more than 199 CVEs related to Python are registered.


### Data Source and Methodology

The data underlying this visualisation was retrieved from the National Vulnerability Database ([nvd.nist.gov](https://nvd.nist.gov/)) using the following query:
* NVD Query: [nvd.nist.gov/vuln/search?keyword=Python\&resultType=statistics](https://nvd.nist.gov/vuln/search?keyword=Python&resultType=statistics)


## PyPI Security Blogs

The Python Package Index ([PyPI](PyPI.org)) is the primary public package repository for Python. PyPI provides a range of security features to defend our users and the Python ecosystem from bad actors.

:::{caution} Software packages on PyPI are not validated on weaknesses and vulnerabilities.

PyPI does **NOT** check if hosted code is trustworthy!

PyPI cannot guarantee that a package is not malware, has severe weaknesses and should not be installed or used.
:::

### PyPI Security Blogs 2026

1. [Stricter checks for uploaded distributions on PyPI](https://blog.pypi.org/posts/2026-11-18-stricter-checks-for-uploaded-sdists/)  
2. [PyPI's redesigned project pages with clearer security signals are now live](https://blog.pypi.org/posts/2026-11-06-ui-updates-complete/)  
3. [Higher limits for organization projects](https://blog.pypi.org/posts/2026-10-26-higher-limits-for-organization-projects/)  
4. [PyPI now limits versions to 128 characters](https://blog.pypi.org/posts/2026-10-23-version-length-limit/)  
5. [Checking email reputation, and allowing Outlook again](https://blog.pypi.org/posts/2026-10-16-email-reputation-and-outlook/)  
6. [PyPI's developer documentation has moved to dev.pypi.org](https://blog.pypi.org/posts/2026-10-14-dev-docs-move-to-dev-pypi-org/)  
7. [Incident Report: File Hosting Errors](https://blog.pypi.org/posts/2026-09-08-file-hosting-errors/)  
8. [Metadata requests no longer tracked in PyPI download counts](https://blog.pypi.org/posts/2026-08-31-download-counts/)  
9. [How AWS Powers PyPI and the PSF](https://blog.pypi.org/posts/2026-08-14-how-aws-powers-pypi-and-the-psf/)  
10. [The HTML representation of the index API is now frozen](https://blog.pypi.org/posts/2026-08-11-html-index-is-frozen/)  
11. [Releases now reject new files after 14 days](https://blog.pypi.org/posts/2026-07-22-releases-now-reject-new-files-after-14-days/)  
12. [Planned Updates to the PyPI User Interface](https://blog.pypi.org/posts/2026-07-22-ui-updates/)  
13. [PyPI has completed its second audit](https://blog.pypi.org/posts/2026-04-16-pypi-completes-second-audit/)  
14. [Incident Report: LiteLLM/Telnyx supply-chain attacks, with guidance](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/)  
15. [Dispatch from PyPI Land: A Year (and a Half\!) as the Inaugural PyPI Support Specialist](https://blog.pypi.org/posts/2026-01-26-a-year-and-a-half-as-inaugural-pypi-support-specialist/)


### PyPI Security Blogs 2025



1. [PyPI in 2025: A Year in Review](https://blog.pypi.org/posts/2025-12-31-pypi-2025-in-review/)  
2. [PyPI and Shai-Hulud: Staying Secure Amid Emerging Threats](https://blog.pypi.org/posts/2025-11-26-pypi-and-shai-hulud/)  
3. [New Login Verification for TOTP-based Logins](https://blog.pypi.org/posts/2025-11-14-login-verification/)  
4. [Trusted Publishing is popular, now for GitLab Self-Managed and Organizations](https://blog.pypi.org/posts/2025-11-10-trusted-publishers-coming-to-orgs/)  
5. [Phishing attacks with new domains likely to continue](https://blog.pypi.org/posts/2025-09-23-plenty-of-phish-in-the-sea/)  
6. [Token Exfiltration Campaign via GitHub Actions Workflows](https://blog.pypi.org/posts/2025-09-16-github-actions-token-exfiltration/)  
7. [Preventing Domain Resurrection Attacks](https://blog.pypi.org/posts/2025-08-18-preventing-domain-resurrections/)  
8. [PyPI now serves project status markers in API responses](https://blog.pypi.org/posts/2025-08-14-project-status-markers/)  
9. [Preventing ZIP parser confusion attacks on Python package installers](https://blog.pypi.org/posts/2025-08-07-wheel-archive-confusion-attacks/)  
10. [Incident Report: Phishing Attack](https://blog.pypi.org/posts/2025-07-31-incident-report-phishing-attack/)  
11. [PyPI Users Email Phishing Attack](https://blog.pypi.org/posts/2025-07-28-pypi-phishing-attack/)  
12. [inbox.ru Domain Prohibition Follow-up](https://blog.pypi.org/posts/2025-07-25-inbox-ru-follow-up/)  
13. [Prohibiting inbox.ru email domain registrations](https://blog.pypi.org/posts/2025-06-15-prohibiting-inbox-ru-emails/)  
14. [Incident Report: Organizations Team privileges](https://blog.pypi.org/posts/2025-04-14-incident-report-organization-team-privileges/)  
15. [Introducing our new Terms of Service](https://blog.pypi.org/posts/2025-02-25-terms-of-service/)  
16. [PyPI Now Supports Project Archival](https://blog.pypi.org/posts/2025-01-30-archival/)


### PyPI Security Blogs 2024


1. [Project Quarantine](https://blog.pypi.org/posts/2024-12-30-quarantine/)  
2. [Supply-chain attack analysis: Ultralytics](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/)  
3. [Malware Package Analysis: aiocpa](https://blog.pypi.org/posts/2024-11-25-aiocpa-attack-analysis/)  
4. [PyPI now supports digital attestations](https://blog.pypi.org/posts/2024-11-14-pypi-now-supports-digital-attestations/)  
5. [Safety & Security Engineer: First Year in Review](https://blog.pypi.org/posts/2024-08-16-safety-and-security-engineer-year-in-review/)  
6. [Incident Report: Leaked GitHub Personal Access Token](https://blog.pypi.org/posts/2024-07-08-incident-report-leaked-admin-personal-access-token/)  
7. [Prohibiting Outlook email domains](https://blog.pypi.org/posts/2024-06-16-prohibiting-msn-emails/)  
8. [Expanding Trusted Publisher Support](https://blog.pypi.org/posts/2024-04-17-expanding-trusted-publisher-support/)  
9. [Malware Distribution and Domain Abuse](https://blog.pypi.org/posts/2024-04-10-domain-abuse/)  
10. [Incident Report: Unauthorized User Accounts Access](https://blog.pypi.org/posts/2024-04-03-user-account-access/)  
11. [Announcing a PyPI Support Specialist](https://blog.pypi.org/posts/2024-03-20-announcing-a-pypi-support-specialist/)  
12. [Malware Reporting Evolved](https://blog.pypi.org/posts/2024-03-06-malware-reporting-evolved/)  
13. [2FA Required for PyPI](https://blog.pypi.org/posts/2024-01-01-2fa-enforced/)

## Scientific Papers on Python Security

This section provides an opinionated overview of open access scientific publications that are directly related to Python security. Since Python is the most widely used programming language worldwide, academic researchers frequently use Python to publish a research paper that can in potential have an enormous impact.

:::{tip}
If you miss an imported paper that is not in this list, just use the [edit button on top of this page!](https://github.com/nocomplexity/pythonsecurity/edit/main/appendices/2026overview.md)!
:::

### 2026 overview



- Adaptive Hierarchical Evaluation of LLMs and SAST tools for CWE Prediction in Python, https://arxiv.org/abs/2601.01320v1


-  A Prompt-Based Framework for Loop Vulnerability Detection Using Local LLMs, https://arxiv.org/abs/2601.15352


- Beyond Source: An Empirical Study of Python Bytecode Security Risks, https://arxiv.org/abs/2608.12853


- Can Adversarial Code Comments Fool AI Security Reviewers, https://arxiv.org/abs/2602.16741



-  CHASE: LLM Agents for Dissecting Malicious PyPI Packages, https://arxiv.org/abs/2601.06838


- ContraFix: Skill-Enhanced Contrastive Runtime Analysis for Vulnerability Repair, https://arxiv.org/abs/2605.17450



- Cross-Ecosystem Vulnerability Analysis for Python Applications, https://arxiv.org/abs/2603.18693v1 



- CrossCommitVuln-Bench: A Dataset of Multi-Commit Python Vulnerabilities Invisible to Per-Commit Static Analysis, https://arxiv.org/abs/2604.21917


- Cutting the Gordian Knot: Detecting Malicious PyPI Packages via a Knowledge-Mining Framework,https://arxiv.org/abs/2601.16463

- Detecting Security Vulnerabilities Using Static Aspect Analysis, https://arxiv.org/abs/2601.15154

- DREA: Decoupled Reasoning and Exploration Agents for Repository-Level Vulnerability Detection, https://arxiv.org/abs/2607.13439


- Learn from Your Mistakes: Tree-like Self-Play for Secure Code LLMs, https://arxiv.org/abs/2606.03489


- LLM-Enhanced Hierarchical Heterogeneous Graph Representation Learning for Malicious Python Package Detection — https://arxiv.org/abs/2607.03350


- Many Hands Make Light Work: An LLM-based Multi-Agent System for Detecting Malicious PyPI Packages,https://arxiv.org/abs/2601.12148


- Names Can Hurt: Spotting Slopsquatting Risks Caused by Package Name Hallucinations in Local Coding LLMs, https://arxiv.org/abs/2608.23897

- No Snake Oil: Verifying Python Package Builds, https://arxiv.org/abs/2607.21888

- PYPILINE: Malicious PyPI Package Detection via Suspicious API Knowledge and Agent Workflow, https://arxiv.org/abs/2606.19063

- Quality and Security Signals in AI-Generated Python Refactoring Pull Requests, https://arxiv.org/abs/2605.21453


- Securing AI-Generated Code: A Just-in-Time Vulnerability Detection and Remediation Pipeline, https://arxiv.org/abs/2608.16187


- SMTpip: Interpreter-Aware SMT-Based Dependency Conflict Resolution for Restoring Python Source-Code Executability, https://arxiv.org/abs/2608.15886v1 


- SnakeCharmer: Automatic Fuzzing Harness Generation for Pure and Hybrid Python Libraries, [https://doi.org/10.1145/3797066](https://dl.acm.org/doi/10.1145/3797066) , code on https://github.com/FuturesLab/SnakeCharmer

- The First Large-Scale Systematic Study of Python Class Pollution Vulnerability, https://ieeexplore.ieee.org/document/11573593



- The Range Shrinks, the Threat Remains: Re-evaluating LLM Package Hallucinations on the 2026 Frontier-Model Cohort — https://arxiv.org/abs/2605.17062

-  Uncovering Similar but Different Packages in PyPI and Potential Security Threats, [https://doi.org/10.1145/3808217](https://dl.acm.org/doi/10.1145/3808217)



- Vulnerability Detection with Interprocedural Context in Multiple Languages: Assessing Effectiveness and Cost of Modern LLMs, https://arxiv.org/abs/2604.08417


## Status of Python versions

The main branch for Python development is now the future Python 3.16 release. 

![python_versions](/images/python_releases_status2026.png)

*(source: https://devguide.python.org/versions/#supported-versions)*

From a security perspective, many voices will urge you to upgrade to at least Python `3.14`. In practice, however, this is not strictly necessary: a newer, maintained Python version will not automatically make your applications more secure!

Adopting a new major Python version for a large application is rarely as simple as upgrading a few packages. Also bear in mind that all stable Python versions continue to receive urgent security fixes.

## Python 3.15 Security Improvements

Python 3.15 (released October 2026) has again may security improvements. While the release is best known for lazy imports, `frozendict` and a faster JIT, the security changes raise the baseline for everyday Python code.

### Stronger Certificate Validation

The `ssl` module now distrusts a set of [compromised eMudhra](https://emudhra.we-have-a-problem.com/) intermediate CA keys (CVE-2026-115557). Even if the operating system trust store or a package such as `certifi` has not yet been updated, the interpreter itself rejects chains that rely on those keys. This provides an extra layer of defence against certain man-in-the-middle attacks.

HTTPS connections made through the standard library (and the many libraries that depend on it) benefit automatically. Package installation with `pip` is also safer before `pip` itself is upgraded.

### Safer Archive Extraction

The `tarfile` module further tightens its extraction filters. `tarfile.tar_filter()` now rejects crafted link entries that previously could write outside the intended directory (CVE-2026-114583, gh-160097), matching the stricter behaviour already present in `data_filter()`. Path normalisation and Windows drive-letter handling have also been improved.

Code that already uses the recommended filters inherits stronger protection with no changes. For the most robust handling of untrusted archives, the third-party [`fileaudit` module](https://pypi.org/project/fileaudit) remains a the best choice.

### Hardened Cookies and Network Calls

* `http.cookiejar.DefaultCookiePolicy` now ignores cookies that carry a negative `Version` attribute without a proper domain check.  
* `socket.getaddrinfo()` rejects null bytes in host or port parameters.  
* `asyncio` TLS connections no longer suffer unbounded memory growth under certain peer behaviour.

Web clients, scrapers and any code that resolves hostnames or processes cookies are less exposed to crafted input.

### Other security related improvements

- CLI tools for `gzip`, `tarfile` and `zipfile` no longer place the current directory first on `sys.path`, reducing module-shadowing risks. Bundled libraries (notably libexpat 2.9.0) address multiple CVEs. Path-related edge cases in `zoneinfo`, `tempfile` and Windows-specific code have been closed. The `pip` version shipped with [`ensurepip`](https://libexpat.github.io/) is now 26.2.2, and `mimetypes` on Windows relies solely on the registry.

- UTF-8 as the default encoding ([PEP 686](https://peps.python.org/pep-0686/)) removes a class of locale-dependent surprises that occasionally contributed to injection or misinterpretation bugs.

- [PEP 829](https://peps.python.org/pep-0829/) (Python 3.15) replaced the historically dangerous `.pth` startup mechanism with more explicit `.start` files, though residual risks remain if site initialization is not disabled.

Python 3.15 does of course not make insecure or weak Python code secure. It does, however, make common operations, like HTTPS connections, archive extraction, cookie handling and hostname resolution, harder to get wrong.

## Python Weaknesses
Python Code Audit is a Static Application Security Testing (SAST) tool used to identify security weaknesses in Python code. To gain a better grasp of the state of Python security, a good starting point is analysing and comparing weaknesses found in commonly used Python packages. What trends and conclusions emerge when different categories of packages are examined?

:::{note}
I deliberately do not expose weaknesses in individual Python packages. Doing so would be unethical and would add no value to this report. However, if you use any of the Python libraries mentioned, you should always run a SAST scan regularly before using them.
:::

### Finding in new Python modules

Creating new Python packages on PyPI has become simple due to the heavy use of AI tools. In the past, anyone who wanted to share a Python module on PyPI had to perform some extra manual steps on the CLI besides structuring the package for 'external' use.

From a security point of view, it is therefore interesting to see whether some general observations can be made about newly uploaded Python modules on PyPI in 2026. I look at weaknesses in the Python code only.


When analysing newly uploaded packages on PyPI, you quickly see why the explosion in the package count on PyPI is possible: many newly created packages on PyPI.org are nothing but empty placeholders or URLs to commercial offerings, since no installable package with any meaningful functionality is present. They merely pass the upload requirements. When a newly updated Python package cannot be installed using `pip install [packagename]`, you should be warned! 
The majority of new packages published daily on PyPI definitely do not comply with the PyPI Acceptable Use Policy.



It also hurts when I see new security packages published on PyPI that fail all requirements of any reasonable checklist for Python security applications, such as [this checklist](/guidelines/validatetips.md).



The list with analysed Python modules is:
- [patchwork-scan](https://pypi.org/project/patchwork-scan)
- [agent-memo-cli](https://pypi.org/project/agent-memo-cli)
- [liborigin-mcp](https://pypi.org/project/liborigin-mcp)
- [agentteam-cli](https://pypi.org/project/agentteam-cli)
- [biotrace2csv](https://pypi.org/project/biotrace2csv)
- [scraman](https://pypi.org/project/scraman)
- [scandy-online](https://pypi.org/project/scandy-online)
- [pytest-claims](https://pypi.org/project/pytest-claims)
- [threads-cli](https://pypi.org/project/threads-cli)
- [wprotect](https://pypi.org/project/wprotect)
- [promptcheck-cli](https://pypi.org/project/promptcheck-cli)
- [x402verify](https://pypi.org/project/x402verify)
- [openbadgefactory](https://pypi.org/project/openbadgefactory)
- [e2gscore](https://pypi.org/project/e2gscore)
- [langchain-shinapi](https://pypi.org/project/langchain-shinapi)
- [dirtlathe](https://pypi.org/project/dirtlathe)
- [orbit-security](https://pypi.org/project/orbit-security)

Validation of a recent update on PyPI.org shows that these are indeed all packages with a recent update (<90 days):

![plot1](/images/securityreport/new_packages_plot_1.png)

To my surprise, some newly updated packages already have significant usage:

![plot2](/images/securityreport/new_packages_plot_2.png)

*All newly updated packages on PyPI have always had approximately `500` downloads. This is due to the fact that there are services that replicate new PyPI packages, and there are PyPI mirrors.*

A look at the cumulative weaknesses for this collection of Python modules gives:

![plot3](/images/securityreport/new_packages_plot_3.png)

![plot4](/images/securityreport/new_packages_plot_4.png)

The constructs `assert` and `pass` are not shown, but these are, as always, constructs that are heavily used and are fuel for future security risks when using this code.

Worrying is the use of the following constructs:
- `subprocess.run`
- `os.chmod`
- `importlib.import_module`
- `shutil.rmtree`
- `os.access`
- `compile`

This is a sign that newly created packages on PyPI are seldom secure by default.

Almost all Python modules in this collection depend on some AI agent or are created with AI. Some seem to be created without any human intervention. Unfortunately, secure Python programming is not the default mode of operation when AI creates software.


### Findings in CLI modules

One widely used category of external libraries comprises frameworks and helpers for building command-line interface (CLI) applications.

*All research on these CLI modules was conducted in December 2026, so the figures reflect PyPI.org download counts from November 2026.*

Relying on weak or abandoned modules is an open invitation to security incidents. With this in mind, I reviewed an opinionated selection of twenty CLI modules in widespread use.

The CLI modules analysed, sorted by recency of update, are:


| name | usage\_indication | days\_since\_last\_update |
| :---- | :---- | :---- |
| typer | 329133430 | 1 |
| tqdm | 527749084 | 2 |
| cyclopts | 141662055 | 4 |
| termcolor | 80245530 | 11 |
| prettytable | 52970370 | 30 |
| click | 1172669099 | 41 |
| cliff | 1229389 | 56 |
| plac | 1094388 | 101 |
| prompt-toolkit | 237873706 | 144 |
| cement | 408446 | 157 |
| textual | 60937606 | 170 |
| rich | 642867466 | 249 |
| tabulate | 238665052 | 288 |
| questionary | 32566600 | 476 |
| fire | 21963422 | 488 |
| inquirer | 4730593 | 502 |
| alive-progress | 3119460 | 515 |
| cleo | 43559955 | 1144 |
| colorama | 306824557 | 1514 |
| docopt | 24966242 | 4567 |

The plot below shows each CLI package against the date of its most recent update on PyPI.org, with the bars coloured according to a staleness threshold:
- Green: updated within the last 90 days
- Yellow: last updated between 90 and 320 days ago
- Red: last updated more than 320 days ago


![update_stat_plot](/images/securityreport/cli_modules_1.png)

![download_stat)plot](/images/securityreport/cli_modules_2.png)

A striking observation is that several of these CLI modules remain very popular despite not having been updated within a reasonable timeframe.

Next, we examine the cumulative weaknesses across this collection of CLI modules.


![weaknesses_view_cli_modules](/images/securityreport/cli_modules_3.png)

The weaknesses assert, pass, input, and continue are not shown in this plot. Despite the risks associated with these constructs, many widely used CLI frameworks rely on assert statements in production code. The heavy use of pass is similarly concerning, since proper exception handling is vital for security.


![bar_plot_weaknesses_cli_modules](/images/securityreport/cli_modules_4.png)

Of course, more solid conclusions would require each CLI module to be examined separately and in depth. The general takeaway, however, is clear: always exercise caution when using external CLI modules. After all, a Python program built on an insecure foundation inherits all of that misery at once.


## Python Security Challenges

The key Python security challenges based on the 2026 review are:

1. Supply chain security
2. Shortage of human expertise
3. Protection against data breaches
4. Fighting AI-powered hacks

### Supply chain security

The number one security challenge for all Python projects is so-called supply chain security.

Attacks can occur at every link in a typical software supply chain. There are source threats, build threats, usage threats, and dependency threats.

:::{image} https://slsa.dev/spec/v1.2/images/supply-chain-threats.svg
:alt: SLSA-dev
:align: center
:::


There is no single simple solution for mitigating all kinds of supply chain security threats for Python software. There are some promising initiatives and half-baked solutions pushed by many industry vendors.

SBOMs can help with managing metadata, especially software dependencies. However, using SBOMs creates administrative overhead, and an SBOM gives absolutely zero guarantees that the Python software has no weaknesses that can be easily exploited in your context. A Software Bill of Materials (SBOM) is a detailed inventory of all components, libraries, and dependencies used in a software application and the environment in which it was built.

Determining and managing dependencies used for Python applications is not simple. [SEE LINK fundamentals/dependencies]

A proven way to mitigate supply chain risks for Python applications is to use only software that meets [Reproducible Builds criteria](/guidelines/validatetips.md). 

### Shortage of human expertise

Human expertise is, and has been for a long time, a real pain point for Python security.

With the rise of LLMs and the massive use of AI agents to create Python programs, more and more Python scripts, applications, and packages are being created. But AI use leads to many security challenges. For example, by default, Python programs created with the use of AI are not secure by design. AI does not by default create [secure Python code](/fundamentals/ai_security.md) , and [security by design](https://nocomplexity.github.io/securitybydesign/) means far more than just creating Python code.

Security requires in-depth expertise in several technical areas. The combination of deep knowledge and expertise with Python code is relatively small given the immense number of applications, companies, and foundations that use Python software.

A directly related issue with the human factor is the often very low security awareness, which is also linked to the misbelief that Python software is secure by default. Of course, Python is a good, safe choice since it can be regarded as a memory-safe programming language. But this does not make programs created with Python immune to many modern cybersecurity threats.

Despite the buzz that many jobs will soon become obsolete due to AI, there are essential knowledge tasks that cannot be automated with AI:

- You cannot automate risk decisions.
- You cannot automate architecture decisions on complex system integrations when privacy and security really matter.
- Experienced Python experts with deep security knowledge will be needed to discover and design solutions for novel security attacks on systems where Python software is used.

### Protection against data breaches

Python is very strong in handling data. But data should not be stored unencrypted and accessible without proper authorization and authentication. Python software that can access valuable data should be audited periodically and independently. Weaknesses in Python software that can access data, whether via APIs, messages, or database connections, should be prevented. Since risks can and will never be zero, the only feasible solution to prevent data breaches is to practice [security by design](https://nocomplexity.github.io/securitybydesign/).

### AI-powered hacks

All Python applications can and will be targeted by automated AI hacks to find vulnerabilities to steal data, plant malware, or cause other permanent damaging actions. FOSS software is not automatically more secure than commercial software. Besides following [security programming guidelines](/guidelines/securecoding.md) for Python, you should absolutely practice and embrace a [security by design](https://nocomplexity.github.io/securitybydesign/) approach—even if you are just "using" an application of others.

Agentic AI will become a new attack surface for Python applications:

- Overprivileged AI agents introduce significant security risks
- AI agents are targets for prompt injection attacks
- Agent-to-agent communications create new attack pathways
- AI agents will increase supply chain risks

However, the most advanced hacks powered by AI will not touch software. They will target the use of deepfake technology (e.g., voice, video, text documents) to breach and steal valuable assets (data, money, personal records, etc.) using social engineering. Any tool that claims to be able to detect advanced deepfakes is, at best, a costly lesson for the buyer.

But remember: security by design makes you significantly more resilient, but no approach or tool can make you immune to cybersecurity threats. By following [security by design](https://nocomplexity.github.io/securitybydesign/) principles, you can and should drastically reduce risk before it is too late.
