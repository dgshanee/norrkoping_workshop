    # # # This source code is subject to the license referenced at
    # # # https://github.com/NRLMMD-GEOIPS.

`norrkoping_workshop` GeoIPS Plugin
==========================

The norrkoping_workshop package is a GeoIPS-compatible plugin, intended to be used within
the GeoIPS ecosystem.  Please see the
[GeoIPS Documentation](https://github.com/NRLMMD-GEOIPS/geoips#readme) for
more information on the GeoIPS plugin architecture and base infrastructure.

Package Overview
-----------------

The norrkoping_workshop plugin provides functional GeoIPS workflows for the RGB algorithms decided upon in the 2025 RGB Experts and Developers Workshop in Norrkoping, Sweden.

System Requirements
---------------------

* geoips >= 1.14.2
* Test data repos contained in $GEOIPS_TESTDATA_DIR for tests to pass.

IF REQUIRED: Install base geoips package
------------------------------------------------------------
SKIP IF YOU HAVE ALREADY INSTALLED BASE GEOIPS ENVIRONMENT

If GeoIPS Base is not yet installed, follow the
[installation instructions](https://github.com/NRLMMD-GEOIPS/geoips#installation)
within the geoips source repo documentation:

Install norrkoping_workshop package
----------------------------
```bash

    # Ensure GeoIPS Python environment is enabled.

    # Clone and install @package@
    git clone https://github.com/dgshanee/norrkoping_workshop $GEOIPS_PACKAGES_DIR/norrkoping_workshop
    pip install -e $GEOIPS_PACKAGES_DIR/norrkoping_workshop

```
