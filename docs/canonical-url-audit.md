# Canonical URL Audit

Use this audit when content can be reached by several URLs, such as hostname variants, duplicate file paths, or tracking parameters. Create a small map of equivalent addresses before changing templates.

## Checklist

- [ ] Pick the preferred address for each affected page based on the URL you intend visitors to share. Write the full address into the release record.
- [ ] Inspect the published page source and check its canonical declaration, if present. Confirm that the declared URL resolves to the intended content.
- [ ] Check how a visitor reaches the preferred URL from menus, breadcrumbs, and related content. Update internal references that consistently select an obsolete variant.
- [ ] Review the sitemap alongside the internal link inventory. Keep the preferred paths consistent across both.
- [ ] Retest an alias with a tracking parameter. Record whether it redirects or stays accessible and verify that the resulting behavior matches your documented intent.

## Example review record

| Variant pattern | Intended result | Where to verify |
| --- | --- | --- |
| `/guide/index.html` | 301 to `/guide/` | HTTP response and final address |

Review one listing page as well as a detail page. Template inheritance can make the former emit a different canonical pattern.

## Related resource

Site: forwardemail.net

[Visit forwardemail.net](https://forwardemail.net/)
