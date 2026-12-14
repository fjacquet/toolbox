<div align="center">

# 🧰 toolbox

**A curated collection of open-source infrastructure tools**
*Sizing, planning & optimization for modern data center workloads*

[![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red?style=for-the-badge)](https://github.com/fjacquet)
[![Open Source](https://img.shields.io/badge/Open-Source-brightgreen?style=for-the-badge&logo=github)](https://github.com/fjacquet)
[![Tools](https://img.shields.io/badge/Tools-36-0078D4?style=for-the-badge)](https://github.com/fjacquet)
[![Client Side](https://img.shields.io/badge/Client--Side-No%20Telemetry-orange?style=for-the-badge)](https://github.com/fjacquet)

*Click any icon to launch the tool*

**Jump to:** [🤖 AI & Language Models](#-ai--language-models) · [🗄️ Storage & Infrastructure](#-storage--infrastructure) · [📊 Observability & Analytics](#-observability--analytics) · [⚙️ Productivity](#-productivity)

</div>

---

## 🤖 AI & Language Models

<table>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/llmvram/">
  <img src="https://fjacquet.github.io/llmvram/favicon.svg" width="64" height="64" alt="llmvram">
</a>
<br><br>
<a href="https://fjacquet.github.io/llmvram/"><b>llmvram</b></a>
<br><br>
<sub>Calculate VRAM requirements for running LLMs locally — supports quantization levels and multi-GPU setups</sub>
<br>
<sup><i>LLM · GPU · Local</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/vgpu-advisor/">
  <img src="assets/icons/vgpu-advisor.png" width="64" height="64" alt="vGPU Advisor">
</a>
<br><br>
<a href="https://fjacquet.github.io/vgpu-advisor/"><b>vGPU Advisor</b></a>
<br><br>
<sub>Select the right NVIDIA vGPU profile for your virtualization workload — matches VM requirements to GPU capacity</sub>
<br>
<sup><i>NVIDIA · vGPU · Virtualization</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://github.com/fjacquet/anki-maker">
  <img src="assets/icons/anki-maker.png" width="64" height="64" alt="Anki Maker">
</a>
<br><br>
<a href="https://github.com/fjacquet/anki-maker"><b>anki-maker</b></a>
<br><br>
<sub>Turn documents (PDF, DOCX, PPTX, TXT, MD) into Anki flashcards with Google Gemini — CLI and web UI, multi-language card output</sub>
<br>
<sup><i>AI · Gemini · Anki · CLI</i></sup>
<br><br>
</td>
</tr>
</table>

---

## 🗄️ Storage & Infrastructure

<table>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/netstack/">
  <img src="https://fjacquet.github.io/netstack/favicon-32x32.png" width="64" height="64" alt="NetStack">
</a>
<br><br>
<a href="https://fjacquet.github.io/netstack/"><b>NetStack</b></a>
<br><br>
<sub>Dell Leaf-Spine network sizing calculator — plan spine/leaf topology, port counts, and uplink capacity</sub>
<br>
<sup><i>Dell · Networking · Leaf-Spine</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/presizion/">
  <img src="https://raw.githubusercontent.com/fjacquet/presizion/main/public/favicon.svg" width="64" height="64" alt="Presizion">
</a>
<br><br>
<a href="https://fjacquet.github.io/presizion/"><b>Presizion</b></a>
<br><br>
<sub>Cluster refresh sizing wizard — import LiveOptics/RVTools exports and compare target server scenarios with vCPU ratios and SPECrate benchmarks</sub>
<br>
<sup><i>VMware · Sizing · RVTools</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/raidy/">
  <img src="https://fjacquet.github.io/raidy/favicon-32x32.png" width="64" height="64" alt="raidy">
</a>
<br><br>
<a href="https://fjacquet.github.io/raidy/"><b>raidy</b></a>
<br><br>
<sub>RAID calculator and storage planner — usable capacity, rebuild time, and failure tolerance at a glance</sub>
<br>
<sup><i>Storage · RAID</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/spec-search/">
  <img src="https://raw.githubusercontent.com/fjacquet/spec-search/main/web/public/favicon.svg" width="64" height="64" alt="Spec Search">
</a>
<br><br>
<a href="https://fjacquet.github.io/spec-search/"><b>Spec Search</b></a>
<br><br>
<sub>Search and browse SPEC CPU2017 benchmark results — quickly find and compare server performance data</sub>
<br>
<sup><i>SPEC · CPU · Benchmarks</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/store-predict/">
  <img src="assets/icons/store-predict.png" width="64" height="64" alt="StorePredict">
</a>
<br><br>
<a href="https://fjacquet.github.io/store-predict/"><b>StorePredict</b></a>
<br><br>
<sub>Upload LiveOptics or RVTools exports and get instant Dell PowerStore / PowerVault / PowerFlex sizing recommendations</sub>
<br>
<sup><i>Dell · Storage · Sizing</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/vcf-sizer/">
  <img src="assets/icons/vcf-sizer.png" width="64" height="64" alt="VCF Sizer">
</a>
<br><br>
<a href="https://fjacquet.github.io/vcf-sizer/"><b>VCF Sizer</b></a>
<br><br>
<sub>Size VMware Cloud Foundation 9.x deployments — compute, memory, and storage across Simple, HA, Stretch Cluster, and vSAN Max topologies</sub>
<br>
<sup><i>VMware · VCF · Sizing</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://github.com/fjacquet/san-conv/releases">
  <img src="assets/icons/san-conv.png" width="64" height="64" alt="san-conv">
</a>
<br><br>
<a href="https://github.com/fjacquet/san-conv/releases"><b>san-conv</b></a>
<br><br>
<sub>Convert SAN fabric zoning configurations between Cisco MDS NX-OS and Brocade FOS formats — single Go binary, no runtime dependencies</sub>
<br>
<sup><i>Cisco · Brocade · SAN · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/os-sizer/">
  <img src="assets/icons/os-sizer.png" width="64" height="64" alt="OS Sizer">
</a>
<br><br>
<a href="https://fjacquet.github.io/os-sizer/"><b>OS Sizer</b></a>
<br><br>
<sub>Size Red Hat OpenShift clusters — compute, memory, storage, GPU nodes, OpenShift Virtualization, and RHOAI across SNO, compact-3node, and standard-HA topologies</sub>
<br>
<sup><i>Red Hat · OpenShift · Sizing</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/vsizer/">
  <img src="assets/icons/vsizer.png" width="64" height="64" alt="vsizer">
</a>
<br><br>
<a href="https://fjacquet.github.io/vsizer/"><b>vsizer</b></a>
<br><br>
<sub>Turn RVTools/Live Optics exports into per-cluster VMware utilization PowerPoint decks — capacity, utilization, DR-aware</sub>
<br>
<sup><i>VMware · RVTools · Reporting</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/vatlas/">
  <img src="assets/icons/vatlas.png" width="64" height="64" alt="vatlas">
</a>
<br><br>
<a href="https://fjacquet.github.io/vatlas/"><b>vatlas</b></a>
<br><br>
<sub>Drop RVTools exports and explore a navigable VMware estate atlas — dashboard, inventory, allocation/DR, OS end-of-support, in-session trends — then export a shareable HTML report + PowerPoint deck. Installable, fully-offline PWA</sub>
<br>
<sup><i>VMware · RVTools · Reporting · PWA</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/patlas/">
  <img src="assets/icons/patlas.png" width="64" height="64" alt="patlas">
</a>
<br><br>
<a href="https://fjacquet.github.io/patlas/"><b>patlas</b></a>
<br><br>
<sub>Drop Proxmox VE reports and explore a navigable atlas of your Proxmox estate — dashboard, inventory, capacity, snapshot sprawl, storage content, and cluster health — then export a shareable HTML report + PowerPoint deck. Fully client-side, installable PWA</sub>
<br>
<sup><i>Proxmox · Reporting · PWA</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/elk-sizer/">
  <img src="https://fjacquet.github.io/elk-sizer/favicon.svg" width="64" height="64" alt="ELK Sizer">
</a>
<br><br>
<a href="https://fjacquet.github.io/elk-sizer/"><b>ELK Sizer</b></a>
<br><br>
<sub>Right-size your Elastic stack — estimates nodes, storage, and heap based on daily ingest volume and retention</sub>
<br>
<sup><i>Elastic · Sizing</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/ppdm-report/">
  <img src="assets/icons/ppdm-report.png" width="64" height="64" alt="ppdm-report">
</a>
<br><br>
<a href="https://fjacquet.github.io/ppdm-report/"><b>ppdm-report</b></a>
<br><br>
<sub>Drop a Dell Live Optics PowerProtect Data Manager <code>.xlsx</code> extract and get a professional, multilingual backup dashboard with one-click PPTX and HTML export — 100% client-side, your workbook never leaves the browser</sub>
<br>
<sup><i>Dell · PowerProtect · Reporting</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/asup-reader/">
  <img src="assets/icons/asup-reader.png" width="64" height="64" alt="asup-reader">
</a>
<br><br>
<a href="https://fjacquet.github.io/asup-reader/"><b>asup-reader</b></a>
<br><br>
<sub>Turn Dell Data Domain ASUP files into a customer deck (PPTX) and an Excel workbook, with a findings dashboard — 100% client-side, no ASUP content ever leaves the browser</sub>
<br>
<sup><i>Dell · Data Domain · Reporting</i></sup>
<br><br>
</td>
</tr>
</table>

---

## 📊 Observability & Analytics

<table>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/pflex_exporter/">
  <img src="assets/icons/pflex_exporter.png" width="64" height="64" alt="pflex_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/pflex_exporter/"><b>pflex_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell PowerFlex (Gen1 and Gen2) — multi-cluster, auto-detected generation, full Dell statistic set. Replaces the Python + Telegraf + InfluxDB stack. Single Go binary</sub>
<br>
<sup><i>Dell · PowerFlex · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/pmax_exporter/">
  <img src="assets/icons/pmax_exporter.png" width="64" height="64" alt="pmax_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/pmax_exporter/"><b>pmax_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell PowerMax — multi-array performance (array, FE/BE/RDF directors, storage groups, SRP) and capacity via the Unisphere REST API. Single Go binary</sub>
<br>
<sup><i>Dell · PowerMax · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/pstore_exporter/">
  <img src="assets/icons/pstore_exporter.png" width="64" height="64" alt="pstore_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/pstore_exporter/"><b>pstore_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell PowerStore — multi-array, with auto-detected bulk-CSV or per-entity REST collection of the full performance and capacity statistic set. Single Go binary</sub>
<br>
<sup><i>Dell · PowerStore · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/pscale_exporter/">
  <img src="assets/icons/pscale_exporter.png" width="64" height="64" alt="pscale_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/pscale_exporter/"><b>pscale_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell PowerScale (OneFS) — multi-cluster coverage of cluster, node, protocol, quota, snapshot, and capacity metrics, with CSM-compatible <code>powerscale_</code> naming. Single Go binary</sub>
<br>
<sup><i>Dell · PowerScale · Prometheus · CLI</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/obs_exporter/">
  <img src="assets/icons/obs_exporter.png" width="64" height="64" alt="obs_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/obs_exporter/"><b>obs_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell ObjectScale / EMC ECS — multi-cluster capacity, performance, replication, and namespace metering from the OBS 4.1 management API. Single Go binary</sub>
<br>
<sup><i>Dell · ObjectScale · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/cee-exporter/">
  <img src="https://raw.githubusercontent.com/fjacquet/cee-exporter/main/public/favicon.svg" width="64" height="64" alt="cee-exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/cee-exporter/"><b>cee-exporter</b></a>
<br><br>
<sub>Forward Dell PowerStore CEPA audit events as GELF to Graylog or native Windows EventLog — single static Go binary, no dependencies</sub>
<br>
<sup><i>Dell · PowerStore · Graylog · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/ppdd_exporter/">
  <img src="assets/icons/ppdd_exporter.png" width="64" height="64" alt="ppdd_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/ppdd_exporter/"><b>ppdd_exporter</b></a>
<br><br>
<sub>Prometheus exporter for Dell PowerProtect DD (Data Domain) — one process polls many appliances for capacity, dedup, MTree, and replication metrics. Single static Go binary</sub>
<br>
<sup><i>Dell · PowerProtect · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/ppdm_exporter/">
  <img src="assets/icons/ppdm_exporter.png" width="64" height="64" alt="ppdm_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/ppdm_exporter/"><b>ppdm_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell PowerProtect Data Manager — backup activities, asset protection, compliance, and capacity, plus scheduled SLA reports (HTML/PDF/email). Single Go binary</sub>
<br>
<sup><i>Dell · PowerProtect · Prometheus · CLI</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/nbu_exporter/">
  <img src="assets/icons/nbu_exporter.png" width="64" height="64" alt="nbu_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/nbu_exporter/"><b>nbu_exporter</b></a>
<br><br>
<sub>Prometheus exporter for Veritas NetBackup — backup job statistics by type, policy, and status plus storage-unit capacity, with automatic API version detection. Single Go binary</sub>
<br>
<sup><i>Veritas · NetBackup · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/nsr_exporter/">
  <img src="assets/icons/nsr_exporter.png" width="64" height="64" alt="nsr_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/nsr_exporter/"><b>nsr_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Dell EMC NetWorker — one process polls many backup servers for alerts, clients, jobs, sessions, volumes, and bounded backup-sizing metrics via the NetWorker REST API. Single Go binary</sub>
<br>
<sup><i>Dell · NetWorker · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/idrac_exporter/">
  <img src="assets/icons/idrac_exporter.png" width="64" height="64" alt="idrac_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/idrac_exporter/"><b>idrac_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for server BMCs (Dell iDRAC, HPE iLO, Lenovo XClarity, Supermicro) over the Redfish API — on-demand multi-target scraping of hardware health, power, thermal, and storage. Single Go binary</sub>
<br>
<sup><i>Redfish · BMC · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/pve_exporter/">
  <img src="assets/icons/pve_exporter.png" width="64" height="64" alt="pve_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/pve_exporter/"><b>pve_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Proxmox VE — multi-cluster coverage of cluster, node, guest (QEMU/LXC), storage, replication, backup, subscription, and quorum metrics via the PVE REST API. Single Go binary</sub>
<br>
<sup><i>Proxmox · Prometheus · CLI</i></sup>
<br><br>
</td>
</tr>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/vmware_licenses_exporter/">
  <img src="assets/icons/vmware_licenses_exporter.png" width="64" height="64" alt="vmware_licenses_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/vmware_licenses_exporter/"><b>vmware_licenses_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for VMware vSphere licensing — polls the vCenter <code>LicenseManager</code> across multiple vCenters and normalizes capacity, usage, and expiration into the shared <code>license_</code> schema. Single Go binary</sub>
<br>
<sup><i>VMware · Licensing · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/m365_licenses_exporter/">
  <img src="assets/icons/m365_licenses_exporter.png" width="64" height="64" alt="m365_licenses_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/m365_licenses_exporter/"><b>m365_licenses_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Microsoft 365 licensing — polls the Microsoft Graph <code>subscribedSkus</code> API across multiple tenants and normalizes seat and entitlement data into the shared <code>license_</code> schema. Single Go binary</sub>
<br>
<sup><i>Microsoft 365 · Licensing · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/veeam_licenses_exporter/">
  <img src="assets/icons/veeam_licenses_exporter.png" width="64" height="64" alt="veeam_licenses_exporter">
</a>
<br><br>
<a href="https://fjacquet.github.io/veeam_licenses_exporter/"><b>veeam_licenses_exporter</b></a>
<br><br>
<sub>Prometheus + OTLP exporter for Veeam Backup Enterprise Manager licensing — polls the <code>/api/licensing</code> resource across Enterprise Managers and normalizes capacity, usage, and expiration into the shared <code>license_</code> schema. Single Go binary</sub>
<br>
<sup><i>Veeam · Licensing · Prometheus · CLI</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/ppdm2jira/">
  <img src="assets/icons/ppdm2jira.png" width="64" height="64" alt="ppdm2jira">
</a>
<br><br>
<a href="https://fjacquet.github.io/ppdm2jira/"><b>ppdm2jira</b></a>
<br><br>
<sub>One-way integration that polls Dell PowerProtect Data Manager for critical/warning alerts and failed backup jobs, then opens or updates routed, deduplicated Jira issues traceable back to the PPDM event. PowerShell module</sub>
<br>
<sup><i>Dell · PowerProtect · Jira · PowerShell</i></sup>
<br><br>
</td>
</tr>
</table>

---

## ⚙️ Productivity

<table>
<tr>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/360gantt/">
  <img src="https://raw.githubusercontent.com/fjacquet/360gantt/main/public/favicon.svg" width="64" height="64" alt="360 Gantt">
</a>
<br><br>
<a href="https://fjacquet.github.io/360gantt/"><b>360 Gantt</b></a>
<br><br>
<sub>Lightweight Gantt chart builder for infrastructure projects — no account required, exports to PNG</sub>
<br>
<sup><i>Planning · Gantt</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/converty/en/">
  <img src="https://fjacquet.github.io/converty/favicon.svg" width="64" height="64" alt="Converty">
</a>
<br><br>
<a href="https://fjacquet.github.io/converty/en/"><b>Converty</b></a>
<br><br>
<sub>Swiss-army converter for units, currencies, data sizes, and more — available in English and French</sub>
<br>
<sup><i>Conversion · i18n</i></sup>
<br><br>
</td>
<td width="25%" align="center" valign="top">
<br>
<a href="https://fjacquet.github.io/icons/">
  <img src="assets/icons/icons.png" width="64" height="64" alt="Icons">
</a>
<br><br>
<a href="https://fjacquet.github.io/icons/"><b>Icons</b></a>
<br><br>
<sub>Render React icons to SVG — useful for presentations and documentation</sub>
<br>
<sup><i>React · Icons</i></sup>
<br><br>
</td>
</tr>
</table>

---

<div align="center">

## About

These tools are built by a Solutions Architect to solve real pre-sales and operational challenges.
All tools run **client-side** or on **self-hosted infrastructure** — no vendor lock-in, no telemetry.

<br>

> 💡 Have a suggestion or found a bug? [Open an issue](https://github.com/fjacquet/toolbox/issues) or reach out directly.

<br>

[![GitHub followers](https://img.shields.io/github/followers/fjacquet?label=Follow&style=social)](https://github.com/fjacquet)

</div>
