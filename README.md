<picture>
  <source media="(max-width: 640px)" srcset="assets/hero/capabilities-mobile.jpg">
  <img src="assets/hero/capabilities.jpg" width="100%" alt="Yasmin Walid Abou El-Saad, AI and Robotics Engineer. Perceive, computer vision and edge AI: traffic signs detected in a road scene. Decide, machine learning and intelligent systems: a robot arm over a chessboard, with two pieces marked as options and one marked as chosen. Act, autonomous robotics and real-world systems: a robot arm about to pick up a blue cube.">
</picture>

<sub>Three areas I work in, not one system. Perceive is real output from <a href="https://github.com/Ysm-wld/traffic-sign-detection">traffic-sign-detection</a>, one hit and one miss. Decide and Act are illustrative photos with my markings: chess robot by <a href="https://www.pexels.com/photo/robot-picking-a-chess-piece-8438957/">Pavel Danilyuk</a>, Dobot arm by <a href="https://commons.wikimedia.org/wiki/File:Dobot-_A_Robot_arm.png">DangerAlpha</a> (CC0).</sub>

I build perception and decision systems, then measure where they break. My work runs from detectors and retrieval pipelines to a sensor glove and simulated drone swarms, and most of it starts with the same question: does this still work when the input is noisy, the hardware is small, or the answer isn't there?

- **First place, RoboCup@Home Egypt 2025**, with a home service robot built on ROS
- **Co-author, [Benchmarking YOLOv8–YOLOv12 on Single-Board Computers](https://www.mdpi.com/2504-4990/8/7/204)**, MDPI *Machine Learning and Knowledge Extraction*, 2026

[Email](mailto:yasmin.wld4@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/yasmin-walid) &nbsp;·&nbsp; [ORCID](https://orcid.org/0009-0003-9369-8515) &nbsp;·&nbsp; Alexandria, Egypt

## Selected work

<a href="https://github.com/Ysm-wld/swarmscout"><img src="assets/work/cover-swarmscout.png" width="100%" alt="swarmscout: when every drone reacts to a sighting, one is on the target 60 percent of the time; when only nearby drones react, 89 percent"></a>

**[swarmscout](https://github.com/Ysm-wld/swarmscout)** asks when a drone swarm should share what it sees. Broadcasting every sighting makes the swarm crowd onto old information. Six methods, 100 paired seeds, corrected significance tests, 104 tests.<br>
<sub>Multi-agent simulation · particle swarm control · genetic tuning · Python</sub>

<br>

<a href="https://github.com/Ysm-wld/IntelliGlove"><img src="assets/work/cover-intelliglove.jpg" width="100%" alt="IntelliGlove: the first glove prototype beside the mobile app in demo mode"></a>

**[IntelliGlove](https://github.com/Ysm-wld/IntelliGlove)** is a seven-person graduation project: a wearable for Arabic Sign Language letters, with the backend, mobile app and dashboard around it. The platform runs; connecting the live glove and the trained model is the remaining step, and the README says exactly what is missing.<br>
<sub>ESP32 · flex sensors and IMU · Extra Trees · FastAPI · Flutter · PostgreSQL</sub>

<br>

<a href="https://github.com/Ysm-wld/multimodal-rag-assistant"><img src="assets/work/cover-rag.png" width="100%" alt="RAG assistant: 28 percent correct without documents, 78 percent with the original retrieval, 90 percent with tuned retrieval"></a>

**[multimodal-rag-assistant](https://github.com/Ysm-wld/multimodal-rag-assistant)** answers from your own PDFs, audio and papers, and cites the page. It runs on Gemini or fully offline. The settings come from a 16-way ablation, and its weak spot, refusing unanswerable questions, is reported too.<br>
<sub>FAISS · cross-encoder reranking · llama.cpp · LangChain · Streamlit</sub>

<br>

<a href="https://github.com/Ysm-wld/traffic-sign-detection"><img src="assets/work/cover-traffic.jpg" width="100%" alt="Traffic-sign detection: average precision from 0 to 0.42 on a real road scene with one sign found and one missed"></a>

**[traffic-sign-detection](https://github.com/Ysm-wld/traffic-sign-detection)** starts from a detector that found 0 of 852 signs. I traced the failure to three bugs, fixed them, then measured each stage to show that region proposals, not the classifier, set the limit.<br>
<sub>OpenCV · PyTorch · hard-negative mining · GTSDB and GTSRB</sub>

### Also worth opening

| Project | Why |
|---|---|
| [mcqgen](https://github.com/Ysm-wld/mcqgen) | Turns lecture notes into quizzes on a laptop CPU. Each fix is measured against a frozen baseline, and a second model checks the first. |
| [NileOpt](https://github.com/Ysm-wld/NileOpt) | Turbine scheduling for the Aswan High Dam under a fixed water release. Built for AI Empower Egypt 2026. |
| [pedestrian-classifier](https://github.com/Ysm-wld/pedestrian-classifier-transfer-learning) | Real people against statues and mannequins. A model 6.6× smaller comes statistically level with VGG16. |

## Research

<a href="https://github.com/Ysm-wld/YOLO-Edge-Device-Benchmarks"><img src="assets/work/cover-edge.png" width="100%" alt="Frames per second for YOLOv8 to v12 on Raspberry Pi 5, Jetson Nano and Jetson Orin Nano"></a>

**[Benchmarking YOLOv8–YOLOv12 for Real-Time Object Detection on Single-Board Computers](https://www.mdpi.com/2504-4990/8/7/204)** · peer-reviewed, 2026 · [code and results](https://github.com/Ysm-wld/YOLO-Edge-Device-Benchmarks)<br>
My part: literature review, data interpretation, visualization, review and editing.

In progress: a multimodal wearable dataset for Arabic Sign Language, extending IntelliGlove.

## What I work with

| | | Where you can see it |
|---|---|---|
| **Perceive** | PyTorch, TensorFlow/Keras, OpenCV, YOLO | [detection](https://github.com/Ysm-wld/traffic-sign-detection), [classification](https://github.com/Ysm-wld/pedestrian-classifier-transfer-learning), [edge benchmarks](https://github.com/Ysm-wld/YOLO-Edge-Device-Benchmarks) |
| **Decide** | Transformers, FAISS, llama.cpp, scikit-learn, evolutionary optimization | [RAG](https://github.com/Ysm-wld/multimodal-rag-assistant), [quiz generation](https://github.com/Ysm-wld/mcqgen), [swarm control](https://github.com/Ysm-wld/swarmscout) |
| **Act** | ROS, SLAM, navigation, ESP32, Arduino | [glove hardware](https://github.com/Ysm-wld/IntelliGlove); the RoboCup robot code is not public |
| **Build** | Python, C/C++, Linux, Git, pytest, GitHub Actions | every project above with a CI badge |
