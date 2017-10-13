image_downloader.py only downloads images. It is used for seeing maximum download speeds for a particular stream or list of streams.

## Inputs:
image_downloader.py takes three inputs, a filename, a run-type, and an integer. The filename should be a .txt file with a list of m3u8 streams for openCV to use. The run-type should either be "num" or "time" based off if you want the program to download from each stream for a set amount of time, or until it has downloaded a set number of frames from that stream. The final integer is either the number of images you want to be downloaded from each stream or the amount of time you want to download for (in minutes).

## Outputs:
image_downloader.py will output text to the command line as it is running, updating the user with the status of streams as they are being opened, then the current FPS the program is running with along with raw images downloaded and time elapsed. At the conclusion of a successful run of the program, it will output one final average FPS for the run as a whole.

## Results:
Raw data is in the results folder of this repository, graphical representations are at the link below.
https://drive.google.com/drive/folders/0B2gIqcqZw-KLS1Y1ZFRYUmR5QVk?usp=sharing