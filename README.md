# OpenTelemetry Cheat Sheet

This repository contains examples and configurations for using OpenTelemetry in various environments, with a focus on Kubernetes.

## Repository Structure

This repository is organized as follows:

- `kubernetes/`: Contains Kubernetes-specific configurations and examples
  - `logs/`: Logging configurations for Kubernetes
    - `filelog-receiver/`: Examples for collecting logs using the OpenTelemetry Filelog Receiver sample yaml files
  - `metrics/`: Metrics configurations for Kubernetes
  - `traces/`: Tracing configurations for Kubernetes

Each directory contains its own README with more detailed information about its contents and usage.

## Related OpenTelemetry Repositories

- [`last9/opentelemetry-examples`](https://github.com/last9/opentelemetry-examples): Language SDK and OpenTelemetry Collector configuration examples across Go, Python, Node.js, Ruby, Java, and cloud platforms.
- [`last9/gpu-telemetry`](https://github.com/last9/gpu-telemetry): OpenTelemetry GPU telemetry agent (`l9gpu`) and `k8sprocessor` / `slurmprocessor` collector plugins for NVIDIA, AMD Instinct, and Intel Gaudi clusters.

## Contributing

Contributions are welcome! Please see our [CONTRIBUTING.md](CONTRIBUTING.md) file for details on how to contribute to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.