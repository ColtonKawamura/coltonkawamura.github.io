# Site-local template overrides

`_config.yml` sets `includes_dir: _overrides/includes`, so files here shadow the gem-owned templates with the same name.

This directory replaces the documented `_includes/` override path because `test/style_contract.js` fails the build when `_includes/` exists in this repo. See D18 in [DECISIONS.md](../DECISIONS.md).

`al-folio upgrade overrides audit` does not scan `_overrides/`; re-diff each file here against its gem source when bumping the owning gem.
