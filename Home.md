Welcome to the Robotic Studio's Selfie Drawing Robot!

Created and Opperated by: Mila Burnham, Benjamin Cooper, and Elliot Butterfield-Gill

# **Project Overview:**
The Selfie Drawing Robot is an autonomous system designed to convert facial images into stylised sketches using a UR3 robot. Its primary purpose is to capture a person’s selfie, extract meaningful facial features, and reproduce them as a drawing through robotic arm control.

# **Key Features / Subsystems**
1. Image Processing Subsystem

> * Uses OpenCV and Dlib for face and facial feature detection.

> * Applies edge detection and noise reduction to extract drawable points.

> * Categorizes points into face regions for organized path planning.

2. TSP Path Optimization Subsystem

> * Takes raw image points and computes the most efficient path using TSP algorithms to minimize robot motion time.

3. Coordinate Transformation Subsystem

> * Converts image-based coordinates into robot-friendly physical coordinates on the drawing surface.

4. Robot Motion Control Subsystem

> * Interfaces with the UR3 robotic arm.

> * Executes the optimized drawing trajectory with precision and stability.

5. System Integration and Testing

> * Includes robust end-to-end testing for data accuracy, drawing fidelity, and system reliability across multiple selfie inputs.