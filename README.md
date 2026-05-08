# Camera Media Picker in React Native

This guide demonstrates how to implement image picking from the device's gallery and camera using the `react-native-image-picker` library in a React Native application.

## Prerequisites

- React Native project set up
- Basic knowledge of React Native components and state management

## Step 1: Install react-native-image-picker

First, install the `react-native-image-picker` library. Open your terminal and navigate to your project directory, then run:

```bash
npm install react-native-image-picker
# or
yarn add react-native-image-picker
```

For iOS, you also need to install the CocoaPods dependencies. Navigate to the iOS directory and run:

```bash
cd ios
pod install
cd ..
```

This installs the necessary native dependencies for iOS.

## Step 2: Configure Permissions

To access the device's camera and photo library, configure the required permissions for each platform.

### Android

Open `android/app/src/main/AndroidManifest.xml` and add the following permissions inside the `<manifest>` tag:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

These permissions allow the app to access the camera and read/write external storage for image handling.

### iOS

Open `ios/camera_media/Info.plist` and add the following keys inside the `<dict>` tag:

```xml
<key>NSCameraUsageDescription</key>
<string>This app needs access to the camera to take photos.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>This app needs access to the photo library to select photos.</string>
```

These descriptions explain to users why the app needs camera and photo library access.

## Step 3: Import the Library

In your React Native component file (e.g., `App.tsx` or a specific screen), import the necessary functions:

```javascript
import { launchImageLibrary, launchCamera } from 'react-native-image-picker';
```

This imports `launchImageLibrary` for gallery access and `launchCamera` for camera access.

## Step 4: Implement Gallery Image Picker

Create a function to handle image selection from the gallery:

```javascript
const openImagePicker = () => {
  const options = {
    mediaType: 'photo',
    includeBase64: false,
    maxHeight: 2000,
    maxWidth: 2000,
  };

  launchImageLibrary(options, response => {
    if (response.didCancel) {
      console.log('User cancelled image picker');
    } else if (response.error) {
      console.log('ImagePicker Error: ', response.error);
    } else {
      const source = { uri: response.uri };
      setSelectedImage(source); // Assuming you have a state variable for the selected image
    }
  });
};
```

**Explanation:**

- `options` object configures the picker: selects photos only, excludes base64 data, limits image size to 2000x2000 pixels.
- `launchImageLibrary` opens the device's photo library.
- The callback handles three cases: cancellation, error, or successful selection.
- On success, it extracts the image URI and updates the component's state.

## Step 5: Implement Camera Image Picker

Create a function to capture images using the camera:

```javascript
const openCamera = () => {
  const options = {
    mediaType: 'photo',
    includeBase64: false,
    maxHeight: 2000,
    maxWidth: 2000,
  };

  launchCamera(options, response => {
    if (response.didCancel) {
      console.log('User cancelled camera');
    } else if (response.error) {
      console.log('Camera Error: ', response.error);
    } else {
      const source = { uri: response.uri };
      setSelectedImage(source); // Assuming you have a state variable for the selected image
    }
  });
};
```

**Explanation:**

- Similar to the gallery picker, but uses `launchCamera` to open the device's camera.
- Same options for media type and size limits.
- Callback handles cancellation, errors, and successful capture, updating the state with the captured image URI.

## Step 6: Trigger the Image Picker

In your component's render method, add buttons to trigger the pickers:

```javascript
import React, { useState } from 'react';
import { View, Button, Image } from 'react-native';

const App = () => {
  const [selectedImage, setSelectedImage] = useState(null);

  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Button title="Pick from Gallery" onPress={openImagePicker} />
      <Button title="Take Photo" onPress={openCamera} />
      {selectedImage && (
        <Image
          source={selectedImage}
          style={{ width: 200, height: 200, marginTop: 20 }}
        />
      )}
    </View>
  );
};

export default App;
```

**Explanation:**

- Uses React hooks (`useState`) to manage the selected image state.
- Two buttons: one for gallery, one for camera.
- Conditionally renders an `Image` component to display the selected/captured image.
- When a button is pressed, it calls the respective picker function.

## Additional Notes

- Always handle permissions properly to avoid app crashes.
- Test on both iOS and Android devices/emulators.
- For more advanced features, refer to the [react-native-image-picker documentation](https://github.com/react-native-image-picker/react-native-image-picker).

This implementation provides a basic image picker functionality. You can extend it with features like multiple selection, video support, or custom UI.

Note

# Creating Debug APK for Sharing

Follow these steps to generate a debug APK in React Native CLI.

## Step 1: Open Terminal

Open terminal inside the project folder.

---

## Step 2: Navigate to Android Folder

```bash
cd android
```

---

## Step 3: Generate Debug APK

### For Windows PowerShell

```bash
./gradlew assembleRelease
```

### For CMD

```bash
gradlew assembleRelease
```

### For macOS/Linux

```bash
./gradlew assembleRelease
```

---

## Step 4: Wait for Build Completion

After successful build, you will see:

```text
BUILD SUCCESSFUL
```

---

## Step 5: Locate APK File

APK file will be generated at:

```text
android/app/build/outputs/apk/release/app-release.apk
```

---

## Step 6: Share APK

You can now share:

```text
app-release.apk
```

with others for testing.

---

## Optional: Clean Build

If any build error occurs, run:

```bash
.\gradlew clean
```

Then rebuild again:

```bash
./gradlew assembleRelease
```
