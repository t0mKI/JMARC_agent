# Unreal Engine Version 5.3

# Performance improvements

- Cap frame rate at 60 fps (30 fps produces visual artefacts):
  - Project Settings -> Engine -> General settings -> Use fixed frame rate, Fixed frame rate: 30
  
- Reduce Visual Quality with fine-tuned settings that balance visual quality (with pre-placed  Camera `CineCameraActor1`) and performance:
  - Settings (gearwheel symbol on the editor's top right) -> Scalability
  
    - Engine Scalability Settings:
  
      - View Distance: `Near` (character in focus is close anyway)
      - Rest: `High` (for the highest possible visual quality, which minimizes the uncanny valley but slightly improves performance compared to even higher settings)
  
    - Material Quality Level: `Low` (changing the material quality has no effect of any kind on the visual quality of the scene)
  
      



# Open build scene

- Path: `Top Folder -> Build -> Windows`
- Execute `LLAnimationBasic.exe`

# Clear files if engine broken