# Instructions wiki!

1. Locate IVBSS video on the UMTRI server based on driver-id, camera view and trip number.
Videos are located in the `\\tri-esgdb\DataE\IvbssLv\Fot` folder and marked as `.bin` files. You will need server access for this step.

For example, Driver 2 and Trip Number 23 for the forward camera view can be found at:
`\\tri-esgdb\DataE\IvbssLv\Fot\002\Video\Forward_501_0048.bin`

2. Use Mich Rasulis' `MakeAviFile.exe` Windows executable to convert this customized file to standard AVI file (manual step). You will need to install the software first on a Windows machine. The program will construct an AVI file from the individual frames in the file with the timestamp you specified in fps. You can convert individual files or a folder. Most camera views are **10 fps** with the exception of cabin video which is **2 fps**. Frame height and width are 240 and 720 respectively.

3. Query `IndexForward` table in `SpFot` database to find closest `VideoTime` to given timestamps (centiseconds). You will need server access for this step.

4. Find associated `ForwardCount` (frame number).

5. Subtract offset (assuming it doesn't start at frame 0) to get the frame number. Or you use the index of pandas DataFrame from the query in step #3 if you are using Python.

6. Knowing the fps and the frame number, we can specify the appropriate timeframe in seconds as the offset frame number divided by 10 for the `ffmpeg` command. You will need to have `ffmpeg` installed beforehand.

For example, the following command specifies a window from 779.1 to 783.7 seconds since we know the AVI was created at 10 fps and we are interested in frames 7791 to 7837 (which corresponds to ForwardCount 7800 and 7846, respectively). `ffmpeg -i Forward_10148_1496.avi -ss 779.1 -to 783.7 -c copy Forward_10148_1496_78180_78650.avi`

**Note**: Frame numbers will usually not align with VideoTime (cs).

## Example Calculation
Assuming we want to get a video that corresponds to this device, trip, and camera view.
We accomplish step 1 & 2 but converting the file <file> into an AVI file.

