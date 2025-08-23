# NS-ARCH: Neural Systems Architecture Framework

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-Proprietary-red)

[🎮 Connect with the Developer](mailto:50rc3.dev@gmail.com?subject=NS-ARCH%20Project%20Inquiry&body=Hello%2050RC3%2C%0A%0AI%20discovered%20your%20NS-ARCH%20framework%20and%20would%20like%20to%20discuss%20it%20further.%0A%0ABest%20regards%2C%0A)

NS-ARCH is a production-grade framework for neural systems architecture scoring, decision-making, and autonomous governance. Built as a solo project, it implements a robust scoring pipeline with differential privacy, cryptographic security, and distributed coordination.

## 🔍 Overview

NS-ARCH provides a comprehensive pipeline for:

- Evaluating neural system metrics through a multi-dimensional scoring approach
- Making high-integrity decisions using geometric means and AGIHI (Aggregate Intelligence Holistic Index)
- Implementing secure federated learning with differential privacy
- Enforcing system-wide safety through Guard Control Unit (GCU) actions
- Maintaining a cryptographically verifiable audit trail

The system is designed for high reliability, scalability, and security in production environments while remaining maintainable by a single developer.


Designed for reliability, scalability, and security in production environments, NS-ARCH remains maintainable by a single developer.

## 🏗️ Architecture

NS-ARCH follows a modular architecture with these key components:

```
scorer → decision (+GCU actions) → exports → coordinator (priors/ledger) → back to nodes
```

- **nsarch-scorer**: Performs metric normalization, EWMA smoothing, reliability adjustment, and AGIHI calculation
- **gcu-applier**: Enforces safety thresholds, refractory periods, and urgency modulation
- **exporter**: Sends DP-protected summaries to the coordinator
- **coordinator**: Aggregates data, computes global priors, and maintains an append-only ledger
- **common**: Shared utilities for cryptography, hashing, DP, and messaging

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- PostgreSQL 16+
- Python 3.9+
- Ed25519 key pairs for nodes and coordinator

### Local Development

1. Clone the repository:
   ```bash
   git clone git@github.com:50RC3/ns-arch.git
   cd ns-arch
   ```

2. Create an environment file:
   ```bash
   cp .env.sample .env
   # Edit .env with your configuration
   ```

3. Initialize the environment:
   ```bash
   make init
   ```

4. Start services:
   ```bash
   make up
   ```

5. Run database migrations:
   ```bash
   make migrate
   ```

6. View logs:
   ```bash
   docker compose logs -f
   ```

## ⚙️ Configuration

NS-ARCH uses a hierarchical configuration system:

### Core Configuration Files

- `configs/metric_params.yaml`: Metric bounds, HIB/LIB settings, floors/caps, α parameters
- `configs/dim_weights.yaml`: Dimension weights for AGIHI calculation
- `configs/coordinator.yaml`: Federated coordination parameters
- `configs/priors_version.txt`: Current priors version

### Environment Variables

Key environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_URL` | PostgreSQL connection URL | `postgresql://nsarch:nsarch@db:5432/nsarch` |
| `IMM_URL` | NATS connection URL | `nats://imm:4222` |
| `COORD_URL` | Coordinator URL | `https://coordinator:8443` |
| `NODE_KEY_ID` | Node identity | `node-a` |
| `NODE_KEY_PATH` | Ed25519 private key path | `/keys/node-a.ed25519` |
| `DP_EPSILON_LIMIT` | DP epsilon budget | `2.0` |
| `COHORT_FLOOR` | Minimum cohort size | `10` |

## 🔐 Security

NS-ARCH implements multiple security layers:

- **Ed25519 signatures** for all federated communications
- **Hash chaining** for tamper-evident record keeping
- **Differential privacy** (ε=2.0, δ=1e-6) for federated summaries
- **mTLS** for service-to-service communication in production

### Key Management

Generate development keys:

```bash
mkdir -p keys
python -c "from common.crypto import generate_key_pair; generate_key_pair('node-a', './keys')"
```

In production, use a secure KMS solution and rotate keys periodically.

## 🛠️ Components

### NSARCH Scorer

The scoring pipeline implements:

1. Metric normalization based on bounds
2. Dual EWMA smoothing (fast/slow)
3. Reliability adjustment based on novelty and uncertainty
4. Geometric means for dimension scores
5. AGIHI calculation with dimension weighting
6. Band determination (Premium, Standard, Acceptable, Risky, Not-ready)

### GCU Actions

Scoring bands map to GCU actions:

| Band | GCU Actions |
|------|-------------|
| Premium (≥0.85) | No threshold change; minimal urgency adjustments |
| Standard (0.70-0.85) | No global change; optional minor threshold adjustments |
| Acceptable (0.55-0.70) | Minor threshold increases on risk modules |
| Risky (0.40-0.55) | Threshold increases, reduced urgency, refractory periods |
| Not-ready (<0.40) | Significant threshold increases, urgency reduction, isolation |

### Monotonicity Guard

Applies a 0.15 penalty when:
- Cost increases >3% AND
- Accuracy improves <0.5%
- Over a 5-cycle window

### Differential Privacy

Implements:
- Laplace noise mechanism
- Budget tracking and accounting
- Cohort floor enforcement (min. 10 nodes)
- Epsilon limit of 2.0 per budget period

## 📊 API Reference

### Coordinator API

```
POST /v1/summary         # Submit node summaries
GET  /v1/priors/latest   # Get latest priors
GET  /v1/ledger          # Get ledger entries
```

### Message Topics

```
NSARCH.SCALARS   # Raw metrics from instrumentation
NSARCH.DECISION  # Decisions with GCU actions
NSARCH.PRIORS_UPDATE  # Broadcast priors updates
```

## 🚢 Production Deployment

For production deployment, use the Kubernetes manifests in the `k8s/` directory:

```bash
# Deploy node components
kubectl apply -f k8s/node/

# Deploy coordinator
kubectl apply -f k8s/coordinator/
```

### Production Considerations

- Enable Prometheus metrics and OTEL tracing
- Configure proper resource limits
- Set up proper secrets management
- Enable WAF and rate limiting for coordinator
- Configure proper database backups and replication

## 🧪 Testing

Run tests with:

```bash
make test
```

## 📝 Development Log

Maintain a development journal in `DEVLOG.md` to track:
- Implementation decisions
- Architecture changes
- Bug fixes
- Performance optimizations

This practice is invaluable for solo development to maintain context across development sessions.

## 📦 Versioning

Use semantic versioning for releases:
- MAJOR version for incompatible API changes
- MINOR version for new functionality in a backward compatible manner
- PATCH version for backward compatible bug fixes

## 📝 License

Proprietary. All rights reserved.

## 📚 References

- NS-ARCH Whitepaper: "Neural Systems Architecture: A Framework for Autonomous Evaluation"
- "Differential Privacy for Federated Learning in Neural Architectures"
- "Hash-Chained Provenance for ML System Governance"

---
[🎮 Connect with the Developer](mailto:50rc3.dev@gmail.com?subject=NS-ARCH%20Project%20Inquiry&body=Hello%2050RC3%2C%0A%0AI%20discovered%20your%20NS-ARCH%20framework%20and%20would%20like%20to%20discuss%20it%20further.%0A%0ABest%20regards%2C%0A)
© 2025 50RC3 - NS-ARCH Developer



I built this because watching neural systems evolve feels like tracking ghosts through fog with broken instruments. You plug in telemetry, set up metrics, build dashboards—and still can't answer the one question that matters: "Is this architecture actually getting better?"
Three weeks into a particularly stubborn optimization run, I found myself staring at 18 conflicting metrics across 6 dimensions. Performance up, safety down. Generalization improving, but utility tanking. The spreadsheets looked like battlefield casualty reports.
 ```
NS-ARCH/
│
├── scorer/                # Metric normalization, smoothing, reliability, AGIHI
│   ├── __init__.py
│   ├── normalization.py
│   ├── ewma.py
│   ├── reliability.py
│   └── agihi.py
│
├── gcu_applier/           # Guard Control Unit logic
│   ├── __init__.py
│   └── gcu.py
│
├── exporter/              # DP, export summaries
│   ├── __init__.py
│   └── export.py
│
├── coordinator/           # Priors aggregation, ledger, API
│   ├── __init__.py
│   ├── priors.py
│   ├── ledger.py
│   └── api.py
│
├── common/                # Shared cryptography, hashing, DP, messaging
│   ├── __init__.py
│   ├── crypto.py
│   ├── dp.py
│   ├── hashing.py
│   └── messaging.py
│
├── configs/               # YAML configs: metric_params, weights, coordinator, priors_version
│   ├── metric_params.yaml
│   ├── dim_weights.yaml
│   ├── coordinator.yaml
│   └── priors_version.txt
│
├── keys/                  # Ed25519 key pairs
│
├── k8s/                   # Kubernetes manifests
│
├── tests/                 # Full coverage, pytest
│
├── Dockerfile
├── docker-compose.yaml
├── .env.sample
├── README.md
└── DEVLOG.md
```
