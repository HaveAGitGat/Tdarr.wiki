## Overview

Tdarr is designed to automatically manage transcoding and health checking of your media libraries. If you've used HBBatchBeast, a lot of the settings will look familiar.

### Add a Library
* Add a new library on the 'Libraries' tab and specify a source folder
* Select the container types you'd like to scan for and then click the 'Scan (Fresh)' button. This will do a fresh scan of the library and extract meta-data from files which fit your specified container settings. The data will then be saved in the database.
* Provide a base folder path e.g. C:\ or \ and the folder browser will show subfolders available to navigate to using the buttons.

### Scanning your Library
* 'Scan (Find new)'.  This does 2 things - it removes files from the database which don't exist anymore, and adds newly detected files. Turn on 'Folder watch' to automate this process.
* Alternatively do a 'Scan (Fresh).  This is the same as Find new, except it removes all data in the selected library and begins the scan again.

_Please Note: Both scanning options result in all new files being added to both the transcode queues and the health check queues. If you're not interested in using one or the other, then just make sure not to fire up any workers for that respective queue._

### Transcoding

In the library transcode settings, you can either use plugins or manually set to transcode either video files or audio files.  
* For in depth information on using and creating Tdarr plugins please see the plugins page [here](https://github.com/HaveAGitGat/Tdarr/wiki/4---Plugins)
* For in depth information on HandBrake presets, please see the official documentation [here.](https://handbrake.fr/docs/en/latest/technical/official-presets.html)

#### Plugin Stacking
You can stack plugins but this will increase the number of transcode/remux passes on a file. It's best to use/create a plugin which can do what you need all at once.

#### Manual transcoding with FFmpeg
In the manual settings, if using FFmpeg, you need to separate the input and output parameters with a comma. Such as: '-r 1,-r 24'. 

_User contributed examples on how to transcode using custom configuration, are available on the [FFmpeg manual transcoding page](https://github.com/HaveAGitGat/Tdarr/wiki/9-FFmpeg-manual-encoding-examples)._  Please help support this application by submitting your favourite profiles on the wiki.

#### Transcoding with Handbrake presets
Here are some HandBrake preset examples:
1. -e x264 -q 20 -B
1. -Z "Very Fast 1080p30"
1. -Z "Very Fast 480p30"
1. -Z "Very Fast 480p30" nvenc_h265 (uses hardware encoding - must be using aio container)

Alternatively, you can create your own and import it, (Don't forget the -Z at the end along with the preset name which can be found by searching for 'name' within the json file):
--preset-import-file "C:\Users\HaveAGitGat\Desktop\testpreset.json" -Z "My Preset"

_Please note: If you're having trouble with custom presets, it may be due to a known bug with the HandBrakeCLI (will be fixed in next HandBrakeCLI release). Please see [this](https://github.com/HandBrake/HandBrake/issues/2047) for a temporary solution._

#### Transcoding with handbrake manual configuration
User contributed examples on how to transcode using custom configuration, are available on the [Handbrake Manual Encoding Examples](https://github.com/HaveAGitGat/Tdarr/wiki/8-Handbrake-Manual-Encoding-Examples) page.  Please help support this application by submitting your favourite profiles on the wiki.

#### Transcode Filters
These are applied when the items are being processed in the transcode queue. If files do not meet the transcode requirements then they will be passed.

#### Health Checks
Quick health checks are done using HandBrake's --scan feature which checks file header for errors. Thorough health checks are done using FFmpeg to go through all frames in a video file.

#### Scheduling and Workers
Watch out for the schedule settings. If scheduled blocks are ticked, and worker limits are set at the top of the 'Tdarr' tab, then workers will be fired up even if you keep closing them down. It's also important to note that workers won't process items for the respective library outside the selected time blocks.


