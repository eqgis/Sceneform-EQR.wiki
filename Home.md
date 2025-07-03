
# 🚀 Getting Started

Welcome to **Sceneform-EQR**, a native Android 3D rendering toolkit extended from Google's Sceneform SDK. This guide helps you understand the project structure and run the sample application quickly.


## 📁 Directory Structure

The project is organized as follows:


```
├─Eq-Renderer
│  └─Android
│      └─eq-renderer      # Rendering library based on Filament
└─SampleProj
└─app                 # Sample application project
```



- **Eq-Renderer/Android/eq-renderer**: Core rendering engine, extended from Sceneform, based on Filament.
- **SampleProj/app**: A ready-to-run example app demonstrating AR/VR usage.

---

## ▶️ Run the Sample

Follow these steps to launch the demo application:

1. Open **Android Studio**
2. Go to **File > Open**, select the `SampleProj` directory, and click **OK**
3. Let Gradle sync finish
4. Click **Run 'app'** to build and launch the `app` module

📱 *Ensure that your device supports ARCore/AREngine if you are testing AR-related features.*

---

## 📘 API Documentation

> **Sceneform-EQR** extends Google Sceneform and remains mostly compatible with its API conventions.

You can refer to the following official documentation to better understand usage patterns:

- Sceneform 1.16 GitHub Archive:  
  🔗 [https://github.com/google-ar/sceneform-android-sdk](https://github.com/google-ar/sceneform-android-sdk)
  
- Sceneform 1.15 Developer Guide (中文):  
  🔗 [https://developers.google.cn/sceneform/develop/getting-started?hl=zh-cn](https://developers.google.cn/sceneform/develop/getting-started?hl=zh-cn)

📌 **Note:**
- Sceneform 1.15 and earlier used `.sfa` and `.sfb` formats.
- From version **1.16** onwards, Sceneform uses **GLTF 2.0** via `gltfio`.
- Rendering is handled by [Filament](https://github.com/google/filament), which Sceneform builds upon.

---

## ✅ Next Steps

- Explore the [Project Structure](./Project-Structure)
- Learn how to [Add Custom Scenes](./Adding-New-Scene)
- Read [Integration Guides](./Integration-AREngine)
- Visit the [Discussions](../discussions) tab for community support

Let's build immersive AR/VR experiences together! 💪
```


