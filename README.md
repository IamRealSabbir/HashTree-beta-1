# HashTree Android App

## How to build the APK

1. Create a new repository on GitHub
2. Upload all these files to it (push to `main` branch)
3. Go to your repo → **Settings** → **Actions** → **General**
4. Under **Workflow permissions** → select **Read and write permissions** → Save
5. Go to **Actions** tab — the build will start automatically
6. Wait ~5 minutes, then click the completed run → download **HashTree-debug.apk** from Artifacts
7. Install the APK on your Android phone

## Notes
- The APK is a debug build, install it by enabling "Install from unknown sources" on your phone
- Every time you push a change to `main`, a new APK is built automatically
