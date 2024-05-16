I haven't written this up yet but it will be here eventually!

Here is a script which takes a picture from the raspberry pi once a day (minus the 21 seconds for it to warm up):
Save this as a .sh script, which can then be run in terminal as ./camera24.sh (or something like that).

```bash
#!/bin/bash

###script sleeps for 24 hours before it runs

while sleep 86379; do
date=$(date +"%Y-%m-%d-%H.%M.%S")
extension="jpg"
new_filename=${date}.${extension}
destination_path=""/home/jleblanc/Pictures/testfolder"/${new_filename}"
# take a picture using libcamera, save it with a datename-based file name
rpicam-still -o $destination_path
#sync the picture to my google drive with rclone
rclone copy /Pictures/testfolder TestDrive:rpipics/Camera1
done
```
