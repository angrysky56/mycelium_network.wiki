mycelium_network on  main [?] via 🐍 v3.12.9 (venv) 
❯  python examples/enhanced_demo.py

Enhanced Mycelium Network Demo
==============================

============================================================
                   Rich Environment Demo                    
============================================================
Created environment: Demo Environment
Dimensions: 3
Layers: 4

Terrain Layers:
  1. Deep Soil (0.0-0.3)
     Conductivity: 0.5, Density: 1.5
  2. Topsoil (0.3-0.6)
     Conductivity: 0.8, Density: 1.0
  3. Surface (0.6-0.7)
     Conductivity: 1.0, Density: 0.8
  4. Air (0.7-1.0)
     Conductivity: 0.3, Density: 0.1

Adding resources:
  Added CARBON cluster at (0.5, 0.5, 0.6), amount: 2.0
  Added WATER cluster at (0.3, 0.3, 0.65), amount: 1.5
  Added NITROGEN cluster at (0.7, 0.7, 0.6), amount: 1.0
  Added SUGAR cluster at (0.2, 0.8, 0.6), amount: 0.8
  Added MINERAL cluster at (0.8, 0.2, 0.5), amount: 0.7

Total resources:
  CARBON: 0.91
  NITROGEN: 0.17
  WATER: 0.10
  SUGAR: 0.30
  MINERAL: 0.17

Initial environmental factors:
  Temperature: 0.50
  Moisture: 0.50
  Light level: 0.50
  pH: 7.0

Adding organisms:
  Added 3 organisms

Creating seasonal cycle (accelerated time):
  Season cycle created with 24.0 time units per year

Running environment simulation for 12 steps:

Step 1 - Time: 2.0, Season: Spring
  Temperature: 0.50
  Moisture: 0.50
  Light level: 0.30
  Carbon: 0.85, Water: 0.08, Sugar: 0.25
  Live organisms: 3

Step 4 - Time: 8.0, Season: Summer
  Temperature: 0.50
  Moisture: 0.50
  Light level: 0.73
  Carbon: 0.80, Water: 0.11, Sugar: 0.23
  Live organisms: 3

Step 7 - Time: 14.0, Season: Fall
  Temperature: 0.50
  Moisture: 0.50
  Light level: 1.00
  Carbon: 0.76, Water: 0.10, Sugar: 0.22
  Live organisms: 3

Step 10 - Time: 20.0, Season: Winter
  Temperature: 0.27
  Moisture: 0.36
  Light level: 0.80
  Carbon: 0.71, Water: 0.14, Sugar: 0.20
  Live organisms: 3

Step 12 - Time: 24.0, Season: Spring
  Temperature: 0.22
  Moisture: 0.29
  Light level: 0.40
  Carbon: 0.68, Water: 0.16, Sugar: 0.20
  Live organisms: 3

Final environment state snapshot:
  Time: 24.0
  Global factors: temperature: 0.22, moisture: 0.29, light_level: 0.40, season: 0.00, wind: 0.00, ph: 7.00, oxygen: 0.50
  Resources: total: 1.24, carbon: 0.68, water: 0.16, nitrogen: 0.09, sugar: 0.20
  Organisms: 3 total
    plant: 2
    herbivore: 1

============================================================
                   Adaptive Network Demo                    
============================================================
Created adaptive network:
  Total nodes: 13
  Input nodes: 2
  Output nodes: 1
  Regular nodes: 7

Specialized nodes: 3 total
  storage: 3

Initial adaptation state:
  Temperature adaptation: 0.500
  Moisture adaptation: 0.500
  Drought resistance: 0.300

Running network with changing environment:

Step 1:
  Environment: Temp=0.80, Moisture=0.20
  Adaptation: Temp=0.501, Moisture=0.500
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 2:
  Environment: Temp=0.80, Moisture=0.20
  Adaptation: Temp=0.501, Moisture=0.500
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 3:
  Environment: Temp=0.80, Moisture=0.20
  Adaptation: Temp=0.502, Moisture=0.500
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 4:
  Environment: Temp=0.80, Moisture=0.20
  Adaptation: Temp=0.503, Moisture=0.500
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 5:
  Environment: Temp=0.30, Moisture=0.80
  Adaptation: Temp=0.502, Moisture=0.501
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 6:
  Environment: Temp=0.30, Moisture=0.80
  Adaptation: Temp=0.502, Moisture=0.501
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 7:
  Environment: Temp=0.30, Moisture=0.80
  Adaptation: Temp=0.501, Moisture=0.502
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Step 8:
  Environment: Temp=0.30, Moisture=0.80
  Adaptation: Temp=0.501, Moisture=0.503
  Nodes: 13 total, 3 specialized
  Output for [0.7, 0.3]: 0.5000

Adaptation results:
  Initial temperature adaptation: 0.500
  Final temperature adaptation: 0.501
  Initial moisture adaptation: 0.500
  Final moisture adaptation: 0.503

Node specialization changes:
  Initial specialized nodes: 3
  Final specialized nodes: 3 (+0)
  storage: 3

============================================================
                       Demo Completed                       
============================================================

Successfully demonstrated the enhanced environment and adaptive network!
Key features demonstrated:
- Multi-layered terrain in 3D environments
- Multiple resource types with interactions
- Seasonal cycles and environmental dynamics
- Organism simulation and ecosystem effects
- Network adaptation to environmental conditions
- Node specialization based on environmental factors
- Resource distribution influencing growth patterns

For more information, see ENHANCED_ENVIRONMENT_SETUP.md