# 🛰️ Aerial Image Footprint Coverage Calculator

<!-- Repo stats -->

<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/stargazers">
  <img src="https://img.shields.io/github/stars/candemiroguzhan/aerial-image-footprint-coverage" alt="Stars Badge"/>
</a>
<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/network/members">
  <img src="https://img.shields.io/github/forks/candemiroguzhan/aerial-image-footprint-coverage" alt="Forks Badge"/>
</a>
<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/pulls">
  <img src="https://img.shields.io/github/issues-pr/candemiroguzhan/aerial-image-footprint-coverage" alt="Pull Requests Badge"/>
</a>
<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/issues">
  <img src="https://img.shields.io/github/issues/candemiroguzhan/aerial-image-footprint-coverage" alt="Issues Badge"/>
</a>
<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/graphs/contributors">
  <img src="https://img.shields.io/github/contributors/candemiroguzhan/aerial-image-footprint-coverage?color=2b9348" alt="Contributors Badge"/>
</a>

<!-- Tech & License -->

<img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python Badge"/>
<a href="https://github.com/candemiroguzhan/aerial-image-footprint-coverage/blob/main/LICENSE">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License Badge"/>
</a>

---

## 📌 Overview

Calculate **footprint coverage**, **Ground Sample Distance (GSD)**, and **ground boundary extents** for aerial **nadir imagery**.

This tool is designed for **mission planning**, **photogrammetry**, and **geospatial analysis**, providing quick and reliable camera–ground geometry calculations without external dependencies.

---

## ✨ Features

* 📐 Footprint coverage area computation (m²)
* 🧮 Precise GSD (Ground Sample Distance) calculation
* 🗺️ Ground boundary coordinate estimation
* 🧭 Supports:

    * Absolute coordinates (Xo, Yo, Zo)
    * AGL (Above Ground Level) altitude-only mode
* 🖥️ Interactive command-line interface
* ⚡ Lightweight & dependency-free

---

## 🧰 Requirements

* **Python 3.x**
* No third-party libraries required

---

## ▶️ Usage

Run the script directly from the command line:

```bash
python CalcFootprintCoverage.py
```

---

## 🧾 Input Parameters

The calculator accepts the following inputs:

* **Focal Length (mm)** – Camera lens focal length
* **Sensor Width (mm)** – Physical sensor width
* **Image Width (pixels)** – Horizontal image resolution
* **Altitude (m)** – Flight altitude (AGL or absolute)
* **Coordinates (optional)** – Xo, Yo, Zo camera position

---

## 📤 Output

The script computes and displays:

* 📏 Ground coverage area (m²)
* 🔍 GSD (meters / pixel)
* 🧭 Ground footprint boundary coordinates

---

## 📦 Installation

No installation needed. Just verify Python is available:

```bash
python --version
```

---

## 📜 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome.

* Open an **issue** for bugs or feature requests
* Submit a **pull request** for improvements

---

## 👤 Author

**Oğuzhan CANDEMİR**
Geospatial Software Developer

* GitHub: [@candemiroguzhan](https://github.com/candemiroguzhan)

---

## 🆘 Support

For questions, issues, or suggestions, please use the GitHub **Issues** section of this repository.

