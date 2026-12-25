# Internal Link Release Review

Review internal links after a template update or a navigation change. Focus on paths that a reader uses to move from an entry page to a useful action or related document.

## Checklist

- [ ] Pick a sample from each changed template, including at least one page in a nested directory.
- [ ] Check header, footer, breadcrumb, and in-content links. Confirm relative paths resolve correctly from each directory depth.
- [ ] Verify the destination serves the intended page rather than a generic fallback that happens to return a successful response.
- [ ] Check fragment links against the headings and element IDs on their destination pages.
- [ ] Rerun the check after deployment and record which template produced each broken link.

## Example review record

| Source page | Link label | Expected target | Observed issue |
| --- | --- | --- | --- |
| `/guides/setup/` | Setup checklist | `/resources/#setup` | Heading ID changed |

An incorrect relative path in a shared footer may pass on the homepage while failing on nested articles. Sample both depths before approving the release.

## Related resource

Site: sportsplusdownloadapk.com

[Visit sportsplusdownloadapk.com](https://sportsplusdownloadapk.com/)
