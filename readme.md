# CNCA

A theme for https://www.cnca06.org

## Asset versioning

Bump the theme version in `functions.php` and the `style.css` header whenever a CSS or JavaScript asset changes. The version in `functions.php` is used for cache-busting enqueued assets.

## Group lookup

The group lookup refreshes its local Airtable cache hourly using WordPress-Cron. WordPress-Cron runs when the site receives traffic, so configure a system cron to call `wp-cron.php` if refresh timing needs to be reliable. Search requests use the last successfully cached group list, do not call Airtable, and display how long ago that cache was last refreshed. Submitted searches update the URL with a field-specific parameter (for example, `?group_name=search+term` or `?group_id=search+term`), so they can be bookmarked or shared without colliding with WordPress query variables.

The public JSON endpoint `POST /wp-json/cnca/v1/group-lookup` searches the cached group list. `GET /wp-json/cnca/v1/groups` returns the full cached list, sorted by name ascending by default. Set `sort` to `name`, `city`, or `sub_district` (also accepted as `subdistrict`) to choose the sort key, and `order` to `asc` or `desc` to choose the direction. Add one or more `district[]` or `city[]` query parameters to include groups whose district or city starts with any supplied, case-insensitive prefix. Multiple values for the same filter are combined with OR; when both filters are supplied, a group must match both. For example, `/wp-json/cnca/v1/groups?district%5B%5D=04&city%5B%5D=Sac&sort=city&order=desc` includes groups in districts starting with `04` and cities starting with `Sac`, sorted by city descending. Use the standard WordPress REST API `_fields` parameter to limit the fields returned for each group, for example `/wp-json/cnca/v1/groups?district%5B%5D=04&_fields=name,id,district,city,type_format`.

## Translations

```sh
wp i18n make-pot . languages/cnca.pot
```
