# AssetAndy
This is a new app/plugin built upon the idea of collecting assets to use in content creation. 

AssetAndy keeps one media library across your devices. You collect from a URL, a URI, an API, a screen capture or a
file, and each asset is filed by type (images, GIFs, videos, audio, text, misc). Every storage you connect gets an
`AssetAndy` folder with the same files: this device, a local folder, OneDrive, Google Drive and Azure Blob Storage.
It is planned as a Windows app and an Android app (with a quick-collect bubble), plus Chrome, Edge and Brave
extensions. StreamStudio, Soundboard and ReelForge will read the same library.

It is built on StreamStudio's StorageBuddy app (.NET MAUI Blazor Hybrid) and uses ReelForge's look and Appearance
options. **[PLAN.md](PLAN.md) is the build plan**: the architecture, what is ported from StorageBuddy, the sync model,
and milestones M0–M16 for coding models to work through in order.
