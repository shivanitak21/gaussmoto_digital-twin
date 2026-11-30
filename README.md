# Gauss Moto Diagnostic Twin v8
Run `npm install` then `npm start`; open http://localhost:8000.
Flight-deck inspired touch HMI. Clean viewport, selection-only reticles, separate camera toolbar, diagnostic inspector, simulated fault scenarios and evidence export. Unsupported closure and lighting controls hidden after loading. Model unchanged. Internal zones are proxy geometry, not verified ECU locations. All diagnostic, firmware and calibration operations are simulations; no physical vehicle connection. Browser/WebGL acceptance and model redistribution rights remain to be verified.
to run:
py -3 -m http.server 8000 --bind 127.0.0.1

## Workspace controls
Use Systems and Inspector to independently collapse panels. Focus view selects the vehicle, either sidebar, or individual engineering tools. Restore layout resets both panels. Escape returns to full workspace. Sidebar preferences persist locally. Full screen uses browser support.
