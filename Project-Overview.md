# Project Overview

## Overview

This project aims to implement software for a companion computer that we can run on quadcopters (drones) to preprocess images from the camera, analyze them and adjust navigational parameters. As a demo workflow, we will get a picture from an analog camera, convert it into the black and white format, add some additional artifacts (a rectangle to catch a target for tracking), and output results into an analog format to translate output using VTX (a video transmitter). The project will be a background for automated drone tracking systems (out of scope for this open-source code).

![image](https://github.com/user-attachments/assets/73f3fd47-736b-4579-80ce-b4b180105e09)

## Target Build System

Since our companion board will run just one application, the project is built based on Buildroot.

## Hardware Platform

The project is designed for a supported platform: Raspberry PI Zero 2 W. It has enough power to preprocess low-res analog images at 30fps. 
