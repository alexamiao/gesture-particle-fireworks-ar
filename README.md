# Gesture-Controlled Particle Fireworks with AR

Interactive particle fireworks controlled by hand gestures. The computer version runs over a WebGL skyline of Los Angeles. The mobile AR version places the fireworks in the real sky through the phone camera.

Built with WebGL 2, MediaPipe hand tracking, and the Web Audio API.

![Fireworks and an aurora of sparks over a neon Los Angeles skyline at night, reflected in a lake](preview.jpg)

## Live demo

On a computer:
https://alexamiao.github.io/gesture-particle-fireworks-ar/

On a phone, in your own sky (AR):
https://alexamiao.github.io/gesture-particle-fireworks-ar/ar.html

## Gestures

| Gesture | What happens |
| --- | --- |
| Snap your fingers | Launches a rocket |
| Close and open your hand | Blooms a firework right at your hand, or bursts the rockets in flight |
| Wave your open palm up and down for 3 seconds | Paints an aurora made of particles |
| Hold a fist, then let go | Charges up and launches a giant firework |

Both hands work.

## Computer version

Open the link in a recent version of Chrome. Choose "Use my hands", allow the camera and microphone, and sit about an arm's length away in good light.

- The background is a cyberpunk version of Downtown Los Angeles, with City Hall, U.S. Bank Tower, and Wilshire Grand
- Five buildings have screens that show a close-up of every firework
- Fireworks light the buildings and reflect in the lake
- Some fireworks fall into the lake and become an aurora under the water
- A small live picture shows you in color, with your room removed

No camera? Choose "Use the mouse".

- Click to launch
- Press and hold for a giant firework
- Drag sideways to paint an aurora
- Press Enter to launch, Space to burst, and A to paint an aurora

## Phone version (AR)

Open the link in Safari on iPhone or Chrome on Android. Tap "Open the camera", then allow motion, camera, and microphone access. Hold the phone in one hand, and reach the other hand in front of the camera. It looks best outdoors at night.

- Fireworks stay in place in the sky when you turn the phone
- Your hand stays in front of the fireworks
- The camera picture darkens by day, and the fireworks light it with their colors
- Tap to launch, hold for a giant firework, and slide sideways to paint an aurora
- "Hide buttons" clears the screen for recording. Touch with two fingers to bring the buttons back

## How it works

- Each version is a single HTML file with WebGL 2 and no 3D library
- Hand tracking uses MediaPipe Hands, which finds 21 points on each hand
- A snap is recognized from the movement of the thumb and middle finger, and the microphone can confirm the sound
- Every spark is a particle, and its position is calculated as a function of time in the vertex shader
- The skyline is an original 3D model, rendered once with a custom path tracer and lit live by the fireworks
- All sound is synthesized in the browser with the Web Audio API
- The phone version uses the motion sensors to keep the fireworks in place
- Resolution drops automatically on slower devices

## Privacy

Camera and microphone data are processed on your device. Nothing is recorded or uploaded.

## Safety

This project contains flashing light. When you use the phone version, watch your step.

## Files

- `index.html`: computer version
- `ar.html`: phone version
- `preview.jpg`: image used on this page

## Credits

- Created by Alexa Miao, with code written with Claude by Anthropic
- Hand tracking and person cutout: [MediaPipe](https://github.com/google-ai-edge/mediapipe) by Google, Apache License 2.0
- Lettering: Limelight, SIL Open Font License 1.1
- The skyline is an artistic interpretation, and some buildings are imagined
