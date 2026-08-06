# Shu Browser

Privacy focused browser based on patched CEF 139.  
Windows 10/11 x64 only · C# 7.3 · .NET Framework 4.8

---

### Anti‑fingerprinting
- Canvas, WebGL, screen resolution etc. – all randomised per session.
- WebGL vendor/renderer are spoofed with plausible fake values.
- Noice injection in some things.
- Client Hints are completely stripped from every request.

### Zero persistence
- I do not collect, share, or sell your data to anyone.
- On browser close: everything is deleted – history, sessions, cache, cookies, etc.
- Files are overwritten with zeros before deletion – unrecoverable.
- Each data folder uses a random ID; if a crash leaves orphaned folders, they are ignored and cleaned up on the next successful shutdown.

### Downloads
- Custom download handler with **resume support** – you can pause and resume downloads even after restarting the browser days later.
- the fastest built‑in downloader among all browsers.
- If the internet connection is lost, downloader keeps trying to resume the download every 5 seconds.
- Shu download handler is quite well optimized - low CPU usage and nearly zero RAM.
- Notice : it doesnt work with every website

### Network & security
- WebRTC is fully disabled – no IP leaks, no media device enumeration.
- Blocks requests to private/local IPs.
- Pop‑ups open in new tabs, not in separate windows.
- Partitioned networking for site isolation.
- and more.

### Disabled services
- Autofill, spellcheck, translator, password manager, "safe browsing" etc.
- All Google services (sync, analytics, etc.).
- Telemetry and usage reporting.

### Anti‑debugging
- Prevents websites from detecting DevTools.
- Filters console spam from third‑party scripts.

### UI
- Minimalistic Dark Style WinForms.

### Additional info
- Cloudflare passes, YouTube works
- uBlock Origin and idontcareaboutcookies pre-"installed"
- To install extensions, place them unpacked (containing manifest.json) in extensions folder
- If a website doesn't work because it falsely wants a newer version of Chrome, you can change the spoofed version in the config file.
- By default, Shu blocks websites from intercepting right-click. If you want to display whatever offered by a website when you right-click, check this option in the settings.
- Startpage is default search and u cant change it.
- If u want to check some things from chromium use `shu://`
- I tried my best to keep RAM and CPU usage as low as possible.

### Downsides 

- No updates are planned. There's a chance I'll release some updates, but I dont promise it.
- Some websites may not work correctly or not work at all.

### & fucking more

- Do you think I'd remember and have time to write every little thing i did here?

### Disclaimer

This browser is provided "as‑is". You use it at your own risk.
Source code of the Shu browser remains my intellectual property, and I have no intention of sharing it, whether you like it or not. If you don't like it, don't give me a hard time and don't use it.