# Updating the website

Add pages to `_research/` (research), `_projects/` (projects, expository papers, and lectures), `_writing/` (writing), and `_music/` (music).

## Blog

Copy `_blog/template.md` to a new file such as `_blog/first-post.md`. Change the title and date, replace the sample text with Markdown, and remove `published: false` when ready. An optional `description` appears on the index. Commit to main. Posts appear newest first. Even unpublished files in this public repository are visible on GitHub.

## Reflections

Upload the score as `assets/reflections.pdf` and the recording as `assets/reflections.mp3`. Each placeholder updates independently on the next build.

## Projects and lectures

The `/projects/` page has three sections. Use `category: project` for software, computational investigations, and expository papers, or `category: lecture` for talks. Use `kind: "Expository paper"` for the Expositions section. For lectures, also set `setting:` where relevant.

Keep each entry consistent: one-sentence `description:`, `materials:` stating what is included, `primary_label:` and `primary_url:` linking to the PDF, handout, or code. Optional secondary links use `secondary_label:` and `secondary_url:`. Use `display_date:` when a season is more accurate than a month.

The shared `_includes/work-meta.html` renders date, type, contributors, setting, and materials on detail pages. Start from `_templates/project.md`, `_templates/note.md`, or `_templates/lecture.md`.

Put PDFs in `assets/`, and verify their paths. Commit changes to `main`; consult [GitHub Actions](https://github.com/JiayuEllieSu/JiayuEllieSu.github.io/actions) for deploy status. For local builds and link validation, follow the commands in [README.md](README.md). The link-check workflow also runs automatically on pushes.

Unfinished pages may be kept in `_drafts/` or `_draft_projects/`. They are not published as pages, but the repository is public. Keep custom theme changes as overrides; do not copy unchanged files from the pinned upstream theme.
