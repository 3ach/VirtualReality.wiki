The camera will be calibrated using an in-frame checkerboard pattern.

The general algorithm will be to process the image to detect the corners of the squares, compare them to the known pattern for the checkerboard, and calculate the changes in orientation and distance.

## Detecting the checkerboard pattern
 * [General information] (https://en.wikipedia.org/wiki/Chessboard_detection)
 * Find edges in image using [Canny edge detection](https://en.wikipedia.org/wiki/Canny_edge_detector)
 * Maybe look at lines using [Hough transform](https://en.wikipedia.org/wiki/Hough_transform)?
 * Maybe look at [corner detection methods](https://en.wikipedia.org/wiki/Corner_detection)?
