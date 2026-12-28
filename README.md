# Aniket Thakur

Engineering I Co-op · McMaster University · Class of 2030 · IEEE McMaster

I build robots and write firmware. My first competition robots followed maze walls and detected the edge of a sumo ring. These days I’m interested in what happens when a microcontroller receives data faster than its software can handle it.

[Portfolio](https://aniketthakur.vercel.app) · [LinkedIn](https://www.linkedin.com/in/aniket-thakur-551475370/) · [Email](mailto:aniketthakur20008@gmail.com)

## Embedded systems and robotics

- **[STM32 custom firmware](https://aniketthakur.vercel.app/projects/stm32-firmware)** — I wrote register-level C for a NUCLEO-F446RE and a Python validation client. Two of three 10,000-command runs passed all 90,000 line checks. In the failed run, the receive queue dropped bytes even though the UART reported no overrun. [Firmware](https://github.com/AniketT0008/STM32-Custom-Firmware/blob/main/Firmware-Validation/main.c) · [Test client](https://github.com/AniketT0008/STM32-Custom-Firmware/blob/main/Firmware-Validation/validate_burst.py) · [Bench report](https://github.com/AniketT0008/STM32-Custom-Firmware/blob/main/Firmware-Validation/VALIDATION.md)
- **[Gesture-controlled robot](https://github.com/AniketT0008/gesture-controlled-robot)** — I designed the architecture, built and wired the robot and troubleshot the hardware. AI generated the software. [Watch the demonstrations](https://aniketthakur.vercel.app/projects/gesture-controlled-robot).
- **[Maze](https://github.com/AniketT0008/maze-solving-robot) and [sumo](https://github.com/AniketT0008/sumo-robot)** — I independently built and programmed both school robots. They placed first and second respectively in 2024.
- **[Balancing robot](https://github.com/AniketT0008/pid-self-balancing-robot)** — I built and debugged the hardware with an ESP32, MPU-6050 and L298N. The firmware was AI-generated. Reliable balance remains an open problem.

## Team hackathons

I worked on these prototypes with teammates using AI-generated code.

- **[ProjectForge AI](https://github.com/AniketT0008/portfolio-builder)** — hackathon-built full-stack app that turns project files into résumé bullets, interview stories, and technical docs. [Live app](https://portfolio-builder-fawn.vercel.app)
- **[Aurora AI](https://github.com/AniketT0008/Aurora-AI)** — hackathon-built multi-agent decision-support prototype using FastAPI.
- **[QueueMerger](https://github.com/AniketT0008/QueueMerger)** — groups repeated office-hour questions into root-cause clusters. [Demo](https://anikett0008.github.io/QueueMerger/)
- **[Synapse](https://github.com/AniketT0008/adaptive-study-engine)** — CUTC Transform Hackathon 2026 submission using SM-2 spaced repetition. [Live app](https://AniketT0008.github.io/adaptive-study-engine/)

## Other work

- [Pathfinding comparison](https://github.com/AniketT0008/Visual-Comparison-between-path-finding-algorithms) — six search variants running on the same maze.

## Toolkit

- **Embedded:** STM32, ESP32, Arduino, embedded C, UART and I²C
- **Vision:** Python, OpenCV, MediaPipe and scikit-learn
- **Design:** Autodesk Inventor and Fusion 360

I’m learning PCB layout in Altium Designer and studying how PID gains affect motor response.
