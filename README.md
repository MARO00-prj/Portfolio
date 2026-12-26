# Marwan Kamal Hafez | Portfolio

Personal portfolio of an AI engineer based in Egypt, working in machine learning, deep learning, NLP and generative AI.

**[View the live site](https://portfolio-iota-bice-nvg9v989rz.vercel.app/)**

![Portfolio home page](assets/preview.jpg)

## What is on the site

- **Projects**, each with an animated line that follows a request through its architecture
- **Skills** in six areas, drawn as a small neural network
- **Services**, education, certificates, achievements and contact details

## Projects

| Project | What it does | Built with | Links |
| --- | --- | --- | --- |
| **Career Copilot** | Scores a CV against a job, predicts a salary range in EGP and writes the cover letter | React, SageMaker, Bedrock, Lambda, DynamoDB, Cognito | [Site](https://career-copilot-website.amplify.app/), [code](https://github.com/MARO00-prj/Career_Copilot) |
| **CivicPulse** | Lets residents report and vote on local issues, with AI duplicate checks and risk levels | React, TypeScript, Express, tRPC, Supabase, Leaflet, n8n | [Site](https://civic-final-ten.vercel.app/), [code](https://github.com/hallamohamad1-design/civic-final) |
| **Room management system** | Handles room and lecture hall bookings at AASTMT, with a view for each role | React, TypeScript, Supabase, Tailwind CSS | [Site](https://api-confection.vercel.app/), [code](https://github.com/zahraaabozaid/Hackathon-WebSec) |

## How it is built

Plain HTML, CSS and JavaScript, with no framework, dependencies or build step. The neural network runs on a canvas, and the other animations use CSS, SVG and small scripts.

The layout adapts to phones. Animations can be paused, and they stay off for visitors whose device is set to reduce motion.

```
index.html     page content, styles and scripts
assets/        images
vercel.json    static hosting settings for Vercel
```

## Run it locally

```bash
git clone https://github.com/MARO00-prj/Portfolio.git
cd Portfolio
```

Then open `index.html` in a browser.

## Update it

- **Add a project:** copy an `<article class="case">` block in `index.html` and edit it. The project counter updates by itself.
- **Change the years of experience:** edit `data-n` in the `.count` block.
- **Change the typed titles:** edit the `roles` list in the script.

## Contact

- Email: marawankamal382@gmail.com
- LinkedIn: [Marwan Hafez](https://www.linkedin.com/in/marwan-kamal-hafez)
- GitHub: [MARO00-prj](https://github.com/MARO00-prj)
