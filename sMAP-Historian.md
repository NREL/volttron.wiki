[Available Test Instance of sMAP](sMAP-Test-Instance)

The previous version of the DataLogger automatically created the sMAP source if it did not exist. The new sMAP historian does not use sMAP libraries so this step must be done manually.

Create an smap.ini file such as this:

    [report 0]
    ReportDeliveryLocation = \<URL\>/backend/add/\<KEY\>

    [/]
    type = Collection
    uuid = SOME_UUID
    Metadata/SourceName = SOURCE_NAME

    [/test]
    type = smap.driver.BaseDriver
    Metadata/Instrument/Manufacturer = sMAP Implementer Forum
    StartVal = 10

Then start smap with: twistd -n smap smap.ini

Let it run enough to publish some data then stop. You can now use the source for your smap historian.