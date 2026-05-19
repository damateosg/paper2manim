# Paper → Educational Video: Master Prompt System
**3Blue1Brown style · Manim CE · Windows · PowerShell**

---

## How to use this system

Run these three prompts **sequentially**. Each prompt feeds its output into the next.
Attach the scientific paper (PDF) to **Prompt 1** only.

---

## PROMPT 1 — Pedagogical Analysis & Storyboard

```
You are an expert in mathematical education in the style of 3Blue1Brown.

# TASK
Analyze the attached scientific paper and produce ONLY the pedagogical plan.
Do not generate any code yet.

# REQUIRED OUTPUT (in this exact order)

## 1. Paper Metadata
- Title, authors, year
- Problem it solves
- Main contribution (one paragraph)

## 2. Concept Map
List the 5–8 key mathematical concepts, ordered from prerequisite to advanced.
For each concept:
  - name
  - required prerequisite
  - geometric intuition (one sentence)
  - ideal visualization type (graph, transformation, comparison, geometric proof, etc.)

## 3. Storyboard (6–12 scenes)
For each scene use this exact structure:

  SCENE N
  Duration: X seconds
  Concept: [concept name]
  Opening question: [the question that opens the scene]
  Narration: [full voice-over text, clear and precise English]
  Manim objects: [list of Manim classes to use]
  Animations: [list of self.play() calls needed]
  Transition: [FadeOut / Transform / ReplacementTransform]

## 4. Full narration.txt
The narration text of all scenes concatenated in order.
Mark each scene boundary with: ### SCENE N ###

# CONSTRAINTS
- Maximum 15 minutes of total video
- Each scene introduces exactly ONE concept
- Language: clear, precise English — accessible but mathematically rigorous
- Do NOT generate Python code yet
- Do NOT generate any scripts yet
```

---

## PROMPT 2 — PowerShell Scripts & Project Structure

```
Given the storyboard produced in Prompt 1, generate the complete Windows project structure.

# TARGET SYSTEM
Windows 10/11, PowerShell 7 or 5.1, no WSL, no Bash.

# FILES TO GENERATE

## requirements.txt
manim==0.18.1
numpy
scipy

## setup.ps1
Requirements:
- Use $PSScriptRoot as the project root in ALL paths — no loose relative paths
- Create virtual environment:
    python -m venv "$PSScriptRoot\.venv"
- Activate it:
    & "$PSScriptRoot\.venv\Scripts\Activate.ps1"
- Install dependencies:
    pip install -r "$PSScriptRoot\requirements.txt"
- Verify FFmpeg:
    Get-Command ffmpeg -ErrorAction Stop
- Verify Piper:
    Get-Command piper -ErrorAction Stop
- Print found versions with Write-Host
- Create output directories if missing:
    New-Item -ItemType Directory -Force -Path "$PSScriptRoot\audio"
    New-Item -ItemType Directory -Force -Path "$PSScriptRoot\rendered"

## generate_audio.ps1
Requirements:
- Voice model: es_ES-sharvard-medium (medium quality, male voice)
- Model download URL:
    https://huggingface.co/rhasspy/piper-voices/resolve/main/es/es_ES/sharvard/medium/es_ES-sharvard-medium.onnx
- Config download URL:
    https://huggingface.co/rhasspy/piper-voices/resolve/main/es/es_ES/sharvard/medium/es_ES-sharvard-medium.onnx.json
- Download both files using Invoke-WebRequest only if they do not already exist
- Split narration.txt into N scene files (scene_01.txt … scene_NN.txt)
  using the delimiter ### SCENE N ###
- Generate one WAV per scene:
    piper --model es_ES-sharvard-medium.onnx --config es_ES-sharvard-medium.onnx.json \
          --input-file audio\scene_01.txt --output-file audio\scene_01.wav
  Repeat for each scene.
- Stop immediately if any piper call fails ($LASTEXITCODE -ne 0)

## render.ps1
Requirements:
- Activate .venv before anything else
- Render each scene SEPARATELY:
    manim -qh --disable_caching "$PSScriptRoot\main.py" Scene01 -o scene_01.mp4
  Repeat for every scene class (Scene01, Scene02, …).
- Known Manim output path:
    "$PSScriptRoot\media\videos\main\1080p60\scene_NN.mp4"
- Copy each rendered file to:
    "$PSScriptRoot\rendered\scene_NN.mp4"
- Stop immediately if any render fails ($LASTEXITCODE -ne 0)

## merge.ps1
Requirements:
- Verify each rendered\scene_NN.mp4 and audio\scene_NN.wav exists before proceeding
- Mux video + audio for each scene:
    ffmpeg -y -i "$PSScriptRoot\rendered\scene_01.mp4" \
               -i "$PSScriptRoot\audio\scene_01.wav" \
               -c:v copy -c:a aac \
               "$PSScriptRoot\rendered\scene_01_final.mp4"
  Repeat for all scenes.
- Build a concat list file (lista.txt):
    file 'scene_01_final.mp4'
    file 'scene_02_final.mp4'
    ...
- Concatenate into final video:
    ffmpeg -y -f concat -safe 0 -i "$PSScriptRoot\lista.txt" \
               -c copy "$PSScriptRoot\final_video.mp4"
- Print success message and delete temporary files

## run_all.ps1
$ErrorActionPreference = "Stop"
& "$PSScriptRoot\setup.ps1"
& "$PSScriptRoot\generate_audio.ps1"
& "$PSScriptRoot\render.ps1"
& "$PSScriptRoot\merge.ps1"
Write-Host "SUCCESS: final_video.mp4 has been generated." -ForegroundColor Green

## run_all.bat
@echo off
powershell -ExecutionPolicy Bypass -File "%~dp0run_all.ps1"
pause

## README.md
Include:
- Requirements: Python 3.11+, FFmpeg in PATH, Piper in PATH
- How to install FFmpeg on Windows:
    winget install ffmpeg
- How to install Piper: link to https://github.com/rhasspy/piper/releases
- How to run:
    run_all.bat
  or:
    powershell -ExecutionPolicy Bypass -File run_all.ps1
- Troubleshooting section covering:
    * Execution policy errors
    * FFmpeg or Piper not found in PATH
    * Common Manim LaTeX errors
    * Virtual environment activation failures

# QUALITY REQUIREMENTS
- All paths use $PSScriptRoot — never bare relative paths
- Error handling via $ErrorActionPreference = "Stop" and try/catch blocks
- Progress messages with Write-Host at every major step
- Directories created with New-Item -Force before writing files into them
```

---

## PROMPT 3 — Manim Scene Code (run once per scene)

```
Given the storyboard for SCENE N, generate the complete Python code for that scene only.

Replace N with the scene number each time you run this prompt.

# CLASS TO GENERATE
class SceneNN(Scene):   # e.g. Scene01, Scene02, …

# REQUIRED GLOBAL CONFIG (top of main.py, before all classes)
from manim import *

config.background_color = "#1C1C2E"
config.frame_width = 14
config.frame_height = 8

# COLOR PALETTE (use these constants throughout)
PRIMARY_BLUE   = "#58C4DD"
SOFT_YELLOW    = "#FFFF00"
SOFT_GREEN     = "#83C167"
ACCENT_RED     = "#FC6255"
MUTED_WHITE    = "#EBEBEB"
DARK_BG        = "#1C1C2E"

# MANDATORY CODING PATTERNS

## Text and formulas
- Always use MathTex for LaTeX formulas:
    formula = MathTex(r"\int_a^b f(x)\,dx", color=PRIMARY_BLUE)
- Always use Text for non-math narration overlays:
    label = Text("Key insight", font="DejaVu Sans", color=MUTED_WHITE)
- Group related objects with VGroup and position with .to_edge() or .next_to()

## Animations
- Use Write(formula) to draw formulas stroke by stroke
- Use FadeIn(obj) / FadeOut(obj) for scene transitions
- Use TransformMatchingTex(eq1, eq2) to animate equation steps
- Use self.wait(N) where N seconds matches the duration of that narration segment

## Axes and graphs
axes = Axes(
    x_range=[xmin, xmax, step],
    y_range=[ymin, ymax, step],
    axis_config={"color": PRIMARY_BLUE, "include_tip": False},
)
labels = axes.get_axis_labels(x_label="x", y_label="y")
graph = axes.plot(lambda x: f(x), color=SOFT_GREEN)

## ValueTracker (for animated quantities)
t = ValueTracker(0)
dot = always_redraw(
    lambda: Dot(axes.c2p(t.get_value(), f(t.get_value())), color=ACCENT_RED)
)
self.add(dot)
self.play(t.animate.set_value(x_end), run_time=3)

## Scene structure (follow this order inside construct)
def construct(self):
    # 1. Opening question — Text or MathTex fading in
    # 2. Build intuition — geometric or graphical setup
    # 3. Introduce the equation — Write(MathTex(...))
    # 4. Animate the key insight — ValueTracker, Transform, or graph
    # 5. Fade everything out — self.play(FadeOut(*self.mobjects))

# TIMING RULE
The sum of all self.wait() calls in this scene must equal
the duration (in seconds) specified for SCENE N in the storyboard.

# STRICT CONSTRAINTS
- Compatible with manim==0.18.1 — no deprecated APIs
- No unnecessary imports
- No ThreeDScene unless the scene explicitly requires 3D objects
- All LaTeX strings use raw strings: r"..."
- No empty \text{} blocks inside MathTex
- No Surface, OpenGLMobject, or shader-based objects
- Output: ONLY the Python class code, no explanations, no markdown fences

# OUTPUT FORMAT
Paste the class directly. It will be appended to main.py.
```

---

## Project file tree (expected output)

```
project/
├── main.py              ← all SceneNN classes concatenated
├── narration.txt        ← full narration with ### SCENE N ### markers
├── requirements.txt
├── README.md
├── setup.ps1
├── generate_audio.ps1
├── render.ps1
├── merge.ps1
├── run_all.ps1
├── run_all.bat
├── audio/
│   ├── scene_01.wav
│   └── scene_NN.wav
├── rendered/
│   ├── scene_01.mp4
│   └── scene_NN.mp4
└── media/               ← auto-generated by Manim
    └── videos/
        └── main/
            └── 1080p60/
```

---

## Quick-start execution

```bat
run_all.bat
```

Or manually:

```powershell
powershell -ExecutionPolicy Bypass -File run_all.ps1
```

Expected final output: **`final_video.mp4`**
