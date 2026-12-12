# Profile maintenance

This public GitHub README is a content-first developer portfolio with self-hosted animated SVG graphics (owner decision 2026-12-12: "make it sick looking"). It is not a separate website.

## Principles
- Show a concise developer introduction, core technologies and **Angler Log only**.
- Do not include other personal or private projects, private repository links, infrastructure details, secrets or internal hostnames.
- Graphics (banner, project card, buttons, footer) are self-hosted SVGs in `assets/` with a light and a dark variant, switched with `<picture>` and `prefers-color-scheme`. Animation is SVG-internal only (SMIL), and every graphic has a text `alt`.
- No remote images or third-party stat/typing services, no `<script>` in SVGs, no static follower counters, no JavaScript and no GitHub Actions. No fish illustrations.
- Generated SVGs must keep the badge look: system fonts only (no web fonts), no external `href`.
- The public Angler Log link points to the intentionally limited `oberg89/SportfiskeDagboken-showcase`. It is not the private production repository.
- Technology badges in `assets/` are small, self-hosted, original decorative markers with accessible labels; they are not official vendor marks.
- The native GitHub sidebar and pinned repositories are independent of this README.

## Update and verification
1. Edit `README.md` and badge assets consistently. Keep fonts/text legible at typical README widths.
2. Check all SVG images for non-zero size, XML validity, and script-free source.
3. Preview on narrow and desktop layouts; verify links and asset paths in GitHub after uploading.
4. Make changes via PR with a reviewable diff. Avoid unwanted automatic deploy and external CI usage.
