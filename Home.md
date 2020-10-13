# Instructions wiki!

1. Locate IVBSS video on the UMTRI server based on driver-id, camera view and trip number.
Videos are located in the `\\tri-esgdb\DataE\IvbssLv\Fot` folder and marked as `.bin` files. You will need server access for this step. For example, Driver 2 and Trip Number 23 for the forward camera view can be found at:
`\\tri-esgdb\DataE\IvbssLv\Fot\002\Video\Forward_501_0048.bin`

2. Use Mich Rasulis' `MakeAviFile.exe` Windows custom executable to convert this customized file to standard AVI file (manual step). Obtain software from Mich directly (mich@umich.edu). You will need to install the software first on a Windows machine. I installed it at the root folder `C:\`. The program will construct an AVI file from the individual frames in the file with the timestamp you specified in fps. You can convert individual files or a folder. Forward and face videos are **10 fps** while cabin, left, right videos are **2 fps**. Frame height and width are 240 and 720 respectively. 

3. Query `{Cabin,Face,Forward,Left,Right}Index` table in `LvFot` database to find closest `VideoTime` to given timestamps (centiseconds). You will need server access for this step.

4. Find associated `{Cabin,Face,Forward,Left,Right}Count` (frame number).

5. Subtract offset (assuming it doesn't start at frame 0) to get the frame number. 

6. Knowing the fps and the frame number, we can specify the appropriate timeframe in seconds as the offset frame number divided by frame rate for the `ffmpeg` command. You will need to have `ffmpeg` installed beforehand.

For example, the following command specifies a window from 779.1 to 783.7 seconds since we know the AVI was created at 10 fps and we are interested in frames 7791 to 7837 (which corresponds to ForwardCount 7800 and 7846, respectively). `ffmpeg -i Forward_10148_1496.avi -ss 779.1 -to 783.7 -c copy Forward_10148_1496_78180_78650.avi`

**Note**: Frame numbers will usually not align with VideoTime (cs).

## Example #1 Calculation
**Objective**: Create a video clip that corresponds to driver=1, trip=20, and cabin camera view between the timestamps 50330 and 51580 centiseconds from the IVBSS dataset.

1. Select the file of interest. In this example, the file is located on the UMTRI server at  `\\tri-esgdb\DataE\IvbssLv\Fot\001\Video\Cabin_001_0020.bin`. Make sure file resides in a directory that is accessible by the `MakeAviFile.exe` program. Copy file if necessary.
2. Open the MakeAviFile program to convert the binary file. Select file/folder. Specify the frame rate and the frame height & width. Specify batch mode (or not). Specify filename name with `.avi` extension (not necessary for batch mode). Click `Create` button. This should create an AVI file that contains the entire trip.

![screenshot of software](https://github.com/caocscar/midasdataset/blob/master/makeavifile-software.png)

3. To trim the video to an arbitrary window, we use the software [ffmpeg](https://ffmpeg.org). But first, we need to look up the `CabinIndex` table on the UMTRI Server to get some additional information. Querying the driver/trip combination gives us the following results.

![screenshot of SQL query](https://github.com/caocscar/midasdataset/blob/master/cabinindex.png)

We can see that `50284` is the closest `VideoTime` before the start of the window and `51533` is the closest `VideoTime` before the end of the window. These correspond to `CabinCount` frames of 1004 and 1029 respectively. We see that the video starts at `CabinCount = 1` based on row 1 (this is not always the case though). `CabinCount` can be thought of as the frame number for the Cabin video.

4. Use the `ffmpeg` command in the Command Prompt or Terminal to trim the video:

`ffmpeg -i <input-filename> -ss <starttime> -to <endtime> -c copy <output-filename>`

where 
- `starttime` = (`CabinCount` at start of window - `CabinCount` at start of trip + 1)/fps = (1004 - 1 + 1)/2 = 502
- `endtime` = (`CabinCount` at end of window - `CabinCount` at start of trip + 1)/fps = (1029 - 1 + 1)/2 = 514.5

This results in the command:

`ffmpeg -i Cabin_001_0020.avi -ss 502 -to 514.5 -c copy Cabin_001_0020_trimmed.avi`

Done!

## Example #2 Calculation
**Objective**: Create a video clip that corresponds to driver=1, trip=20, and face camera view between the timestamps 50330 and 51580 centiseconds from the IVBSS dataset.

1. Select the file of interest. In this example, the file is located on the UMTRI server at 
`\\tri-esgdb\DataE\IvbssLv\Fot\001\Video\Face_001_0020.bin`.

2. Create the AVI video at a frame rate of 10fps.

3. We need to look up the `FaceIndex` table on the UMTRI Server to get some additional information. Querying the driver/trip combination gives us the following results.

![screenshot of SQL query](https://github.com/caocscar/midasdataset/blob/master/faceindex.png)

We can see that `50317` is the closest `VideoTime` before the start of the window and `51574` is the closest `VideoTime` before the end of the window. These correspond to `FaceCount` frames of 5027 and 5152 respectively. We see that the video starts at `FaceCount = 7` based on row 1. `FaceCount` can be thought of as the frame number for the Face video.

4. Use the `ffmpeg` command in the Command Prompt or Terminal to trim the video:

`ffmpeg -i <input-filename> -ss <starttime> -to <endtime> -c copy <output-filename>`

where 
- `starttime` = (`FaceCount` at start of window - `FaceCount` at start of trip + 1)/fps = (5027 - 7 + 1)/10 = 502.1
- `endtime` = (`FaceCount` at end of window - `FaceCount` at start of trip + 1)/fps = (5152 - 7 + 1)/10 = 514.6

This results in the command:

`ffmpeg -i Face_001_0020.avi -ss 502.1 -to 514.6 -c copy Face_001_0020_trimmed.avi`

**Note**: Notice how the times for the two examples are very similar even though the frame numbers are very different for the two camera views.
