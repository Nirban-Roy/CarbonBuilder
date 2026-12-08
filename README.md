<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3d2e,100:2e9e6f&height=180&section=header&text=CarbonBuilder&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Embodied%20carbon%20of%20building%20models&descAlignY=58" alt="CarbonBuilder" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**[🚀 Live demo](https://nirban-roy.github.io/CarbonBuilder/)**

</div>

Load a 3D building model, see where its embodied carbon comes from and find better material choices. Everything runs in your browser.

## ✨ Features

| Feature | What it does |
| --- | --- |
| 📂 Model loading | OBJ, glTF, GLB and simple IFC files, or a built-in sample building |
| 🧱 Elements | Type, size and material of every part, editable |
| 🌱 Carbon | Stages A1 to A5 (EN 15978), by material, element type and largest elements |
| ⚖️ Optimisation | Carbon against cost: exact method, NSGA-II and random search |
| 📄 Export | CSV file, or print to PDF |

## 🔄 How it works

```mermaid
flowchart TD
    A(["3D model"]) --> B["Measure each element"]
    B --> C["Volume x density = mass"]
    D[("Material data")] --> C
    C --> E["A1-A3, A4 transport, A5 waste"]
    E --> F[/"Carbon results"/]
    E --> G["Optimise carbon and cost"]
    G --> H[/"Better design"/]

    classDef input fill:#1D4ED8,stroke:#1D4ED8,color:#fff
    classDef process fill:#6D28D9,stroke:#6D28D9,color:#fff
    classDef data fill:#047857,stroke:#047857,color:#fff
    classDef output fill:#B45309,stroke:#B45309,color:#fff
    class A input
    class B,C,E,G process
    class D data
    class F,H output
```

## ▶️ Run it

Open the live demo, or download `index.html` and open it in a web browser.

Name the objects in your model after what they are (wall, slab, floor, roof, column, beam, window, door, ceiling) so they are recognised.

> Material values are representative figures based on the ICE v3.0 database, and the sizes used for alternative materials are early-design assumptions. This is not structural design or certified carbon reporting.

## 🗂️ Directory structure

```text
CarbonBuilder/
├── index.html
└── README.md
```

---

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
