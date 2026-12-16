# DisasterAid Infrastructure Overview

This repository contains a standalone, interactive HTML page that presents a visual overview of the DisasterAid cloud/infrastructure concept.

It is the infrastructure-visualization companion to the [DisasterAid frontend](https://github.com/yassin-esprit/disaster-aid-frontend) and [backend](https://github.com/yassin-esprit/disaster-aid-backend).

## What is included

- A self-contained HTML page with embedded CSS and JavaScript.
- Responsive layout and light/dark theme support.
- SVG-based architecture and network illustrations.
- Animated pipeline and infrastructure visual elements.
- Interactive controls for exploring the visual presentation.
- Reduced-motion styling for users who prefer less animation.

## Repository structure

```text
disasteraid-infra/
├── index.html   # Interactive infrastructure overview
└── README.md
```

## Run locally

No build system or package installation is currently defined in this repository.

You can open `index.html` directly in a browser, or serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Important scope note

This repository currently documents and visualizes an infrastructure concept. It does **not** currently contain Terraform, Ansible, Kubernetes manifests, Helm charts, cloud-init scripts or executable provisioning automation.

The visual presentation should therefore be understood as an architecture/demo page, not proof that the depicted infrastructure has been deployed.

## Related repositories

- [DisasterAid Backend](https://github.com/yassin-esprit/disaster-aid-backend)
- [DisasterAid Frontend](https://github.com/yassin-esprit/disaster-aid-frontend)

## Future improvements

Potential next steps, once the actual deployment design is confirmed:

- Add a reviewed architecture diagram with explicit trust boundaries.
- Document the target cloud environment and network topology.
- Add deployment automation only when the corresponding infrastructure code exists.
- Document monitoring, backup, scaling and recovery procedures that are implemented and tested.
