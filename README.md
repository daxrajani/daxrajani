# Hi, I'm Dax Rajani 👋

**Embedded Firmware Engineer** | MEng ECE, Concordia University (2026)  
2+ years professional experience · Open work permit · No sponsorship required · Based in Montreal, QC

---

## Featured Projects

### 🚗 [Zephyr CAN + Modbus Sensor ECU](https://github.com/daxrajani/zephyr-can-modbus-ecu)
Zephyr RTOS sensor ECU that speaks CAN at 500 kbit/s (DBC-defined frames with E2E protection: rolling counter + CRC-8 SAE J1850), UDS diagnostics over ISO-TP (sessions, Read/Write DID, SecurityAccess, DTCs), and Modbus RTU with its own framer, all fronting one mutex-protected data model. Runs on native_sim over SocketCAN vcan0 and as an STM32F4 binary in Renode. 107 automated tests per commit in GitHub Actions (Ztest unit, pytest + python-can integration, Robot Framework on Renode).

### 🔵 [Zephyr BLE Sensor Node](https://github.com/daxrajani/zephyr_ble_app)
BLE 5 peripheral on nRF52840 built with Zephyr RTOS. Custom 128-bit GATT service with temperature, humidity, and configurable sample rate characteristics. Implements LE Secure Connections pairing, per-characteristic CCC notification tracking, NVS-backed settings persistence, Eddystone-URL beacon, and automatic re-advertising on disconnect via deferred work queue.

### ⚙️ [Secure A/B OTA Bootloader](https://github.com/daxrajani/nrf52840-mcuboot-ble-ota)
Production-grade OTA firmware update system on nRF52840 using MCUboot with swap-scratch A/B slots, ECDSA-P256 image signing, and BLE SMP delivery via nRF Connect mobile. Includes automatic rollback on boot failure, static partition pinning, and CI that builds and verifies signed binaries on every push.

### 📶 [BLE RSSI Distance Classifier](https://github.com/daxrajani/ble-rssi-ml-classifier)
On-device ML classifier that buckets a BLE device's distance (near/mid/far) from RSSI on an nRF52840 (Zephyr RTOS), no extra hardware. Trained an INT8-quantized dense NN, verified the hand-rolled on-device inference (no TFLite Micro) against an independent Python reimplementation, and ran a feature/architecture sweep plus a head-to-head comparison against Edge Impulse's AutoML pipeline on the same dataset.

### 🕵️ [BLE Clock-Skew Fingerprinting](https://github.com/daxrajani/ble-clock-skew-fingerprinting)
Passive BLE device re-identification via RF clock-skew analysis on an nRF52840. Tests whether crystal-oscillator timing drift - a side channel outside the Bluetooth spec's threat model - can defeat MAC address randomization's privacy protection. Fits each device's clock fingerprint from its advertising-interval sequence (accounting for BLE's mandatory random dither), then matches vanished/appeared MAC pairs by statistical confidence. Validated against synthetic ground-truth data before running on real captures.

### 🩺 [Health Symptom Analyzer](https://github.com/daxrajani/health-symptom-analyzer)
Symptom-based multi-class disease classification system with a calibrated soft-voting ensemble (KNN, Naive Bayes, Decision Tree, Random Forest, SVM, Logistic Regression, XGBoost), a confidence-based escalation policy, a Streamlit UI, a FastAPI service, and automated tests with CI validation.

---

## Core Skills

**Embedded:** C · ARM Cortex-M · FreeRTOS · Zephyr RTOS · CAN · UDS/ISO-TP · Modbus RTU · BLE 5.x · MCUboot · UART/SPI/I2C · Yocto Linux  
**Tools:** nRF Connect SDK · west · imgtool · J-Link · GDB · Git · GitHub Actions · pytest · python-can · Renode  
**ML/Data:** PyTorch · scikit-learn · Apache Spark · GCP

---

## Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel)](https://portfolio-website-seven-xi-46.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/daxrajani)
