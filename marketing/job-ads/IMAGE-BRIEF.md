# Image Brief — Prompt for the 3LA Cowork Folder

Paste the prompt below into the 3LA Cowork folder (the environment that can access the photos folder). Fill the two `[...]` paths first. It turns real 3LA site photos into hero images for each advertised role, for LinkedIn + Facebook.

---

## Prompt (copy-paste)

```
You have a folder of real 3LA site photos at [PATH TO PHOTOS FOLDER].

3LA is a construction labour and project-support business. We're running a
recruitment campaign on LinkedIn and Facebook, and the ad copy already exists
(roles below). I want one strong hero image per role, built from the photos in
that folder.

For each role, use the photos EITHER as (a) style/composition inspiration to
generate a fresh, clean image, OR (b) directly enhance/edit an actual photo
(re-crop, tidy, colour-grade, upscale, fix framing) to suit the role. Pick
whichever gives the most credible, professional result.

Roles to cover:
- Civil Supervisor (mining camp, 2:1 swing)
- General Labourers
- Skilled Labourers / Trades Assistants
- Traffic Controllers
- Plant / Machine Operators
- Pipelayers / Drainers
- Carpenters / Formworkers
- Concreters
- Steel Fixers
- Scaffolders
- Riggers / Doggers
- Site Supervisors
- Leading Hands
- General "register interest" / talent-pool image

Style & rules:
- Realistic, professional, Australian construction / civil / mining feel.
  Workers in the correct high-vis PPE and hard hats for the role.
- Warm natural light, sharp documentary look. Keep the style CONSISTENT across
  the whole set so the campaign reads as one brand.
- No text or logos baked into the image — the post caption carries all copy.
- No real company branding, no impersonation, no fake signage.
- Match the role to the scene: traffic controller with stop/slow bat at road
  works; plant operator by an excavator; scaffolder on scaffold; steel fixer
  tying reo; concreter finishing a slab; supervisor with tablet reviewing site.
- If a source photo shows real, recognisable people, keep them
  non-identifiable (or confirm you have their consent) before using it.

Output:
- Two crops per role: 1.91:1 (or 1:1) for LinkedIn, and 4:5 (or 1:1) for Facebook.
- Save to [PATH TO OUTPUT FOLDER], named like
  civil-supervisor-linkedin.png / civil-supervisor-facebook.png.
- For each image, tell me which source photo it came from and whether it was
  "inspiration" or "edited".

Before generating, if any role has NO suitable source photo, ask me rather than
inventing something misleading. Use Higgsfield for generation/editing
(generate_image with the photo as a reference, or the edit tools —
upscale_image, outpaint_image, remove_background, reframe — for real photos).
```

---

## Notes
- Fill both placeholders: the photos folder path and the output folder path.
- The role list matches the ad suite in this folder (`marketing/job-ads/`) plus the Civil Supervisor ad in `marketing/linkedin/`.
- Keep the "no baked-in text/logos" rule — the ad captions already carry all copy.
