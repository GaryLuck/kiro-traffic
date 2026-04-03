# Traffic Simulator - Cellular Automata

## Original Problem Statement
Traffic Simulator using cellular automata with rules:
1. Acceleration: if v < vmax and distance > v+1, then v=v+1
2. Slowing down: if distance j < v, then v=j-1
3. Randomization: 10% probability to decrease v by 1
4. Car motion: advance v sites

## User Personas
- Students learning traffic simulation
- Researchers studying cellular automata
- Enthusiasts interested in traffic dynamics

## Core Requirements
- Single HTML file with HTML, CSS, JavaScript
- Single lane road with rectangle cars
- Gray background, soft colored cars
- Start/Pause/Reset buttons
- Speed slider control
- Left click to add car
- Right click to decrease vmax
- Shift+Right click to increase vmax
- Traffic jam in middle on initialization
- Statistics panel

## Implementation Details to be completed
- [ ] Single HTML file: /app/frontend/public/traffic-simulator.html
- [ ] Cellular automata rules (all 4 rules)
- [ ] Start/Pause/Reset controls
- [ ] Speed slider (50ms - 1000ms)
- [ ] Click interactions for adding cars and modifying vmax
- [ ] Statistics panel: Total Cars, Avg Velocity, Max Velocity, Jammed Cars, Ticks, Flow Rate
- [ ] Traffic jam initialization in middle
- [ ] Soft pastel car colors
- [ ] Gray background theme

