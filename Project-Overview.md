# Project Overview

## Overview

This project aims to implement software for a companion computer that we can run on quadcopters (drones) to preprocess images from the camera, analyze them and adjust navigational parameters. As a demo workflow, we will get a picture from an analog camera, convert it into the black and white format, add some additional artifacts (a rectangle to catch a target for tracking), and output results into an analog format to translate output using VTX (a video transmitter). The project will be a background for automated drone tracking systems (out of scope for this open-source code).

![image](https://github.com/user-attachments/assets/73f3fd47-736b-4579-80ce-b4b180105e09)

## Target Build System

Since our companion board will run just one application, the project is built based on Buildroot.

## Hardware Platform

The project is designed for a supported platform: Raspberry PI Zero 2 W. It has enough power to preprocess low-res analog images at 30fps. We will use two boards for the development: Raspberry PI Zero 2 W, which should be attached to a drone and its camera and VTX to test and demonstrate the final product; Raspberry PI 4 to develop the software and test it on Raspbian prior to injecting code into our custom image. Additional components (except the drone) are a 5V BEC (to get a table power source for Raspberry from the drone battery) and a random analog-to-digital converter from Aliexpress.

**Note:** It could be possible to use a digital camera connected to Raspberry, but we would like to extend the functionality of existing drones using a companion computer rather than build our own.

## Open Source Projects Used

We will use [OpenCV](https://github.com/opencv/opencv) as the primary component for this project. If performance is not satisfied, we will switch to the Video for Linux standard library. We assume that the drone is running [ArduPilot](https://github.com/ArduPilot/ardupilot), and we will need [MavLink](https://mavlink.io/en/) to interact with it (out of scope).

## Previously Discussed Content

Video Lectures from Course 1 will focus on Buildroot and multithreading (pthread lib). We are not planning to reuse any code from the previous assignments.

## New Content

Software for the project will be developed from scratch.

## Shared Material

N/A

## Source Code Organization

Buildroot repository is hosted [here](https://github.com/cu-ecen-aeld/final-project-sbaidachni).
Software project itself is going to be hosted [here](https://github.com/sbaidachni/linux_video_tracking)

## Team members

No additional team members are going to be involved.

## Schedule Page

[Schedule Page](https://github.com/users/sbaidachni/projects/3/views/1?layout=table)

## Student Video Demos
[Video Demo Page](https://github.com/cu-ecen-aeld/final-project-sbaidachni/wiki/Sergii's-Final-Project-Video)


