# Publishing this wiki on GitLab

GitLab stores the wiki in a **separate Git repository** from the main project.

## Option A — Enable GitLab Wiki and clone

1. In your GitLab project: **Deploy** → **Wiki** → **Enable** (if not already).
2. Clone the wiki repo (GitLab shows the clone URL), for example:
   - `git clone https://gitlab.com/<group>/<project>.wiki.git`
3. Copy the contents of the **`wiki/`** folder from the main repository into the wiki clone (the `.md` files at the root of the wiki repo).
4. GitLab uses the **file name** (without `.md`) as the page title. Keep names like `Home.md` (GitLab often treats `home` as the default landing page — you can set the default page in wiki settings).
5. Commit and push.

## Option B — Keep wiki in main repo only

You can leave `wiki/` in the **main** repository as documentation and link it from the project README. Readers browse files on GitLab/GitHub without using the separate Wiki feature. This avoids maintaining two repos.

## Naming and links

- **Internal wiki links (GLFM):** use double-bracket wiki links, e.g. `[[Architecture]]`, where the name matches the wiki page file **without** `.md` (same slug GitLab uses in `/-/wikis/<slug>`). This is the format GitLab’s wiki UI expects for **sidebar tiles, nested pages, and cross-links**; older plain Markdown `[Architecture](Architecture)` can render as broken or non-navigating links after URL/slug handling changes.
- **Custom link text:** `[[Architecture|Architecture overview]]` shows different label text while pointing at the same page.
- If a page does not link, use the **Wiki** sidebar to create pages matching the filenames in this folder.

## Updating

When you add agent YAMLs or MCP entries, update **[[Agent-provider-catalog]]** and **[[MCP-providers]]** (or regenerate lists from `config/`). When dependencies change, update **[[Third-party-projects]]** and root `THIRD_PARTY_NOTICES.md`. Roadmap pages (e.g. **[[Agent-tools-roadmap]]**) are updated when design or implementation status changes.
