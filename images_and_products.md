There are a few tools, services and procedures that relate to the images produced by the **LAST** pipeline.

# Nomenclature
* There are four cameras on each **LAST** mount, serviced by two computers (the Eastern and the Western)
* Each of the two computers has a storage area dedicated to each of the two cameras

For example:
* Mount 01 is serviced by the computers last01e and last01w
* Mount 01 has four cameras, two per computer:
  * Data from camera `01` (north-east) is stored on `last01e:/last01e/data1/archives/LAST.01.01.01`
  * Data from camera `02` (south-east) is stored on `last01e:/last01e/data2/archives/LAST.01.01.02`
  * Data from camera `03` (south-west) is stored on `last01w:/last01e/data1/archives/LAST.01.01.03`
  * Data from camera `04` (north-west) is stored on `last01w:/last01e/data2/archives/LAST.01.01.04`

# Location of products

# Viewing the images

The viewing of the images produced by the **LAST** pipeline has been separated into two independent processes
* A listener that watches for newly taken images to be completely written and feeds them to the relevant viewer(s).  If no viewers are active when the image is complete, nothing happens.
* A viewer, independent from the listener, which can be activated by the user

## last-ds9-feeder
The feeder:
* Is a _Linux_ service, started when the machine boots and kept alive by _**systemd**_
* Uses the _inotify_ mechanism to watch for closure events on `*.fits` files that have been open for writing.
* When a `*.fits` file is completely written, it finds out if any viewers are active on the local machine, using the `xpaaccess` tool. 
* If viewers are active, it feeds the file to each of them, using the `xpaset` tool.
* It no viewers are active, it keeps on listening
 
## last-ds9
This tool opens two `ds9` viewers:
* One on the local machine which will be showing the images from the local cameras
* Another one running on the peer machine, but displaying on the local machine.

This way:
* `Ds9` viewers run on the same machine where the images are written.
* We avoid transferring of the actual image files (which are rather huge), between the machines.  Only the rendered images will be transferred on the network.

For example, when running:
```
last-ds9
```
on the machine `last01e`, two `ds9` viewers should appear, each with two vertical frames:
* The left-side viewer (titled _**last01w**_) will show:
  * Images from the _NW_ camera in the upper frame and
  * Images from the _SW_ camera in the lower frame
* The right-side viewer (titled _**last01e**_) will show:
  * Images from the _NE_ camera in the upper frame and
  * Images from the _SE_ camera in the lower frame


# Offloading of images
TBD
