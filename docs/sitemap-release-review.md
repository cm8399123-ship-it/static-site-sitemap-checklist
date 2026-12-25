# XML Sitemap Release Review

Use this procedure before submitting a sitemap or after adding, moving, or retiring a group of static pages. Start with the deployed site and the intended list of indexable pages. If your project already includes `build_sitemap.py`, run `py -3 build_sitemap.py` from the project root on Windows and review the output before uploading it.

## Checklist

- [ ] Parse the generated file as XML and confirm that every `<loc>` is an absolute production URL. Check that reserved characters in query strings are correctly XML-escaped.
- [ ] Compare the sitemap with your publish inventory. Remove entries that redirect, return errors, or intentionally carry a noindex directive.
- [ ] Spot-check pages from different templates. For each sample, record the final response, canonical URL if declared, and whether the sitemap lists the preferred address.
- [ ] Upload the sitemap and reopen the production file. Confirm that its content matches the approved build and that recently added pages appear.
- [ ] Where you monitor search crawling, record the sitemap location and submission or refresh date with the deployment notes.

## Example review record

| URL sampled | Published response | Preferred URL | Included in sitemap |
| --- | --- | --- | --- |
| `/guides/` | 200 | `/guides/` | Yes |

If the sitemap lists `/guides/index.html` and that address redirects to `/guides/`, update the sitemap entry to `/guides/` and test that it loads directly.

## Related resource

Site: ggpanalocasino.org

[Visit ggpanalocasino.org](https://ggpanalocasino.org/)
