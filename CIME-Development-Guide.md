# CIME Development Guide

## Integration

Requests to merge changes into the CIME trunk are done by submitting a pull request on github.

Prior to integration and accepting a pull request, the CIME standalone tests need to be run:

    ./create_test \
        -component drv \
        -xml_mach yellowstone \
        -xml_compiler intel \
        -xml_category prealpha \
        -xml_list ../driver_cpl/cimetest/testlist_drv.xml \
        -testroot /some/path/tests-cime-27dbd045 -testid 27dbd045
