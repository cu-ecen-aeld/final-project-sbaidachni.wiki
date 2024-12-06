# Overview

This page provide's an overview of Sergii's contribution to the AESD Final Project.

# Video Link

[Video On Youtube](https://youtu.be/I6Px2RcEHzM)

# Video Outline

The video demonstrates:

- Created hardware (drone) with all needed components that are connected
- A device that has been used for development and testing of the application itself
- The operational Buildroot image on the drone and video output is broadcasting as an analog signal (5.8Ghz) available on an analog monitor.
- Demo of the code and its execution and the testing device through SSH.

# Challenges

My most difficult challenges when implementing this project were:

- I needed much hardware, built a drone and burnt several BEC before having a working prototype
- Testing on the drone directly is challenging since my image should not have SSH and networking, and I cannot use USB to connect to my raspberry since my BEC will blow right away
- It was hard to find information about "kiosk mode" applications using buildroot
- In future I will need to include more components into the image that are not supported by buildroot by default.

# Lessons Learned

The most important topics I learned from this project were:

- How to work with frame buffer
- How to use latest OpenCV version (last time I used C-style version and it was long time ago).
- Looks like that it's faster to create a buildroot image with opencv rather than use an existing image and install opencv on the top - very surprised
- End to end Buildroot image creation doesn't look complex, but I am still thinking about Yocto since it has more flexability.

