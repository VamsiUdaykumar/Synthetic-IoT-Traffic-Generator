# FlowSAGE: Per-Class CTGAN for Synthetic IoT Network Flow Generation

FlowSAGE is a system for generating realistic synthetic IoT network flow datasets using per-class Conditional Tabular Generative Adversarial Networks (CTGANs). The objective is to reproduce network behavior of different IoT device categories without requiring access to physical devices, controlled labs, or packet captures. The project focuses on flow-level behavioral realism, rather than payload-level fidelity, to support research, benchmarking, and data augmentation for network analytics and machine learning models.

---

## 1. Problem Overview

IoT environments contain heterogeneous devices that produce distinct communication patterns. Obtaining real datasets for research is difficult due to:

1. Hardware and deployment costs  
2. Privacy considerations related to raw packets and payloads  
3. Lack of reproducible datasets for benchmarking

The goal is to learn device-specific flow characteristics directly from empirical data and synthesize traffic traces that reflect realistic operational profiles for different device classes such as cameras, sensors, and actuators.

---

## 2. Rationale for Flow-Level Modeling

Network packets and PCAPs contain detailed protocol and payload information that is expensive to store and process. For generative tasks, the protocol semantics embedded in packet streams are not required. Instead, aggregated **flows** offer a more concise representation that preserves:

- Volume characteristics
- Communication directionality
- Payload distributions
- Packet counts
- Application-layer behavior patterns

Flow-level data reduces dimensionality, enables stable GAN training, simplifies normalization, and retains device identity through behavioral features rather than cryptographic identifiers.

---

## 3. Dataset and Features

The original dataset contains 31 flow attributes. After feature selection based on relevance, redundancy, and device-level variance, the model uses 12 core features that describe communication intensity rather than payload specifics:

ipProto, srcPort, dstPort,
srcNumPackets, dstNumPackets,
srcPayloadSize, dstPayloadSize,
srcAvgPayloadSize, dstAvgPayloadSize,
srcMaxPayloadSize, dstMaxPayloadSize,
srcStdDevPayloadSize, dstStdDevPayloadSize


These features generalize across environments and avoid embedding explicit device identifiers such as MAC addresses or IP addresses, thereby preventing memorization or privacy leakage.

---

## 4. System Architecture

The system follows the pipeline below:

1. Load raw IoT flow dataset
2. Select relevant behavioral features
3. Train a separate CTGAN model for each device class
4. Generate flows according to a user-defined deployment scenario
5. Assign IP, timestamps, and device labels
6. Evaluate the generated flows through structural, statistical, and temporal tests

Scenario-level generation enables synthetic network creation tailored to different topologies, durations, and device counts.

---

## 5. Models

Two approaches were implemented:

### Baseline Model
A single CTGAN trained on the complete dataset, ignoring device class.  
This configuration exhibits feature blending and fails to learn heterogeneous device behaviors.

### FlowSAGE (Per-Class CTGAN)
A separate CTGAN trained for each class:

- Camera
- Sensor
- Actuator

This architecture enforces class-specific learning and preserves unique behavioral distributions. Experimental results confirm superior fidelity over the baseline.

---

## 6. Evaluation Metrics

The system evaluates realism using multiple complementary metrics:

| Evaluation Component | Purpose | Interpretation |
|---------------------|---------|---------------|
| Kolmogorov–Smirnov Test | Compares real vs synthetic distributions feature-wise | Indicates marginal distribution similarity |
| Correlation Difference | Compares dependency structure between features | Measures whether relationships among attributes are preserved |
| Random Forest Discriminator | Attempts to classify flows as real or synthetic | High accuracy suggests generator leakage or insufficient variability |
| PCA + Maximum Mean Discrepancy | Embeds flows into lower-dimensional space and measures global distribution similarity | Validates that synthetic flows occupy similar manifold regions |
| Inter-Arrival Time Analysis | Compares temporal behavior | Evaluates realism of timing characteristics |

No single metric is sufficient. Together, these tests characterize behavioral, structural, and temporal fidelity.

---

## 7. Key Results

The following summarizes the comparison between per-class CTGANs and the baseline model:

- Per-class models consistently produce lower KS statistics for cameras and sensors, indicating better preservation of marginal distributions.
- Correlation differences are reduced for per-class models, confirming more accurate reproduction of inter-feature relationships.
- The discriminator accuracy, although high, does not indicate overfitting but reflects the limited dimensionality of flow-level features.
- PCA + MMD evaluations confirm improved global distribution alignment under the per-class model.
- Temporal metrics show that inter-arrival behavior is preserved without memorization of real timestamps.

---

## 8. Usage


Synthetic flows are exported as CSV files and can be consumed by downstream network analytics systems.

---

## 9. Extensibility

Possible extensions include:

- Conditioning models on services, application flows, or directional semantics
- Incorporating protocol-level semantics
- Injecting synthetic anomalies for intrusion detection research
- Scaling to multi-site deployments

---

## 10. Conclusion

FlowSAGE demonstrates that per-class CTGANs are significantly more effective than a single global GAN for modeling heterogeneous IoT network flows. The generated datasets preserve statistical, relational, and temporal characteristics of real traffic while eliminating the need for physical testbeds or privacy-sensitive packet data.

---
