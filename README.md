# mayur.digital

Source for my personal site: work history, what each role changed, skills, certifications and contact. It is the page a recruiter or a hiring manager lands on.

Live: https://mayur.digital/

## What is in here

- `index.html` - the whole site, one page
- `hero3d.js` - the 3D hero on the landing screen
- `CNAME` - the custom domain, mayur.digital

## The tools served from this account

The small free marketing tools live in their own repos and are served under the same domain:

- [Funnel Leaks](https://mayur.digital/funnel-leaks/) - enter a funnel's step counts, get each leak priced in rupees per month and the likely cause. [repo](https://github.com/mayurmarketing/funnel-leaks)
- [Lenny's growth tactics](https://mayur.digital/LGT/) - 74 tactics from 65 episodes of Lenny's Podcast, filterable by company, stage and type. [repo](https://github.com/mayurmarketing/LGT)
- [Finance tools for marketers](https://mayur.digital/finance-tools/) - ten finance concepts, each with a calculator. [repo](https://github.com/mayurmarketing/finance-tools)
- [AEO by Ahrefs Playbook](https://mayur.digital/aeo-playbook/) - notes on Ahrefs' Answer Engine Optimization course, twelve lessons and a PDF. [repo](https://github.com/mayurmarketing/aeo-playbook)

## How it is built

Hand-written HTML, CSS and JavaScript. No framework, no build step, no bundler. GitHub Pages serves the repo root, and the `CNAME` file points mayur.digital at it. Project sites on the same account are served under the same domain, which is why the tools above sit at mayur.digital/<name>/.
