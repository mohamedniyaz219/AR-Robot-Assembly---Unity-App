# AR Robot Assembly

An Augmented Reality (AR) application built with Unity for robot assembly visualization and interaction.

## Project Overview

This Unity project implements an AR experience for robot assembly, featuring interactive 3D models and assembly guidance. The application utilizes Unity's XR toolkit to provide an immersive augmented reality experience.

## Features

- Augmented Reality robot visualization
- Interactive 3D robot models
- Assembly step-by-step guidance
- Real-time 3D rendering with Universal Render Pipeline (URP)

## Project Structure

```
Assets/
├── Materials/          # Material assets for 3D models
├── Models/            # 3D robot models and meshes  
├── Prefabs/           # Reusable game objects
├── Scenes/            # Unity scene files
├── Scripts/           # C# scripts for functionality
├── XR/               # XR and AR specific assets
└── Light Hearted Tech/ # External assets
```

## Technical Requirements

- Unity 2021.3 LTS or newer
- Universal Render Pipeline (URP)
- XR Toolkit for AR functionality
- Compatible AR device (ARCore/ARKit supported devices)

## Getting Started

### Prerequisites

1. Unity Hub installed on your system
2. Unity Editor (2021.3 LTS or newer)
3. AR-compatible mobile device
4. Android SDK (for Android builds) or Xcode (for iOS builds)

### Setup Instructions

1. Clone this repository
2. Open Unity Hub
3. Click "Add" and select the project folder
4. Open the project in Unity Editor
5. Ensure XR packages are properly imported
6. Build and deploy to your target AR device

## Build Configuration

### Android (ARCore)
- Minimum Android version: 7.0 (API level 24)
- ARCore support required
- Target architecture: ARM64

### iOS (ARKit)
- Minimum iOS version: 11.0
- ARKit compatible device required
- Xcode for building and deployment

## Scripts and Components

The project includes custom C# scripts for:
- Robot assembly logic
- AR interaction handlers
- Animation controllers
- User interface management

## Assets Attribution

This project includes assets from Light Hearted Tech for enhanced visual quality and functionality.

## License

This project is for educational and demonstration purposes. Please respect all third-party asset licenses.

## Contributing

When contributing to this project:
1. Follow Unity coding conventions
2. Test thoroughly on target AR devices
3. Update documentation as needed
4. Ensure compatibility with specified Unity version

## Support

For issues or questions regarding this AR Robot Assembly project, please create an issue in the repository or contact the development team.