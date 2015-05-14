## Find / replace changes

These case-sensitive changes should be run (with care!) on theme or plugin code which relies on Developer's Custom Fields:

| Find | Replace |
|-----|-----|
| `SLT_CF_` | `PDCF_` (constants should be in `wp-config.php`) |
| `slt_cf_register_box` | `Pilau_DCF::register_box( $box )` |

## Internal changes

In theory these changes should be completely internal to the plugin.

| Old | New |
|-----|-----|
| `SLT_CF_TEXT_DOMAIN` | `$this->get_plugin_name()`|
| `SLT_CF_VERSION` | `$this->get_version()` |
| `SLT_CF_NO_OPTIONS` | _no longer needed_ |
| `SLT_CF_REQUEST_PROTOCOL` | _no longer needed_ |
| `SLT_CF_PRIMARY_FILE_PATH` | `PDCF_PRIMARY_FILE_PATH` |
| `.slt-cf-` | `.pdcf-` |
| `.slt-fs-` | `.pdcf-fs-` |
| `.slt-cf` | `.pdcf-field` |