# karan9615.github.io

My portfolio: [karan9615.github.io](https://karan9615.github.io/)

An interactive 3D page where each demo controls the landscape behind it. Switch between a recruiter view and an engineer view, or link straight to the second one with [#engineer](https://karan9615.github.io/#engineer).

## How it works

- One `index.html`, with no framework and no build step
- The landscape is a single instanced WebGL2 draw call. Column heights are computed in the vertex shader, and scrolling moves the camera between scenes
- It lowers its resolution on slow devices, respects reduced motion, and still reads well without WebGL

## Run it locally

```
python3 -m http.server
```

Then open http://localhost:8000.
