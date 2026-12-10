# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 12 |
| WORTHY | 3 |
| FIX-FIRST | 2 |
| NOT-INDEXABLE | 7 |
| Hard failures | 7 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/2023/08/04/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, word_count, meta_description, structured_data |
| `/about/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/contact/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/hello-world/` | 75 | FIX-FIRST | sitemap, click_depth, word_count, meta_description, structured_data |
| `/services/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/wp-json/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/wp-json/wp/v2/pages/59/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-json/wp/v2/pages/60/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-json/wp/v2/pages/61/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-json/wp/v2/pages/62/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-json/wp/v2/posts/1/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
