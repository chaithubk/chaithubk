# MedTech Platform

> A sepsis early-warning reference platform, from Yocto device image to cloud, built to practise regulated delivery in the open. All vitals in the running system are synthetic. The sepsis model is trained offline on [public, de-identified patient records](https://github.com/chaithubk/medtech-edge-analytics/blob/main/docs/real-patient-evaluation.md). Not a clinical device.

## Purpose

The MedTech Platform is a working reference for how I think a regulated embedded product should be put together and delivered, from the device image up to the cloud. The product itself is a sepsis early-warning system. It reads synthetic vital signs, estimates risk on the device, and shows the result on a bedside dashboard and in a cloud service. No real patient's data is in the running system. Real, de-identified records are used only offline, to train and evaluate the model. It is not a clinical device.

I use it to test, on something small enough to finish, the things I care about on real programmes: clear interfaces between components, quality checks that run automatically, compliance evidence produced by the build, and a delivery process that a team could pick up. I am the only developer. AI drafts much of the code from my task specs, and I review it, change it where needed and approve it. There is no second reviewer. Every change goes through a pull request that records the problem, the change and the evidence.

## How it is modelled

Seven repositories, each with one clear job.

| Repository | Role | MQTT |
|---|---|---|
| [medtech-telemetry-contract](https://github.com/chaithubk/medtech-telemetry-contract) | Versioned JSON Schemas for the messages, plus a compatibility check | none |
| [medtech-vitals-publisher](https://github.com/chaithubk/medtech-vitals-publisher) | Generates synthetic vitals for healthy, sepsis and critical cases | only publisher of `medtech/vitals/latest` |
| [medtech-edge-analytics](https://github.com/chaithubk/medtech-edge-analytics) | Runs a TFLite sepsis risk model on the device | only publisher of `medtech/predictions/sepsis` and `/status` |
| [medtech-clinician-ui](https://github.com/chaithubk/medtech-clinician-ui) | Bedside dashboard served from the device on port 8080 | subscriber |
| [medtech-device-os](https://github.com/chaithubk/medtech-device-os) | Yocto image that runs all services under systemd, with an SBOM | none |
| [medtech-platform](https://github.com/chaithubk/medtech-platform) | Integration harness: pinned submodules, Docker Compose and end-to-end tests | none |
| [medtech-telemetry-cloud](https://github.com/chaithubk/medtech-telemetry-cloud) | Cloud ingestion with FastAPI, PostgreSQL and InfluxDB | subscriber |

On the device, Mosquitto carries the messages: the publisher sends vitals, edge analytics turns them into a risk estimate, and the dashboard displays both. The cloud service consumes the same messages.

```mermaid
flowchart TB
    subgraph Support["Supporting repositories"]
        CT["medtech-telemetry-contract<br/>(versioned schemas)"]
        OS["medtech-device-os<br/>(Yocto image + SBOM)"]
        PL["medtech-platform<br/>(integration tests)"]
    end

    subgraph Runtime["Runtime repositories, data flow on the device"]
        P["medtech-vitals-publisher"] --> V[("medtech/vitals/latest")]:::topic
        V --> E["medtech-edge-analytics"]
        E --> S[("medtech/predictions/sepsis")]:::topic
        S --> U["medtech-clinician-ui"]
        S --> Cl["medtech-telemetry-cloud"]
    end

    CT -. "schemas pinned by all" .-> Runtime
    OS -. "builds and runs" .-> Runtime
    PL -. "tests end to end" .-> Runtime

    classDef topic fill:#FFF4D6,stroke:#C9A227,color:#333
```

Boxes are the seven repositories. Cylinders are MQTT topics on the device's Mosquitto broker. The dashboard and cloud also read the vitals topic.

Three ideas shape the model:

- **Contract first.** The message formats live in their own repository and are versioned. Every other repository pins a version of it.
- **One publisher per topic.** Each MQTT topic has a single owner, so a change to a message has exactly one place to start.
- **Two ways to run it.** Docker Compose gives fast feedback while developing. The Yocto image gives the real runtime and the SBOM.

## Definition of Done

A change is done when the points below hold. Where the platform does not enforce one yet, I say so.

**Interfaces**
- Messages follow the telemetry contract. A schema change needs a version bump and a changelog entry that says whether it is breaking, minor or a patch.
- Any change to a topic or schema is called out in the PR.

**Verification**
- Tests pass, and coverage is at least 80% in the repositories that set that gate.
- Consumer tests use the contract's published examples, not each service's own test data.
- The change works in the integration harness against pinned images, and for device changes, on the real image.

**Risk and safety**
- If the analytics service cannot produce a trustworthy result, it publishes nothing and reports a degraded status. It never publishes a placeholder risk score.
- A hazard analysis that traces each hazard to a control and a test is **not done yet**.

**Release and compliance evidence**
- The build produces an SPDX SBOM, and fails if the SBOM is empty.
- The PR records the problem, the change and the evidence.
- The CI status check must pass before a change can merge to `main` in all seven repositories. No approval from a second person is required, because I work alone.

## How it fits my experience

My background is patient monitoring, from bedside and MRI monitors to next-generation platforms and device-to-cloud data pipelines, with Embedded Linux and Yocto, IEC 62304 and SBOM work along the way. This platform is where I apply that background to the whole path from device to cloud, in the open and on a scale where I can finish it. It also lets me practise the part of the work that has grown in my role: setting the standards a team works to, deciding where the boundaries sit, and making sure the evidence regulators and customers need comes out of the process by default.

## Data credit

Contains information from [Early Prediction of Sepsis from Clinical Data: The PhysioNet/Computing in Cardiology Challenge 2019](https://physionet.org/content/challenge-2019/1.0.0/), which is made available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). The dataset trains and evaluates the sepsis model. Its authors do not endorse this project. Terms and full references: [evaluation on real, de-identified patients](https://github.com/chaithubk/medtech-edge-analytics/blob/main/docs/real-patient-evaluation.md#data-terms-and-credit).
