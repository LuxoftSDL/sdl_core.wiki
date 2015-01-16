## Environment with cmake-3.1.0 and make-4.1
You will run into permissions issues when trying to make. The way I got it working is:
* sudo make
* sudo make install
* sudo chown -R <name> .
* sudo chgrp -R <group> .

## Running smartdevicelink executable from build_dir/bin directory
* export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:.:../3rd_party/lib:/usr/local/lib