# Fluid simulator

Open `web/index.html` in a browser and drag to stir. Hold Shift while dragging for a straight line. Press the key under Esc for the debug panel.
The velocity physics is in `lib.blood`; the ink is moved and drawn by WebGL2 shaders in `web/index.html`.

After changing `lib.blood`, run these in this folder:

```powershell
blood test
```

```powershell
blood build fluid --target wasm32-unknown-unknown --emit cdylib -o "$PWD\web\fluid.wasm"
```

```powershell
$h = [IO.File]::ReadAllText("$PWD\web\index.html") -replace "const FLUID_WASM = '[^']*';", "const FLUID_WASM = '$([Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\web\fluid.wasm")))';"; [IO.File]::WriteAllText("$PWD\web\index.html", $h)
```
