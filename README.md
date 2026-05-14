# Cold Case Files — truecrime.fluidfortune.com

An independent true crime research archive.

## Live Site
[truecrime.fluidfortune.com](https://truecrime.fluidfortune.com)

## Structure

```
/                       Hub — Cold Case Files landing page
/zodiac/                The Zodiac Files (261KB — full 17-page archive)
/zodiac/images/         Composite sketch, Gaikowski, Allen photos
/zodiac/research-notes.md   Long-form book draft (84KB)
/mcstay/                The McStay Files (126KB — full 14-page archive)
/mcstay/research-notes.md   Long-form book draft (28KB)
/girardot/              Placeholder — in development
/socal-oc/              Placeholder — in development
/contributors/          Tom Voigt, Frank Girardot profiles
```

## Deployment — GitHub Pages

1. Create a repo named `truecrime-site` (or any name)
2. Push the contents of this folder as the repo root
3. Settings → Pages → Deploy from branch → main → / (root)
4. In Cloudflare DNS for fluidfortune.com:
   - Add CNAME: `truecrime` → `<username>.github.io`
5. GitHub detects the CNAME file and configures the custom domain automatically

## Subdomain Option

To run each case as its own subdomain (zodiac.fluidfortune.com, mcstay.fluidfortune.com):
- Create separate repos for each case
- Add a CNAME file in each repo with the subdomain
- Add corresponding CNAME DNS records

## Contributors
- **Tom Voigt** — Founder, ZodiacKiller.com
- **Frank C. Girardot** — SoCal crime journalist

## Notes
- No living person is accused of any crime
- All suspect analysis represents this archive's researcher's views
- Research notes are long-form book drafts suitable for NotebookLM or TTS
