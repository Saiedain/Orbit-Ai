# Orbit AI — Android build project

This project builds a debug APK using GitHub Actions. You can do the process from an Android phone browser; no laptop is required.

## Build the APK from your phone
1. Download and extract this ZIP using your phone's Files app.
2. Sign in or create a free GitHub account at https://github.com.
3. In GitHub, create a new **public** repository named `orbit-ai` (public repositories can use GitHub-hosted Actions on the free plan subject to GitHub's current usage rules).
4. Upload the extracted project files and folders to the repository. Make sure `.github/workflows/android.yml` is included. GitHub's web upload may require selecting files; if uploading folders is awkward, use GitHub's web editor to create the files or GitHub mobile browser's desktop view.
5. Open the repository's **Actions** tab. Select **Build Orbit AI APK** and tap **Run workflow** (or wait for the push workflow).
6. When the workflow finishes, open its run, scroll to **Artifacts**, and download `OrbitAI-debug-apk`.
7. Extract the artifact ZIP and tap `app-debug.apk` to install. Android may ask permission to install unknown apps for the browser/files app.

## Important
- This is a debug APK, not a Play Store release APK.
- The app uses a Gemini API key entered in its Settings. A free API key can be requested at https://aistudio.google.com/app/apikey.
- Free-tier limits and model availability are controlled by Google and can change. The app itself does not add a message counter.
- The API key is stored in browser local storage inside the app. Do not share your APK installation with others if it contains your key.
- The current build is a first version: local chat history, image input and text AI chat. It is not an OpenAI/ChatGPT clone in backend capability and does not include every GPT feature.
