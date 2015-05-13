## Find / replace changes

These case-sensitive changes should be run (with care!) on theme or plugin code which relies on Developer's Custom Fields:

* `SLT_CF_` >> `PDCF_` (constants should be in `wp-config.php`)

## Internal changes

In theory these changes should be completely internal to the plugin. However, do have a look if you've done extensive customisation.

### Admin CSS changes
* `.slt-cf-` prefix changed to `.pdcf-`
* `.slt-fs-` prefix changed to `.pdcf-fs-`
* `.slt-cf` class changed to `.pdcf-field`