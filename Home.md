Welcome to the Edge-Grasping-Manus wiki!

algorithm part 1:
1-detects all the edges
2-assigns line segments to each of the edges
3-computes a set of features for lines and provides a list of matched pairs as good grasping candidates

algorithm part 2:
1-provides a 2D mask that determines the surrounded region by selected pair of lines
2-moves(shift) the marked pixels of discontinuity lines from background to the foreground
3-checks if the selected pair can be part of a closed contour (using marked pixels)
4-extracts all the points which are represented by the target lines

algorithm  part 3:
1-fits a ransac plane to the target points and considers the normal as one of the target frame axis (Z-axis)
2-determines the direction of the surface (it has to points out the camera and points in the surface)
3-fits 3D ransac lines to the extracted points of each 2D line segment
4-projects the fitted 3d lines on the fitted plane and considers the bisector as one of the target frame axis (X-axis)
5-takes average over the inlier points of fitted plane and considers as the location of the target frame

