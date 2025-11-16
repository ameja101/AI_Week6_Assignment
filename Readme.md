🧠 Part 1: Theoretical Analysis <a name="part-1"></a>
Q1 — How Edge AI reduces latency & enhances privacy

Edge AI processes data locally on a device (e.g., Raspberry Pi, drones, smartphones) rather than sending it to the cloud.

Latency Reduction

No round-trip communication to remote servers

Faster response times for real-time decisions

Example: autonomous drones detecting obstacles instantly without cloud delay

Privacy Enhancement

Raw data stays on the device

Reduces exposure of sensitive information

Useful in healthcare (patient data), smart homes, and authentication systems

Real-world Example:
A drone using onboard Edge AI can recognize landmines or obstacles in milliseconds without sending video to the cloud.

Q2 — Quantum AI vs Classical AI in Optimization
Classical AI

Uses CPUs/GPUs

Searches solutions sequentially or with heuristics

Good for NP-hard problems but often slow for large search spaces

Quantum AI

Uses qubits and quantum superposition

Explores many possible solutions simultaneously

Uses quantum annealing for optimization problems

Industries that benefit most

Logistics → route optimization (FedEx, UPS)

Finance → portfolio optimization

Energy → power grid optimization

Pharmaceuticals → molecular simulations

Manufacturing → resource scheduling

Quantum AI provides exponential improvements in complex optimization tasks.

⚙️ Part 2: Practical Implementation <a name="part-2"></a>
Task 1 — Edge AI Prototype (TensorFlow Lite)

This task demonstrates the training and deployment of a lightweight image classification model suitable for Edge devices such as Raspberry Pi.

🔧 Tools

TensorFlow / Keras

TensorFlow Lite (TFLite)

Google Colab / Jupyter Notebook

NumPy, Matplotlib

📌 Steps Completed
1. Train Image Classification Model

A small CNN was trained to recognize simulated recyclable items (e.g., plastic, glass, metal).
Model kept lightweight to fit on Edge devices.

2. Convert to TensorFlow Lite
converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()

3. Test TFLite Model

Loaded interpreter

Ran inference on sample images

Verified accuracy comparable to the original model

4. Accuracy Metrics

Training accuracy: ~92–95%

TFLite model preserved accuracy within 1–2% deviation  



