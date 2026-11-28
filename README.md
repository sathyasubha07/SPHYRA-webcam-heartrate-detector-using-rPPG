# SPHYRA-webcam-heartrate-detector-using-rPPG
## Overview

Remote photoplethysmography (rPPG) estimates the cardiac pulse from tiny colour changes in the skin, captured by an ordinary RGB camera. With a still face, steady light and a few seconds of video, the heart rate appears as a clear peak in the frequency spectrum of the skin colour signal.

This repository implements the full chain: face detection, skin region extraction, signal extraction, filtering, frequency analysis, classical rPPG algorithms, classical machine learning and a small neural network, and compares all of them on public data.

## The Idea: Why a Camera Can See a Pulse

Every heartbeat pushes blood into the capillaries of the face. Blood absorbs green light more strongly than surrounding tissue, so skin brightness changes very slightly in sync with the pulse, on the order of a fraction of a percent. The change is invisible to the eye, but averaging thousands of skin pixels per frame makes it measurable.

A resting heart rate of 60 to 100 BPM corresponds to roughly 1.0 to 1.7 Hz, so the pulse shows up as a dominant peak in the FFT of the averaged colour signal.

The difficulty is that the signal is tiny compared with everything else that changes pixel values: head movement, lighting changes, camera auto-exposure and compression. Most of the project is about separating the pulse from these disturbances.

## Applications
Contactless vitals for telehealth and fitness apps.
Wellness monitoring where touching a sensor is inconvenient.
Driver or user state monitoring from an ordinary camera.
A hands-on example of how classical signal processing and machine learning complement each other.

## Limitations
Motion: talking or head movement corrupts the signal; accuracy drops sharply.
Lighting: dim or flickering light weakens or aliases the pulse.
Skin tone: darker skin reflects less light, giving a weaker signal that needs better algorithms and more illumination.
Camera compression and auto-exposure: laptop webcams smooth out small colour changes and adjust brightness continuously.
Small datasets: deep models overfit easily on a few dozen subjects, and classical methods are often competitive. Findings are reported as they come out.
Not clinical: estimates are only valid in controlled conditions and do not replace a medical measurement.
