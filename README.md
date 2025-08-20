# AR Bottle Shooting Game

A simple web-based augmented reality (AR) shooting game that uses a chocolate milk bottle as a marker.

## Features

- Uses the device camera to detect a chocolate milk bottle
- Displays an AR overlay on the detected bottle
- Allows users to tap/click to shoot at the virtual bottle
- Provides visual feedback and score tracking

## Setup Instructions

### 1. Prepare the Marker Image

1. Take a clear, high-contrast photo of your chocolate milk bottle
2. Save it as `photo.png` in the `assets/targets` directory
3. Go to the [MindAR Target Generator](https://hiukim.github.io/mind-ar-js-doc/tools/compile/)
4. Upload your `photo.png` image
5. Download the compiled `.mind` file
6. Save the `.mind` file as `bottle.mind` in the `assets/targets` directory

> **Note:** The quality of the AR experience heavily depends on the quality of your marker image. For best results:
> - Use a high-resolution image (at least 1080px)
> - Ensure good lighting with no reflections
> - Capture distinctive features of the bottle
> - Include the entire bottle in the frame
> - Use a contrasting background

### 2. (Optional) Add 3D Bottle Model

1. If you have a 3D model of the bottle (in `.glb` or `.gltf` format), place it in the `assets/models` directory as `bottle.glb`
2. The game will automatically use your 3D model instead of the placeholder

### 3. (Optional) Add Sound Effects

1. Place sound effect files in the `assets/sounds` directory:
   - `hit.mp3` - Sound played when the bottle is hit
   - `miss.mp3` - Sound played when the shot misses

### 4. Running the Game Locally

#### Using Node.js (Recommended)

1. Make sure you have [Node.js](https://nodejs.org/) installed
2. Open a terminal in the project directory
3. Run `npm install` (first time only)
4. Run `npm start`
5. Open a browser and navigate to `http://localhost:8080`

#### Using Python

```bash
# Python 3
python -m http.server 8080

# Python 2
python -m SimpleHTTPServer 8080
```

#### Using any other HTTP server

You can use any HTTP server to serve the files in the project directory.

### 5. Testing on Mobile Devices

For testing on mobile devices, you need to:

1. Make sure your computer and mobile device are on the same network
2. Find your computer's IP address (e.g., 192.168.1.100)
3. Access the game from your mobile device using `http://YOUR_IP_ADDRESS:8080`

For HTTPS (required by some browsers for camera access):

1. Use a service like [ngrok](https://ngrok.com/) to create a secure tunnel:
   ```bash
   ngrok http 8080
   ```
2. Access the game using the HTTPS URL provided by ngrok

## How to Play

1. Open the game URL on a mobile device
2. Grant camera permissions when prompted
3. Point the camera at the chocolate milk bottle
4. Once detected, a virtual overlay will appear on the bottle
5. Tap anywhere on the screen to shoot at the bottle
6. Score points for successful hits

## Technical Details

- Built with HTML5, CSS, and JavaScript
- Uses [MindAR.js](https://hiukim.github.io/mind-ar-js-doc/) for image tracking
- Uses [Three.js](https://threejs.org/) for 3D rendering
- Raycasting for shooting detection
- Mobile-friendly design

## Customization

You can customize the game by modifying the following files:

- `index.html` - Main HTML structure
- `styles.css` - Styling and appearance
- `script.js` - Game logic and behavior
  - `createBottleModel()` - Change the 3D model or appearance
  - `handleHit()` - Modify hit behavior and scoring
  - `flashBottle()` - Change hit visual effects

## Performance Tips

- Use a high-quality image with good lighting for the marker
- Ensure the camera has a clear view of the bottle
- Use a device with good processing power for smoother AR experience
- Use a simple, low-poly 3D model for better performance
- Optimize particle effects for lower-end devices 