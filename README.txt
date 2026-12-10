Introduction to Web Development, Michael Leon - Project 5: Multi-User GLB Model Viewer
================================================
DEMO
  - Host: pick a model in "Add a Model" and click Load Model
    (or use the file picker to upload a new .glb).
    Every spectator loads its own copy of the model automatically.
  - Host: pick a model in the dropdown and use the move buttons.
    The model moves in every window.
  - Everyone: rotate / zoom / pan your own camera. Other windows are not affected.
  - Close the Host window: the next spectator is promoted to Host.
  - Class models are in public/models: rover, Owl2026, windmill_stylized,
    kayaCahrAnim, HumanFigure, CommercialRefrigerator, human_cell.

FILES
  server.js            Node.js server (Express + HTTP + WebSocket), owns the shared scene state
  package.json         Project info and the libraries it needs
  public/index.html        Page layout and BabylonJS script tags (from Prof R's BabylonJS_glb.html)
  public/BabylonJS_glb.css Page styling 
  public/BabylonJS_glb.js  Prof R's loader + WebSocket messages, shared scene, host controls
  public/models/       Uploaded .glb files are saved here

Link: https://leon-project5.onrender.com
