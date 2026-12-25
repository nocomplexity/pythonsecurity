# About NO|Complexity

> Trust in security software is not only about the software itself, but also about the people and their beliefs. People's core principles do shape software and communities around it. 

## Who is Behind NO|Complexity?

[NO|Complexity.com](https://nocomplexity.com/) is dedicated to solve business IT challenges in a rapidly evolving world. I’m Maikel Mardjan, and I believe that many business IT solutions are overly complex. Simple solutions have many advantages. But creating simple solutions is not simple. Tackling complexity challenges requires an unique combination of expertise, skills and people.


With extensive experience across multiple architecture disciplines — including IT Architect, Security Architect, Business Architect, and Enterprise Architect — I have helped numerous organisations design secure and resilient IT systems with a strong emphasis on simplicity and practicality.

I hold two Master’s degrees: an MSc in Business Studies from the University of Groningen and an MSc in Electrical Engineering from Delft University of Technology. I am also TOGAF 9 Certified and hold the CISSP (Certified Information Systems Security Professional) certification.

Finding genuinely capable security professionals is not primarily about collecting industry certifications or academic qualifications. What truly matters is practical, **hands-on experience**. In cybersecurity, one of the most valuable traits is the ability to keep learning. While technologies, tools, and industry hypes constantly evolve, the **fundamental principles of information security have remained remarkably consistent over the past three decades.**


Currently, I lead initiatives at [NO|Complexity.com](https://nocomplexity.com/), an innovative IT company focused on straightforward solutions based in the Netherlands.


Certifications such as ISO 27001 and other industry-mandated standards play an important role in establishing structure and governance. However, they do not, by themselves, protect your information or systems.

True information security is delivered by skilled people supported by effective open source tools and processes. Certifications and standards are helpful frameworks, but they are **not a substitute** for experienced professionals who understand the real-world challenges of securing complex Python (and other) environments.


I created **[Python Code Audit](https://nocomplexity.com/codeaudit/)** because I believe existing tools fall short of what modern Python security demands. Python powers an enormous range of applications. From web services and data science to automation and AI and has become one of the most widely used programming languages in the world.

In the security industry, we often use complex terminology around risks, processes, and metrics. There is frequently a lack of transparency, and too much reliance on opaque, difficult-to-maintain security products.

I strongly believe that good cybersecurity tools should be **open source**, ideally under the GPL licence. While open source is not a guarantee of superiority over commercial solutions, genuine security begins with **trust**. Real Open source tools offer full transparency. You can inspect exactly how they work, what they detect, and their limitations.

A single tool will never solve all cybersecurity challenges. Effective security is always a combination of good tools, robust processes, and skilled people.

I am an active member of [OWASP](owasp.org), a community where security professionals collaborate to share knowledge, experiences, and practical solutions with the goal of making our digital world safer.


+++{"no-pdf": true}

## Other NO|Complexity Publications

### Cyber Security 

% Start cards grid
::::{grid} 1 1 2 3

:::{card}
:link: https://nocomplexity.com/codeaudit
:header: 😀 **Python Code Audit**        

Modern Python source code security analyser. A local-first, FOSS tool that makes security checks simple for everyone.
:::

:::{card}
:link: https://nocomplexity.com/fileaudit
:header: 😀 **Python File Audit**        
Python File Audit protects your code from file-based attacks with one line.
:::

:::{card}
:link: https://nocomplexity.com/documents/securityarchitecture/introduction.html
:header: 🤩 **Open Security Reference Architecture**        
Cyber security can still be simple and effective.
Use this Playbook to create better and faster security solutions for your security use case.
:::

:::{card}
:link: https://nocomplexity.com/documents/securitybydesign/intro.html
:header: 😋 **Security By Design**        

Security by design is a proven method to develop products that are less vulnerable for cyber security threats.
Master the topic quickly with this eBook.
:::

:::{card}
:link: https://nocomplexity.com/documents/securitysolutions/intro.html
:header: 🙃 **Open Security Solutions**        

Given the vast array of FOSS cybersecurity products available, this publication offers a handcrafted curated selection.
:::

:::{card}
:link: https://nocomplexity.com/documents/reports/SimplifySecurity.pdf
:header: 😻 **Simplify Cyber Manifest**        

A manifesto to revolutionize cybersecurity through simplification.
:::


:::{card}
:link: https://nocomplexity.com/documents/simplifysecurity/intro.html#
:header: 😉 **Simplify Security**        

Find open simple cyber solutions that work. Simplify cyber security to accelerate its effectiveness.
:::


:::{card}
:link: https://nocomplexity.com/documents/simplifyprivacy/intro.html
:header: 😀 **Simplify Digital Privacy**        
This digital Playbook is all about protecting *your* digital privacy.
:::

::::
% End of Cards grid

### Machine Learning - AI and Tools

% Start cards grid
::::{grid} 1 1 2 3


:::{card}
:link: https://nocomplexity.com/documents/fossml/abstract.html
:header: 🥸 **Free and Open Machine Learning**        

Freedom to control machine learning and AI technology is not self-evident. This Playbook gives you full control.
:::


:::{card}
:link: https://nocomplexity.com/documents/jupyterlab/intro.html
:header: 🤓 **Mastering JupyterLab**        

Supercharge your data science journey with Mastering JupyterLab. Use this Playbook to streamline your workflow and boost productivity. 
:::


:::{card}
:link: https://nocomplexity.com/documents/pythonbook/introduction.html
:header: 😋 **Master Python for AI/ML**        

Python programming skills are essential for architects, engineers, and even managers in the IT industry. 
Become a Python master to do more with AI/ML applications.
:::
 
::::
% End of Cards grid


### General

% Start cards grid
::::{grid} 1 1 2 3


:::{card}
:link: https://nocomplexity.com/documents/arplaybook/introduction.html
:header: 😎 **Architecture Playbook**        

A playbook providing practical tools to help create architectures and designs more quickly and effectively. 
:::

:::{card}
:link: https://nocomplexity.com/simplifyit/
:header: 😲 **Simplify IT**        

This is an eBook with proven scientific tools and frameworks to help you effectively solve complex IT problems and gain a comprehensive understanding of IT systems in a business context.
:::


::::
% End of Cards grid


+++ 
% End of part that will not be shown in PDF - automatic transform will not work - status May 2026 -

% Creating the cards in typs (PDF output only)
:::{raw:typst}
#let card(link-url, header, body) = {
  link(link-url)[
    #box(
      width: 100%,
      fill: luma(98%),
      stroke: 1pt + luma(85%),
      radius: 8pt,
      inset: 1.2em,
    )[
      #text(size: 1.15em)[#header]

      #v(0.4em)

      #body
    ]
  ]
}

*Other NO|Complexity Publications & Products*

#card(
  "https://nocomplexity.com/codeaudit",
  [😀 *Python Code Audit*],
  [Modern Python source code security analyser. A local-first, FOSS tool that makes security checks simple for everyone.]
)

#v(1em)


#card(
  "https://nocomplexity.com/fileaudit",
  [😀 *Python File Audit*],        
  [Python File Audit protects your code from file-based attacks with one line.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/securityarchitecture/introduction.html",
  [🤩 *Open Security Reference Architecture*],
  [Cyber security can still be simple and effective.
  Use this Playbook to create better and faster security solutions for your security use case.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/securitybydesign/intro.html",
  [😋 *Security By Design*],
  [Security by design is a proven method to develop products that are less vulnerable for cyber security threats.
  Master the topic quickly with this eBook.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/securitysolutions/intro.html",
  [🙃 *Open Security Solutions*],
  [Given the vast array of FOSS cybersecurity products available, this publication offers a handcrafted curated selection.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/reports/SimplifySecurity.pdf",
  [😻 *Simplify Cyber Manifest*],
  [A manifesto to revolutionize cybersecurity through simplification.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/simplifysecurity/intro.html#",
  [😉 *Simplify Security*],
  [Find open simple cyber solutions that work. Simplify cyber security to accelerate its effectiveness.]
)

#v(1em)

#card(
  "https://nocomplexity.com/documents/simplifyprivacy/intro.html",
  [😀 *Simplify Digital Privacy*],
  [This digital Playbook is all about protecting _your_ digital privacy.]
)
:::
