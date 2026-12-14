<h1 align="center">Hi, I'm Om Jindal 👋</h1>
<h3 align="center">Computer Vision & Edge AI Engineer: object detection, tracking and C++ / TensorRT on NVIDIA Jetson</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/om-jindal/"><img src="https://img.shields.io/badge/LinkedIn-om--jindal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:omjindal06@gmail.com"><img src="https://img.shields.io/badge/Email-omjindal06%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="assets/Om_Jindal_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-2E2E2E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Resume"></a>
  <a href="https://leetcode.com/Musafirr/"><img src="https://img.shields.io/badge/LeetCode-Musafirr-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>
</p>

---

## 🙋 About me

- 🔭 I'm currently working on **defence EO/IR target detection** at Egurukul App Solutions: offline C/C++ modules on Jetson for detection, IR segmentation, visible-to-IR image matching and low-bitrate video compression.
- 🏗️ Before that I ran **22-class detection across 55 construction sites, 24/7**, at On Time Lapse (Australia).
- 🚦 And before that I built a **multi-camera traffic analytics platform** with Mohali Traffic Police at Plaksha University.
- 📡 On the side: [**Tarang**](https://github.com/kingmask420/Tarang), sensing people and rooms from radio waves only (WiFi CSI, passive LTE, mmWave).
- 🤝 I'm looking to collaborate on **edge AI, small-target detection and multi-camera tracking**.
- 💬 Ask me about **RT-DETR / RF-DETR, TensorRT deployment, SAHI, and evaluating detectors on Pd and false alarms**.
- ⚡ Fun fact: one of my side projects is a joke search engine built on BERT embeddings.

---

## 🎥 Project demos

Output from a private retail and transit analytics project. The overlays are the system's own output. Faces are blurred.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/retail-storefront-conversion.gif" alt="Storefront conversion analytics" width="100%"><br>
      <b>Storefront conversion</b> · <a href="assets/videos/retail-storefront-conversion.mp4">watch MP4</a><br>
      Separates people who walk past from those who show interest and those who enter, and reports conversion live with a top-down floor map.
    </td>
    <td width="50%" valign="top">
      <img src="assets/retail-shelf-interest.gif" alt="Shelf interest analytics" width="100%"><br>
      <b>Shelf interest</b> · <a href="assets/videos/retail-shelf-interest.mp4">watch MP4</a><br>
      Per-shelf zones with engagement events and dwell time, shelves ranked by interest, plus counter visits and staff-customer interaction.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/transit-footfall.gif" alt="Transit station footfall counting" width="100%"><br>
      <b>Transit footfall</b> · <a href="assets/videos/transit-footfall.mp4">watch MP4</a><br>
      Persistent IDs for every person, entry and exit counting at a gate line, direction and speed per person, and a bird's-eye map, in a crowded station.
    </td>
  </tr>
</table>

The same project has a **VLM + RAG assistant** that answers an owner's questions from detection logs and keyframes in a Redis vector store. Demo on request.

---

## 📊 Measured results

| What | Result | Context |
|---|---|---|
| Probability of detection (Pd) after a backbone change | **70% → 78%** | RT-DETRv2, ResNet-18 → ResNet-50, held-out test set, 0.9 confidence |
| Detection accuracy, same model | **mAP@50 0.90–0.93** | Per class: ships, tanks, aircraft |
| Small-target IR neck from a recent paper | **+1.4 AP** | Over 3 seeds; 2x slower in TensorRT, so the baseline stayed deployed |
| Custom C++ wavelet video codec | **2 Mbps** | Visible and 14-bit thermal video on Jetson Orin Nano, offline tests |
| Construction-monitoring platform | **55 sites, 24/7** | Multi-camera, 22 classes, automated daily site reports |
| Multi-camera fusion | **4 cameras → 1 scene** | ID-consistent traffic scene, Zhang calibration + LoFTR |
| Human activity recognition | **89%** | ConvLSTM, 4-class subset of UCF50 |

---

## 🏗️ How my systems fit together

![CVAT → training → ONNX/TensorRT → C++ edge inference and tracking → Kafka → FastAPI → React dashboard](assets/cv-pipeline.png)

---

## 💼 Experience

**Computer Vision & Edge AI Engineer / Consultant** · Egurukul App Solutions, Hyderabad · *Oct 2026 – present (contract, remote)*
Defence EO/IR work: RT-DETRv2 detectors evaluated on Pd, average overlap and false alarms; small-target IR detector experiments; a C++ wavelet codec; visible-to-IR matching.

**AI / ML Engineer** · On Time Lapse, Australia · *Aug 2025 – Sep 2026 (remote)*
Construction-monitoring platform across 55 sites: RF-DETR / YOLO detection of workers, PPE and machinery on 24 MP images, and daily site reports.

**Project Engineer** · Plaksha University, Dixon IoT Lab, Mohali · *Jan 2024 – Jul 2025*
Traffic analytics with Mohali Traffic Police: tracking, ANPR re-ID, speed estimation, 4-camera fusion, deployed on Jetson and Raspberry Pi.

---

## 🛠️ Tech stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</p>

**Computer vision & deep learning**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white" alt="YOLO">
  <img src="https://img.shields.io/badge/RT--DETR%20%2F%20RF--DETR-4B5563?style=flat-square" alt="RT-DETR / RF-DETR">
  <img src="https://img.shields.io/badge/SAM-4B5563?style=flat-square&logo=meta&logoColor=white" alt="SAM">
  <img src="https://img.shields.io/badge/CVAT-4B5563?style=flat-square" alt="CVAT">
</p>

**Edge deployment**
<p>
  <img src="https://img.shields.io/badge/NVIDIA%20Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA Jetson">
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/GStreamer-FF3131?style=flat-square&logo=gstreamer&logoColor=white" alt="GStreamer">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

**Backend & data**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

---

## 📂 Featured repositories

<p>
  <a href="https://github.com/kingmask420/Tarang"><img src="https://github-readme-stats.vercel.app/api/pin/?username=kingmask420&repo=Tarang&hide_border=true" alt="Tarang"></a>
  <a href="https://github.com/kingmask420/actiondetection"><img src="https://github-readme-stats.vercel.app/api/pin/?username=kingmask420&repo=actiondetection&hide_border=true" alt="actiondetection"></a>
  <a href="https://github.com/kingmask420/Fall-Activity-Detection-Using-IMU-Sensors-"><img src="https://github-readme-stats.vercel.app/api/pin/?username=kingmask420&repo=Fall-Activity-Detection-Using-IMU-Sensors-&hide_border=true" alt="Fall activity detection"></a>
  <a href="https://github.com/kingmask420/newjoke"><img src="https://github-readme-stats.vercel.app/api/pin/?username=kingmask420&repo=newjoke&hide_border=true" alt="Semantic joke search"></a>
</p>

---

## 📈 GitHub stats

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=kingmask420&show_icons=true&count_private=true&hide_border=true" alt="GitHub stats" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kingmask420&layout=compact&hide_border=true" alt="Top languages" height="165">
</p>

---

<p align="center">Open to computer vision and edge AI roles. Happy to walk through any of the demos above.</p>
