# Noah Gallagher — Portfolio

Lead Control Systems Engineer on hyperscale data centers, working across PLC, SCADA, and OT networking. This repo collects projects outside my day job: data center networking labs and machine learning work from my chemical engineering degree at Virginia Tech.

**Focus areas:** EVPN-VXLAN data center fabrics · OT networking · Ignition SCADA (Gold certified) · Python and machine learning

---

## Projects

### EVPN-VXLAN Data Center Fabric Lab *(in progress)*
A virtual leaf-spine fabric built on a Dell PowerEdge server with libvirt/QEMU and Juniper vJunos. It's the hands-on side of my JNCIP-DC study: an EVPN-VXLAN overlay on a routed underlay, configured and tested end to end.

**Next phase:** simulated BACnet and Modbus field devices sending telemetry across the fabric, connecting data center networking to the OT systems I work on.

**Tools:** Junos, EVPN, VXLAN, BGP, libvirt/QEMU, Linux

### Explainable ML: Steel Strength Regression
Predicts steel strength with random forest regression, then explains the model with feature importance, ICE and partial dependence plots, and Shapley values. The goal is a model whose predictions an engineer can check and trust, not just score.

**Tools:** Python, scikit-learn, SHAP · [Notebook](Steel_Strength_Regression.ipynb)

### Concrete Crack Recognition
Classifies 20,000 concrete surface images (half cracked, half uncracked), comparing a convolutional neural network against random forest and k-nearest neighbors baselines.

**Tools:** Python, CNN, scikit-learn · [Notebook](Concrete_Crack_Recognition.ipynb)

---

## Background
- B.S. Chemical Engineering, Virginia Tech (Cum Laude). ML coursework includes Machine Learning in Chemical Sciences & Engineering (inaugural offering) and a special study in Explainable AI.
- Certifications: Ignition Gold, JNCIS-ENT, Engineer in Training (EIT); JNCIP-DC in progress.

## Contact
[LinkedIn](https://linkedin.com/in/ng-f) · noahgallagher985@gmail.com
