## Find / replace changes

These case-sensitive changes should be run (with care!) on theme or plugin code which relies on Developer's Custom Fields:

* `SLT_CF_` >> `PDCF_` (constants should be in `wp-config.php`)

## Internal changes

In theory these changes should be completely internal to the plugin. However, do have a look if you've done extensive customisation.

* `SLT_CF_TEXT_DOMAIN` >> `$this->get_plugin_name()`
* `SLT_CF_NO_OPTIONS` >> _no longer needed_
* `.slt-cf-` >> `.pdcf-`
* `.slt-fs-` >> `.pdcf-fs-`
* `.slt-cf` >> `.pdcf-field`