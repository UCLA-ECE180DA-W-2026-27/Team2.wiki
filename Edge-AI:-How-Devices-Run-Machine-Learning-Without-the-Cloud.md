
# Edge AI: Optimizing Machine Learning for Resource-Constrained Devices

## Introduction

Artificial intelligence (AI) is increasingly used in smartphones, cameras, wearable devices, and industrial sensors. Many AI applications traditionally send data to remote cloud servers for processing. Although cloud computing provides substantial processing power, it can also introduce network delay, require an internet connection, and transmit information that users may prefer to keep local.

**Edge AI** runs machine learning (ML) models on or near the devices that collect the data. This can reduce communication delay and allow a device to make predictions when its internet connection is unavailable. However, edge devices often have limited random-access memory (RAM), storage, processing power, and battery capacity. A model that works well on a desktop computer may be too large or slow for a microcontroller or wearable device.

This article focuses on the engineering methods that make on-device inference practical. It explains the train-optimize-deploy workflow, examines quantization, pruning, and knowledge distillation, and uses published MobileNet measurements to show how optimization changes model size, accuracy, and latency. The central question is: **how can engineers reduce a model's resource requirements without making its predictions too inaccurate for the application?**

## 1. The Edge AI Deployment Workflow

A common Edge AI design separates model development from model execution. Training usually takes place on a workstation or cloud server, while the optimized model is deployed to the edge device for inference. Inference is the process of using a trained model to make predictions on new data.

### 1.1 Model Training

During training, a model learns patterns from examples by adjusting its internal parameters, called weights. For example, an image classifier can learn to identify plant diseases from labeled photographs. Training typically requires more computation and memory than inference because the system must calculate prediction errors and update the model's weights repeatedly.

For this reason, engineers commonly train the initial model on a computer with a graphics processing unit (GPU) or other powerful processor. The resulting model is then prepared for the target device.

### 1.2 Model Optimization

A trained model may not fit within the device's storage or runtime memory limits. It may also require too many operations to meet the application's response-time or battery requirements. Optimization changes the model representation or structure to reduce these costs.

The goal is not simply to make the smallest possible model. Engineers must find a model that fits the device, runs quickly enough, and maintains acceptable accuracy for its intended task.

### 1.3 Deployment and On-Device Inference

After optimization, the model is converted into a format supported by the target device and loaded by an inference runtime. At runtime, the device collects input from a sensor or camera, preprocesses the input, executes the model, and uses the output to make a decision.

For a keyword-spotting device, for example, a microphone supplies short audio windows to a model. The model estimates whether a target word was spoken, and the microcontroller can respond by activating an indicator or another component. The prediction is made locally rather than waiting for a remote server.

**Fig. 1. Train-optimize-deploy workflow for Edge AI.**

```mermaid
flowchart LR
    A["Collect and label data"] --> B["Train model on workstation or cloud"]
    B --> C["Optimize model"]
    C --> D["Convert to device-supported format"]
    D --> E["Deploy to edge device"]
    E --> F["Sensor input and preprocessing"]
    F --> G["On-device inference"]
    G --> H["Prediction and local action"]
    H --> I["Measure accuracy, latency, memory, and power"]
    I -->|Revise if needed| C
```

The final measurement step is important. A model that fits in flash storage may still exceed the device's available RAM when intermediate activations are created. Engineers therefore test the complete application, not only the model file. LiteRT for Microcontrollers, for example, is designed for microcontrollers with very limited memory, but supports only a subset of common model operations [1].

## 2. Model Optimization Techniques

Three widely used approaches are quantization, pruning, and knowledge distillation. They reduce different parts of the model's resource cost, and they can sometimes be combined.

### 2.1 Quantization

Quantization represents model weights and, in some cases, intermediate activations with fewer bits. A model commonly uses 32-bit floating-point values during training. An 8-bit integer representation uses one quarter as much storage for each value, which can substantially reduce the size of the weights.

Quantization is more than simply rounding a floating-point number. A typical affine mapping converts a real value \(r\) into an integer value \(q\):

$$
q = \operatorname{clamp}\left(\operatorname{round}\left(\frac{r}{s}\right)+z,\ q_{\min},q_{\max}\right)
$$

Here, \(s\) is the **scale**, which determines the real-value interval represented by each integer step; \(z\) is the **zero-point**, the integer value corresponding to real zero; and the clamp operation restricts the result to the supported integer range. Dequantization approximately reverses the mapping:

$$
r \approx s(q-z)
$$

The scale and zero-point are selected from the range of values being represented. This lets an integer tensor represent values that are not naturally integers while preserving a useful numerical range. If the range is poorly represented, rounding and clipping can change model outputs and reduce accuracy.

For a model with one million weights, storing every weight as a 32-bit float requires about 4 MB (ignoring small file-format overhead). Storing them as 8-bit integers requires about 1 MB. This is a 75% reduction in weight storage. Actual runtime memory also includes activations, buffers, and application code.

Quantization can be performed after training or incorporated into training. **Post-training quantization** converts a trained model and may use a representative sample of inputs to estimate activation ranges. **Quantization-aware training** simulates quantization effects during training so that the model can adapt to rounding and limited precision. It can preserve more accuracy when straightforward post-training quantization causes a noticeable loss [2].

### 2.2 Pruning

Pruning removes weights, connections, or structures that contribute relatively little to a model's predictions. A common approach is to identify weights with small magnitudes and set them to zero. The model can then contain fewer meaningful parameters.

However, a sparse model is not automatically a faster model. If the processor still executes the same dense operations, zero-valued weights may not reduce inference time. Speed and memory benefits depend on whether the runtime and hardware support sparse operations or whether pruning removes entire structures, such as channels, in a way that reduces the computation graph. Engineers should measure the exported model on the target device rather than assuming that a higher sparsity percentage guarantees better performance [2].

### 2.3 Knowledge Distillation

Knowledge distillation transfers information from a larger **teacher** model to a smaller **student** model. The student is trained not only with the correct class labels, but also with the teacher's output probabilities, often called **soft labels** [3].

For example, when classifying an image of a dog, a teacher might output probabilities of 0.80 for dog, 0.15 for wolf, and 0.05 for cat. A conventional hard label only says "dog." The soft-label distribution also communicates that the image resembles a wolf more than a cat. The student can learn these relationships and may reproduce some of the teacher's behavior with fewer parameters.

A temperature parameter is sometimes applied to the teacher's output distribution. Increasing the temperature makes the probabilities less concentrated, exposing more information about the relative similarity of alternative classes. During training, the student is encouraged to match this softened distribution, often alongside the original labeled examples. Distillation moves much of the computational cost to the training stage; the smaller student is the model used for inference on the edge device.

## 3. A Published Example: MobileNet Quantization

A concrete example helps show why optimization choices must be measured rather than assumed. Google's model-optimization documentation reports results for MobileNet models evaluated on a Google Pixel 2 using a single large CPU core [2]. The MobileNet V1 224 model provides a useful comparison between its original representation, post-training quantization, and quantization-aware training.

**Table 1. MobileNet V1 224 results reported in Google's model-optimization documentation [2].**

| Measurement | Original model | Post-training quantization | Quantization-aware training |
|---|---:|---:|---:|
| Top-1 accuracy | 70.9% | 65.7% | 70.0% |
| Inference latency | 124 ms | 112 ms | 64 ms |
| Model size | 16.9 MB | 4.3 MB | 4.3 MB |

The post-training quantized model reduces the reported model size from 16.9 MB to 4.3 MB, approximately a 75% reduction. Its measured latency also decreases from 124 ms to 112 ms. However, top-1 accuracy falls from 70.9% to 65.7%, a decrease of 5.2 percentage points.

The quantization-aware training result illustrates a different trade-off. It retains 70.0% accuracy while reporting 64 ms latency at the same 4.3 MB model size. In this experiment, quantization-aware training preserves substantially more of the original accuracy and has lower measured latency than the post-training result.

These values are specific to the documented model, software, and Pixel 2 test setup; they should not be treated as guaranteed performance on another phone or microcontroller. The example demonstrates why model size alone is not enough to evaluate an optimization. Engineers should compare accuracy, latency, and memory use on the intended hardware and with representative application inputs.

## 4. Hardware and Software Constraints

The target processor determines which model operations can run efficiently. A central processing unit (CPU) is flexible and widely available, while a GPU can execute many arithmetic operations in parallel. A neural processing unit (NPU) is specialized for neural-network workloads and may provide better performance per watt for supported operations. A microcontroller unit (MCU) is a small, low-power computer with much more limited memory and processing capacity.

**Table 2. Qualitative comparison of common Edge AI processors.**

| Processor | Typical strengths | Main constraints | Example use |
|---|---|---|---|
| CPU | Flexible; supports varied operations | May be slower or less energy-efficient for large neural networks | General embedded inference |
| GPU | Parallel computation for image and neural-network workloads | Higher power and memory requirements can be limiting | Camera and vision systems |
| NPU | Specialized neural-network acceleration; can improve performance per watt | Supported operations and model formats vary by device | Mobile and embedded AI acceleration |
| MCU | Low cost, low power, and compact | Very limited RAM, storage, and supported operations | Keyword spotting and sensor classification |

**Fig. 2. Simplified relationship between processor resources and common Edge AI workloads.**

```mermaid
flowchart TB
    A["Choose target device"] --> B["General-purpose embedded system"]
    A --> C["Powerful vision or mobile system"]
    A --> D["Tiny battery-powered system"]
    B --> E["CPU inference"]
    C --> F["GPU or NPU acceleration"]
    D --> G["MCU with a compact model"]
```

Running machine learning on highly resource-constrained microcontrollers is commonly called **Tiny Machine Learning (TinyML)**. Google's LiteRT for Microcontrollers is designed for devices with very limited memory. Its core runtime can fit in approximately 16 KB on an Arm Cortex-M3 processor, but that figure describes the runtime itself—not the complete application, model, or memory needed for intermediate calculations [1]. The framework also has a limited set of supported operations, so the model architecture must be selected with the target device in mind.

Software runtimes connect the exported model to the hardware. **LiteRT** (formerly TensorFlow Lite) provides tools for converting, optimizing, and running models on supported edge platforms [4]. **ONNX Runtime**, where ONNX stands for Open Neural Network Exchange, provides a cross-platform inference engine that can work with models from several machine-learning frameworks [5]. The appropriate runtime depends on the device, supported operators, available accelerators, and programming environment.

## 5. Engineering Trade-Offs and Validation

Model optimization is a system-level problem. A smaller model may load more easily, but it may not be accurate enough. A model with low average latency may still miss a real-time deadline if occasional inferences take too long. A model that performs well in a laboratory test may also behave poorly when sensor readings, lighting, noise, or user behavior differ from the training data.

Before deployment, engineers should evaluate at least four factors:

1. **Accuracy:** Test the optimized model on a representative validation dataset and compare its results with the original model.
2. **Latency:** Measure inference time on the actual target processor, including preprocessing where relevant.
3. **Memory:** Check both model storage and peak runtime memory, including intermediate activations and application buffers.
4. **Power:** Measure energy use under realistic operating conditions, including how frequently the model runs.

These measurements should be repeated after changing the model, runtime, compiler settings, or hardware accelerator. For safety- or reliability-critical applications, engineers should also define an acceptable error rate and a fallback behavior when the model is uncertain.

On-device inference can reduce the amount of data sent to remote services, but it does not automatically guarantee privacy or security. Devices still need secure storage, authenticated software updates, and protection against unauthorized access. Some systems therefore use a hybrid design: inference occurs locally, while the cloud handles model updates, long-term storage, or analysis that does not need an immediate response.

## Conclusion

Edge AI makes it possible to run machine learning close to where data is collected, but resource-constrained devices cannot always execute a model in its original form. Quantization reduces numerical precision and storage requirements, pruning removes less useful parameters or structures, and knowledge distillation transfers a larger model's behavior to a smaller one. The MobileNet example shows that these methods can significantly reduce model size and latency, but the effect on accuracy depends on the technique and training process.

The most effective design is not necessarily the model with the fewest parameters. It is the model that meets the application's accuracy, latency, memory, and power requirements on the actual target hardware. Careful optimization and device-level testing are therefore essential to deploying reliable Edge AI systems.

## References

[1] Google AI Edge, "LiteRT for Microcontrollers," *Google for Developers*. [Online]. Available: https://developers.google.com/edge/litert/microcontrollers/overview. [Accessed: Dec. 11, 2026].

[2] TensorFlow, "Model optimization," *TensorFlow Lite Documentation*. [Online]. Available: https://github.com/tensorflow/tensorflow/blob/master/tensorflow/lite/g3doc/performance/model_optimization.md. [Accessed: Dec. 11, 2026].

[3] G. Hinton, O. Vinyals, and J. Dean, "Distilling the knowledge in a neural network," in *Proc. NIPS Deep Learning and Representation Learning Workshop*, 2015. [Online]. Available: https://arxiv.org/abs/1503.02531.

[4] Google AI Edge, "LiteRT: On-device machine learning," *Google for Developers*. [Online]. Available: https://developers.google.com/edge/litert. [Accessed: Dec. 11, 2026].

[5] Microsoft, "ONNX Runtime," *ONNX Runtime Documentation*. [Online]. Available: https://onnxruntime.ai/docs/. [Accessed: Dec. 11, 2026].

[6] Microsoft, "Machine learning inference on Azure IoT Edge," *Microsoft Learn*. [Online]. Available: https://learn.microsoft.com/en-us/azure/architecture/guide/iot/machine-learning-inference-iot-edge. [Accessed: Dec. 11, 2026].
