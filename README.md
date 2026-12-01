# Artur Fontes

Engenharia de Instrumentação, Automação e Robótica (UFABC)

Trabalho com sistemas em C/C++, computação científica, robótica e sistemas embarcados.

---

## Domains

- Signal processing
- Robotics systems
- Embedded / low-level software
- Scientific computing

---

## Engineering Context

### Harpia Aerodesign (Integração de Projeto (atual)/Propulsão e Desempenho (2025-2026))
- Desenvolvimento de algoritmos para análise de telemetria de motores e voo
- Modelagem de fases de voo baseada em literatura de aerodinâmica
- Processamento de sinais para dados experimentais

### Project Neon (Time de software)
- Pipeline de visão computacional para robótica
- Estimação de estado em sistemas dinâmicos
- Integração de sensores e rastreamento em tempo real

---

## Projects

### NeonVision

Pipeline de visão computacional para robótica móvel.

#### Implementation
- C++ (C++20/23)
- Estrutura modular em pipeline
- Fusão de sensores
- Filtros de Kalman para estimação de estado

#### Notes
- Sistema orientado a processamento em tempo real
- Integração de múltiplas fontes de dados
- Status: Atualmente em repositório privado para refinamento de arquitetura, com lançamento público planejado.
---

### Flight Phase Analyzer

Pipeline de análise de telemetria de voo.

#### Implementation
- Segmentação de fases de voo:
  - subida
  - curva estabilizada
  - descida em curva planada
- Modelos baseados em literatura clássica de aerodinâmica (Anderson, Filippone)
- Processamento de dados experimentais

#### Output
- Classificação de segmentos de voo
- Validação de comportamento dinâmico

---

### Motor Analyzer

Pipeline de análise de sinais de motores.

#### Implementation
- C++23
- Data-Oriented Design (SoA)
- CSV parser sem alocação dinâmica no loop principal
- FFTW3 para análise espectral
- OpenGL 3 + Dear ImGui para visualização
- GPU-based decimation para rendering de grandes séries

#### Constraints
- Sem alocação dinâmica no loop de processamento
- Buffers pré-alocados para execução contínua
- Pipeline orientado a throughput

#### Processing pipeline
1. Ingestão de dados (CSV)
2. Transformação e normalização
3. FFT / análise espectral
4. Renderização

---

## System-Level Interests

### Low-level / Systems
- Memory layout optimization
- Cache-aware programming
- C++ modern (C++20/23)
- Embedded systems
- Rust (systems programming)

### Scientific computing
- Numerical methods
- Linear algebra
- Signal processing (FFT, filtering)

### Robotics
- State estimation (Kalman, Particle Filters)
- Kinematics
- Sensor fusion
<!--
**ArturFontess/ArturFontess** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
