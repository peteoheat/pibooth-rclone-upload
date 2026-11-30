# Changelog

## 1.6.0

- New option `RCLONE_sidecar_files`: a comma-separated list of file names in the
  picture folder that are re-uploaded whenever they change, regardless of
  `RCLONE_file_extensions`, and never recorded in the manifest. The default is
  `index.html,gallery.html,privacy.html,robots.txt,thumbs.json` (previously only
  `thumbs.json` and `gallery.html` were hard-coded).
- Sidecar files are now uploaded only when their modification time or size changes,
  instead of on every upload pass. They are sent once after each pibooth start.
- Existing installs: the `[RCLONE]` section is only auto-added when missing, so add
  `RCLONE_sidecar_files` to `pibooth.cfg` by hand to change the list. The default
  applies otherwise.

## 1.5.0

- Now packaged for PyPI: `pip install pibooth-rclone-upload`. pibooth discovers the
  plugin automatically through its `pibooth` entry point, so nothing needs to be
  added to `[GENERAL] plugins`.
- The module is renamed from `pibooth-rclone-upload.py` to `pibooth_rclone_upload.py`
  (a hyphen is not a valid Python module name). Users who loaded the file by path
  must remove that path from `plugins` after installing from PyPI.
- The `pibooth.cfg` section is renamed from `[RCLONE_UPLOAD]` to `[RCLONE]`. Rename the
  header of an existing section; the option names are unchanged.

## 1.4.0

- Last release distributed as a single file loaded through `[GENERAL] plugins`.
