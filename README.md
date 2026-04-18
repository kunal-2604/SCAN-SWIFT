# EdgeIDX - Aadhaar Card OCR Scanner

A Flutter-based mobile application that uses advanced OCR technology to scan and extract information from Indian Aadhaar cards quickly and accurately.

## Features

- **Camera Integration**: Real-time camera preview with guided overlay for optimal card positioning
- **Smart OCR Processing**: Automatic text extraction from Aadhaar cards using server-side AI processing
- **Image Cropping**: Intelligent cropping to focus on relevant card areas
- **Data Extraction**: Extracts key information including:
  - Full Name
  - Date of Birth
  - Gender
  - Aadhaar Number
- **User-Friendly Interface**: Clean, intuitive design with responsive layouts
- **Error Handling**: Robust error handling for camera permissions and processing failures
- **Firebase Integration**: Configured for Firebase services

## Screenshots

*(Add screenshots here)*

## Getting Started

### Prerequisites

- Flutter SDK (^3.6.1)
- Dart SDK
- Android Studio or VS Code with Flutter extensions
- Android/iOS device or emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/scan_swift.git
   cd scan_swift
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase** (if using Firebase features)
   - Add your Firebase configuration files to `android/app/` and `ios/Runner/`
   - Update `lib/firebase_options.dart` with your Firebase project details

4. **Set up OCR Server**
   - The app communicates with an OCR server at `http://192.168.254.243:8000/extract-aadhaar`
   - Ensure the server is running and accessible
   - Update the server URL in `lib/result_screen.dart` if needed

5. **Run the app**
   ```bash
   flutter run
   ```

### Build Instructions

**Android APK:**
```bash
flutter build apk --release
```

**iOS (on macOS):**
```bash
flutter build ios --release
```

## Project Structure

```
lib/
├── main.dart              # App entry point
├── home_screen.dart       # Welcome screen with scan button
├── scan_screen.dart       # Camera interface for card scanning
├── progress_indicator.dart # Processing animation screen
├── result_screen.dart     # Displays extracted Aadhaar details
├── aadhaar_format.dart    # Guidelines for proper card scanning
└── firebase_options.dart  # Firebase configuration

android/                   # Android-specific code
ios/                       # iOS-specific code
images/                    # App assets (icons, GIFs, sample images)
```

## Dependencies

- **camera**: Camera functionality
- **permission_handler**: Camera and storage permissions
- **image**: Image processing and cropping
- **http**: Server communication for OCR
- **firebase_core**: Firebase integration
- **google_fonts**: Custom typography
- **image_picker**: Alternative image selection

## API Integration

The app sends captured images to an OCR service endpoint:
- **Endpoint**: `POST http://192.168.254.243:8000/extract-aadhaar`
- **Input**: Multipart form data with image file
- **Output**: JSON response with extracted Aadhaar details

## Permissions Required

- **Camera**: To capture Aadhaar card images
- **Storage**: To save processed images temporarily

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with Flutter
- OCR processing powered by custom AI service
- Icons and assets from various sources
