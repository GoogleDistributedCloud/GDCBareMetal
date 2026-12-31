

Main blog - https://github.com/ObrienlabsDev/blog

# Secure Private Data Center
Consolidated sovereign private data center artifacts.
This repo details various approaches to standing up an air gapped data center that optionally uses or replicates functionality in GDC (Google Distributed Cloud) - software only, connected, air-gapped and air gapped appliance (formerly edge) solutions.

## GDC - Google Distributed Cloud

<img width="111" height="113" alt="GDC_datasheet_logo" src="https://github.com/user-attachments/assets/be2c8f3a-fd09-4639-926d-21dca95d8da6" />

- https://github.com/ObrienlabsDev/blog/issues?q=state%3Aopen%20label%3A%22GDC%22
  
GDC is Google's version of private or hybrid cloud within your own data center. 
There are 3 main versions of GDC - where GDC Connected and GDC air-gapped are Google provided hardware and software.  We will concentrate on [GDC software only - for bare metal](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/concepts/about-bare-metal) formerly branded as "Anthos clusters on-prem or bare metal" - see the older 2022 GCP services list referencing Anthos - https://cloud.google.com/terms/services/index-20220713
In late 2025 GKE took over the functions of GKE Enterprise which was itself a rebrand of Anthos in late 2023.  When we did the L300 CEPF 10 hour lab for L300 certification in DevOps at Google (max 3 tries only) we needed to use Anthos to bring in functionality such as config sync and Anthos service mesh.  The current GDC L300 training is nearly 2 years old from H1 2024. Therefore use the later 1.16.1 documentation as the final reference and not the partner traininf until it is updated for 2026. https://cloud.google.com/blog/products/containers-kubernetes/gke-enterprise-is-now-ga 

[GDCC](https://docs.cloud.google.com/distributed-cloud/edge/latest/docs/overview) - Google Distributed Cloud connected (edge)

[GDCAG](https://docs.cloud.google.com/distributed-cloud/hosted/docs/ga/gdch) - Google Distributed Cloud air-gapped - https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/resources/architecture

[GDGAGA](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/admin/connect-the-device) - Google Distributed Cloud air-gapped Appliance

[GDCSO](https://docs.cloud.google.com/distributed-cloud/docs/overview#gdcv) - Google Distributed Cloud software only - [Bare Metal](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/concepts/about-bare-metal)

[GDCS](https://docs.cloud.google.com/distributed-cloud/sandbox/latest) - Google Distributed Cloud Sandbox - the PA and AO personna based simulator (25 licenses - cleared every 30d) https://cloud.google.com/blog/topics/hybrid-cloud/using-gdc-sandbox-to-emulate-air-gapped-environments

There was a historical variant of GDC Hosted (renamed GDC connected (edge) where a POC can be setup to install GDC software only on your own VMs to prep for eventual delivery and integration of the 4 minimum racks in a 300k/month GDC Hosted - https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdch/resources/faq

## Architecture

### Gemini on Google Distributed Cloud
- GDC runs local gemini racks using NVIDIA blackwell or rubin processors (not google TPUs) - https://blogs.nvidia.com/blog/google-cloud-agentic-physical-ai-factories/
- https://cloud.google.com/blog/topics/hybrid-cloud/google-distributed-cloud-at-next26
- https://cloud.google.com/blog/topics/hybrid-cloud/managed-rag-search-inside-the-sovereign-perimeter-gemini-on-gdc-enterprise-search
- as of Oct 2026 - gemini runs on HGX B300 boards
### Architecture - GDC Air-Gapped
There are 5 levels of kubernetes clusters.
- temporary KIND **bootstrap** cluster usually on AC-bm15 that creates the root admin cluster
- single **root admin** bare metal OIRv2 cluster on one selected zone per universe
- one or more **org-infra** bare metal clusters per zone that use min 3 blades across each zone in the 3 racks aa, ab, ac (
- zero or more **shared** virtualized org level clusters running on vm nodepools
- zero or more **standard** virtualized project level clusters rnning n vm nodepools

The hierarchy of the GDC universe/region/organizations/zones can be the following example

universe1
- region
- - zone 1
- - - bootstrap **cluster** - _temp on AC-BM15_
- - - root-admin **cluster**
- - - organization 1
- - - - org-infra-1 **cluster**
- - - - shared **cluster** (0-n) org level
- - - - project 1-1
- - - - - standard **cluster** (0-n) project level
- - - organization 2 .. n (n ~= 16)
- - - - org-infra-2 **cluster**
- - - - shared **cluster** (0-n) org level
- - - - project 2-1
- - - - - standard **cluster** (0-n) project level

## Hardware
See https://cloud.google.com/sovereign-cloud?hl=en which includes Google Cloud Dedicated and Google Distributed Cloud
Only Intel processors are supported by GDC as of mid 2026 - x86-64 CPUs at microarchitecture level v3 (x86-64-v3) or higher.  This excludes all ARM based machines including M series and the GB10 from NVidia in the DGX Spark. https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/minimal-infrastructure

## Google Cloud Distributed Air Gapped - 3 Rack - Hardware 3.0 (Feb 2024)
There is also a 4th OIRv2 rack - see https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/release-notes-1161

see GCP partner L300 GDC AG course 3:42 - https://partner.skills.google/paths/1681/course_templates/1034/video/519973 or https://www.youtube.com/watch?v=uE7kC3IXqF0
<img width="934" height="487" alt="Screenshot 2026-07-06 at 11 40 14" src="https://github.com/user-attachments/assets/54c48ba9-ea34-4111-8dac-67dd494067a6" />

### GDC Local Simulation

Any combination of linux intel servers, appropriate NAS storage, Firewall, Switches, Routers, HSM, console concentrator in your own 42U local rack will be able to partially simulate a Google Distributed Cloud Air-gapped environment - provided you get appropriate CRDs and OSS container images - ideally FIPS compliant from Chainguard for example https://images.chainguard.dev/directory/image/jdk-fips/versions.

see: https://github.com/GoogleDistributedCloud/GDCBareMetal#gdc-simulation

Latest - 4 Dell 7010s and 2 Lenovo m90Qs - 1 bootstrap, 3 control plane, 2 workers

<img width="1596" height="746" alt="Screenshot 2026-09-22 at 07 27 01" src="https://github.com/user-attachments/assets/fbdcfaa8-a94e-448b-aca1-1ec04a36c203" />


<img width="1082" height="606" alt="Screenshot 2026-08-17 at 22 31 15" src="https://github.com/user-attachments/assets/37eea3a2-da23-41c4-99f7-134651ad9287" />







### KIND cluster for CAPI bootstrap
- see https://github.com/ObrienlabsDev/blog/issues/112 and https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/14
Kind on Lenovo SR250
```
ubuntu@sr250a:~$ kubectl config get-contexts
CURRENT   NAME        CLUSTER     AUTHINFO    NAMESPACE
*         kind-kind   kind-kind   kind-kind   

ubuntu@sr250a:~$ kubectl cluster-info --context kind-kind
Kubernetes control plane is running at https://127.0.0.1:33047
CoreDNS is running at https://127.0.0.1:33047/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.

ubuntu@sr250a:~$ kubectl get nodes
NAME                 STATUS   ROLES           AGE    VERSION
kind-control-plane   Ready    control-plane   6m9s   v1.36.1

ubuntu@sr250a:~$ docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED         STATUS         PORTS                       NAMES
a78307cc6dbc   kindest/node:v1.36.1   "/usr/local/bin/entr…"   6 minutes ago   Up 6 minutes   127.0.0.1:33047->6443/tcp   kind-control-plane
```

## Google Distributed Cloud - Air-gapped Appliance
This is the in-field version of GDC Air-gapped or Google Tactical Edge.

### GDC Air Gapped Appliance - Hardware Component Mapping
https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/resources/architecture

### 5U HPE-EL8000 - In the field GDC AG ruggedized.
See https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/overview#hardware_components

https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/admin/connect-the-device

https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/resources/architecture

- https://www.hpe.com/us/en/collaterals/collateral.a00067727enw.html

<img width="842" height="766" alt="gdc_air_gapped_appliance_front_profile" src="https://github.com/user-attachments/assets/28560cab-1702-4d5c-9db3-251425d7e7e7" />

 Component | Vendor | Model | Alternate 
--- | --- | --- | ---
TOR Switches 25-100G | [Mellanox](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/resources/architecture#physical_network) | [SN2010](https://network.nvidia.com/files/doc-2020/pb-sn2010.pdf) [HPE Storage Switch M-series SN2010M](https://www.hpe.com/us/en/collaterals/collateral.a00043975enw.html) | 
TOR Cisco Switches 100-400G | . | . | 
HSM | | | 
Identity | . | . | .
Storage | NetApp | NetApp ONTAP Select (OTS) | [QNAP TS-433eU-US](https://www.qnap.com/en-ca/product/ts-433eu) 2.5G NAS [QNAP-CSI](https://github.com/qnap-dev/QNAP-CSI-PlugIn) 
Servers | . | . | . 
GPUs | . | . | .
Power Supply | . | . | 
. | . | . | .

see - https://buy.hpe.com/ca/en/compute/edgeline-systems/edgeline-systems/hpe-edgeline-el8000t-converged-edge-system/p/1012828509
specifically the HPE - Edglone E8000 https://wiseit.com.ua/en/hpe-server-dlya-iot/
with rugged case https://ecommerce.ultralifecorporation.com/ECommerce/product/el8000-ca/hpe-el8000-server-travel-case
- https://www.lemondeinformatique.fr/actualites/lire-next2023-google-cloud-muscle-son-infrastructure-pour-l-ia-91415.html

### 6U HPE-EL8000 - GDC Air Gapped Appliance - Next 2023
<img width="1080" height="1342" alt="_edge-cloud-google_next_2023" src="https://github.com/user-attachments/assets/1a352601-d19f-43ad-9808-4c789324a7ec" />



## Networking
400-800Gb/s switches

### GDC Requirements
### GDC Air Gapped Requirements

Operational responsibities include instance installation, operation, infrastructure management, L1/L2 support, SLDC.
All personnel involved with the GDC Air gapped instance must be local - and not remotely accessible by an external client, partner or google team.
The differentiation between Google Distributed Cloud air-gapped and GDC connected - is the operational and SRE aspect - GDC-AG is locally operated and under local SRE.

Therefore, all the operational responsibilities, including facilitating, operating the instances, managing the infrastructure, L1/L2 support cycle, and software lifecycle, need to be done by the Operator.
#### Cgroupsv2
In ubuntu 22.04+ to 24.04 (not 26.04)

#### HSM
Thales K570 - https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/encryption-at-rest#manage-cmeks 

#### PKI

### GDC Data Issues
#### Low to High side data transfer
This includes all of periodic connections to exchange metrics or upload image data or for air gapped - unclass to classified data transfer.
Using a unidirectional data diode is one solution - like the BAE https://www.baesystems.com/en-us/product/data-diode-solution

see the CCCS CDS (Cross Domain Solution) dscussing with Luie - https://www.cyber.gc.ca/en/guidance/cross-domain-solutions-itse80030

### GDC Connected - Hardware Component Mapping
#### Google Distributed Cloud at Next 26 - Sessions
##### BRK1-075: Whats new with Google Distributed Cloud
- https://www.googlecloudevents.com/next-vegas/session/3913111/what's-new-with-google-distributed-cloud?i=BTMfFrY95Iz1H3FLca_yY8ItmKHJHIOm
- https://content-cdn.sessionboard.com/content/XEVm6pmaTZSCTzJOClG9_BRK1-075.pdf

#### BRK2-195: AI at the edge: Transform operations with Google Distributed Cloud
- https://www.googlecloudevents.com/next-vegas/session/3913167/ai-at-the-edge-transform-operations-with-google-distributed-cloud?i=BTMfFrY95Iz1H3FLca_yY8ItmKHJHIOm
- https://content-cdn.sessionboard.com/content/7xG897FQsCh5LUxY3FAJ_BRK2-195.pdf

#### BRK2-194: Build Agentic AI with Gemini and developer platforms on GDC
- https://www.googlecloudevents.com/next-vegas/session/3913076/build-agentic-ai-with-gemini-and-developer-platforms-on-gdc?i=BTMfFrY95Iz1H3FLca_yY8ItmKHJHIOm
- https://content-cdn.sessionboard.com/content/jPZPYqhpSyWclfUi99XU_BRK2-194.pdf
- https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/18

#### Sovereign-ready infrastructure: Architecting workloads for the public sector
- https://content-cdn.sessionboard.com/content/avVUf4YrSzyimc9pcWye_BRK2-193.pdf
- 
#### Google Distributed Cloud at Next 26

- New innovations in Google Distributed Cloud - 20260422 - https://cloud.google.com/blog/topics/hybrid-cloud/google-distributed-cloud-at-next26?e=48754805

<img width="737" height="277" alt="Screenshot 2026-06-23 at 16 12 50" src="https://github.com/user-attachments/assets/23f67071-5820-404e-ac8d-3923f5ae411c" />


At the GCP conference in Las Vegas in April 2026 there were 4 GDC related presentations - however the hardware on the showcase floor was where we could talk directly to GDC personnel and the hardware vendor partners like Dell, Intel, NetApp, Palo Alto and Thales.
<img width="414" height="850" alt="_next_26_gdcc_Screenshot 2026-04-26 at 18 20 10" src="https://github.com/user-attachments/assets/87785c7e-421c-41c0-a077-cf4c5734dcfe" />

 Component | Vendor | Model | Alternate 
--- | --- | --- | ---
TOR Switches 10G | . | . | 
TOR Switches 100-400G | . | . | 
Firewall | Palo Alto | PA-5260<img width="1143" height="325" alt="_next_26_pa_Screenshot 2026-04-26 at 18 23 45" src="https://github.com/user-attachments/assets/19853c04-c9ac-458b-9557-4e2b9c675cda" /> see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | .
Identity | Thales | K570 HSM <img width="1171" height="130" alt="_next_26_thales_Screenshot 2026-04-26 at 18 23 59" src="https://github.com/user-attachments/assets/047f752b-b370-4192-ab17-823a40aca636" />  see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | .
Storage | NetApp | AFF-A250 <img width="1160" height="248" alt="_next_26_netapp_Screenshot 2026-04-26 at 18 23 06" src="https://github.com/user-attachments/assets/dc3f24c0-1367-4cfd-8edc-e059a66c4bd9" /> see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | . 
Servers | HP | <img width="1158" height="646" alt="_next_26_gdcc_servers_Screenshot 2026-04-26 at 18 24 36" src="https://github.com/user-attachments/assets/41d37a4c-c273-4e2d-a31d-269462c04639" />  see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | . 
Servers | HPE | This looks to be HPE related - like the HPE ProLiant DL100 series - https://buy.hpe.com/us/en/compute/rack-servers/proliant-dl100-servers/hpe-proliant-dl145-gen11/p/1014845266  <img width="1134" height="141" alt="_next_26_gdcc_question_Screenshot 2026-04-26 at 18 25 02" src="https://github.com/user-attachments/assets/bd0660dd-1568-4136-8061-acc1f1419357" /> see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | . 
Servers | Dell | At the Intel booth at Next 26 - https://www.dell.com/en-ca/lp/dt/industry-telecom-xr8000 <img width="653" height="506" alt="_next_26_intel_Screenshot 2026-04-26 at 18 27 27" src="https://github.com/user-attachments/assets/607b5c21-95df-4c8e-9303-13a0afdd3a88" /> see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | .
GPUs | . | . | .
Cisco TOR Switches | . | <img width="1189" height="720" alt="_next_26_gdcc_power_Screenshot 2026-04-26 at 18 24 23" src="https://github.com/user-attachments/assets/f33c6a96-e44a-40ad-98a5-4522ce1020bf" /> see [Google Next 2026](https://www.googlecloudevents.com/next-vegas/session-library?_gl=1*m008c6*_up*MQ..*_ga*MjQ2NjIzODc1LjE3OTA1MjA1MTk.*_ga_RZ3F93BX2G*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw*_ga_WH2QY8WWF5*czE3OTA1MjA1MTkkbzEkZzAkdDE3OTA1MjA1MTkkajYwJGwwJGgw&tab=sessions&date=all) | 
. | . | . | .


unknown - possible HP Edgeline - https://www.hpe.com/ca/en/solutions/edge-computing.html - 

### GDC Bare Metal - Hardware Component Mapping

 Component | Vendor | Model | Alternate 
--- | --- | --- | ---
TOR Switches 10G | . | . | 
TOR Switches 100-400G | . | . | 
Identity | . | . | .
Storage | . | . | . 
Servers | . | . | . 
GPUs | . | . | .
Power Supply | . | . | 
Console Concentrator | . | . | .
. | . | . | .


#### GDC-AG connectivity
5 pathways for updates.

Vulnerability signatures

EDR - Incoming Detection and Response updates

Firewall IOC and signature updates

Threat intelligence

Code updates
(including image updates)

#### Operations Suite Infrastucture
OSI or OIRv2 includes ServiceNow

#### Multitenant Organizations
Hardware level isolation with appliance pulg/play into the base 4 to 30 rack GDC
organizations, projects (no folders), tags, kubernetes taints.


### GDC software only for Bare Metal
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/concepts/about-bare-metal

- start with gdc software only for bare metal - bmctl based - https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/try/admin-user-gce-vms
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/config-samples

This GDC software-only for BM is a rebrand of Anthos (Anthos clusters on-prem or bare metal) where on prem CPUs are billed back to the GCP Project.
see 2022 post in https://cloud.google.com/blog/topics/anthos/anthos-on-prem-and-bare-metal-are-now-gdc-virtual


- 
```mermaid
flowchart LR
  reg[("helm charts")] -->|"deploy"| wh["GDC GKE Management Cluster<br/>/based-on Anthos"]
  wh -->|"Intent reconcile loop"| wh
  wh -->|"Policy validated?"| sync["kubectl apply<br/>+ signatures"]
```

#### Anthos BMCTL install
- 20260614 on org obrienlabs.tech from .technology to .old
- https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/3
- https://github.com/GoogleDistributedCloud/GDCBareMetal/tree/main/src/bmctl

```
gcloud services enable anthos.googleapis.com
gcloud services enable gkeonprem.googleapis.com
gcloud container bare-metal admin-clusters query-version-config --location=$ON_PREM_API_REGION 
export BMCTL_VERSION=1.35.0-gke.525

```
# GDC Air Gapped Architecture
## GDC-AG Projects
Project network connectivity is via ProjectNetworkPolicy CRDs - similar to peering (unidirectional)

## GDC-AG Networking
### VPC Flow logs are Kubernetes network policies audit logging
### Load Balancers
ILB - Internal LB
ELB - External LB (check l7) and ingres CRD capability
### DNS
External Authortive server, Internal authorative server, forwarder (check DNS peering?)
## GDC-AG IAM

# GDC DevOps
## GDC API Access

### Cortex APIs
/cortex,  /prometheus /(alert manager) subsets

### HTTP2/gRPC protocol APIs
Vertex AI - use grpcurl via golang.


### GCD Console
### GDC gdcloud CLI
### GDC Kubectl CLI
### GDC Terraform
Terraform can be used to deploy VMs on GDC via the underlying KubeVirt CRD running on the kubernetes cluster
- https://github.com/kubevirt/terraform-provider-kubevirt
- Setting up Terraform on GDC - https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/get-started/terraform
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/terraform
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/configure-terraform
- GCP Terraform Provider - https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/using_list_resources_with_terraform_query
- https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/manifest
- GDC Terraform Provider
- Kubernetes Operator for Terraform - https://developer.hashicorp.com/terraform/cloud-docs/integrations/kubernetes
- 

### TBD: GDC Ansible

# GDC Software
- GDC Air Gapped Services - https://cloud.google.com/terms/gdcag/services
- 
- For reference there is a superset of GCP services in https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison

## Comparison GDC vs GCP Services

Service | Sub Service | GDC | GCP 
--- | --- | --- | ---
Vertex AI | Vision AI/ML | OCR BatchAnnotateFiles, BatchAnnotateImages | OCR, Image, facial, and crop hint recognition
. | . | . | .


## gdcloud commands

 GDC | GCP analogs | OSS sim / L300 source
--- | --- | --- 
admin | . | .
alpha | . | .
appliance | . | .
artifacts | . | .
auth | . | .
clusters | . | .
completion | . | .
components | . | .
config | . | .
database | . | .
help | . | .
iam | . | .
init | . | .
kms | . | .
maintenance (db) | . | . 1552/1198/522208
organizations | . | .
plugin | . | .
storage | . | .
system | . | .
version | . | .
. | . | .

## GDC Software Component Mapping - Airgapped

A large portion of GDC specific functionality is implemented as kubernetes operators against custom resource definitions in KRM - such as the [Network Function Operator - for GDC Connected](https://docs.cloud.google.com/distributed-cloud/connected/latest/docs/network-function).  For example Operators can be implemented to extend the base kubernetes API using the Java Operator SDK - https://github.com/operator-framework/java-operator-sdk - see https://github.com/ObrienlabsDev/blog/issues/189

 Component | Use Case | GCP | GDC  | Spec | OSS | Commercial
--- | --- | --- | --- | --- | --- | ---
Alerts | . | . | . | . | . | .
API Gateway | L7 LB | Apigee | . | GKE dataplane 2 Gateway API (cilium) | Ingress | 
Billing | . | . | . | . | . | .
Configure (maintenance..) | . | . | Configure | . | . | .
Connect Agent (GKE) | anthos fleet registration | . | [Connect Agent](https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/connect-agent) | . | . | .
Database | . | Cloud SQL | DBaaS Database Service (PostgreSQL, oracle byol, AlloyDB Omni | . | . | .
Distributed Database | . | Spanner | Spanner Omni (see [NEXT 26](https://content-cdn.sessionboard.com/content/XEVm6pmaTZSCTzJOClG9_BRK1-075.pdf) <img width="136" height="136" alt="Screenshot 2026-06-23 at 16 04 13" src="https://github.com/user-attachments/assets/13183470-ded4-464b-9ad4-74663b2997ad" /> | . | . | .
DNS | private/public DNS, DNS peering/forwarding | DNS | [DNS](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/dns/dns-overview) Cilium | . | . | .
GKE Cluster Management | . | . | Anthos | . | [CAPI](https://github.com/kubernetes-sigs/cluster-api) | .
Git repos | . | Secure Source Repositories $1k/m or legacy CSR Cloud Source Repositories | GDC? [Gerrit](https://www.gerritcodereview.com/releases-readme.html), [Gitlab](https://about.gitlab.com/platform/) (anything either containerized or via CRD) | . | [Gerrit](https://www.gerritcodereview.com/releases-readme.html) | ADO, Bitbucket, Github, [Gitlab](https://about.gitlab.com/platform/)
Identity/SSO | RBAC / Identity Federation / WIF | . | SAML 2.0 and Fake OIDC <img width="2519" height="1240" alt="Screenshot 2026-06-21 at 18 36 06" src="https://github.com/user-attachments/assets/d9820f00-8644-4f43-b1d9-89e23cd17d0e" /> <img width="955" height="542" alt="Screenshot 2026-06-21 at 18 32 17" src="https://github.com/user-attachments/assets/08aa5821-d624-47b6-8726-0b0dc99cd467" /> and Anthos Identity Service (WIF) | . | KeyCloak | AD (Active Directory), IBM Verify
IDS/IPS | TLS Inspection | Palo Alto NGFW | Palo Alto | . | Falco | .
Ingress | public/private LB | LB, ingress, gateway API | GDC Ingress gateway (is this K8S Gateway API?) | L4/L7 | MetalB | .
IPAM | . | GKE Dataplane V2 (cilium via eBPF - no iptables or kube-proxy | . | . | . | .
KMS | Symmetric/Asymmetric encryption | KMS | KMS | . | OpenSSL | .
Logging | . | Cilium hubble for network flow logs | . | . | ELK | .
Machine Learning | . | Gemini Enterprise Agent Platform - audio file transcription | Vertex AI audio file transcription, Vertex pretrained APIs, Speech-to-text, OCR Vertex AI Workbench | . | . | https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/18
Networking/eBPF/CNI | . | . | [GKE Dataplane 2](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2) | . | Cilium  from Cisco(Isovalent) | . 
Network Logging | . | IPS/IDS logs, VPC Flow Logs (GKE Dataplane V2 (Cilium hubble) | Kubernetes Network Policies Audit Logging | . | . | . 
Observability / Metrics / Time Series | . | . | Prometheus / Grafana (per project) <img width="981" height="985" alt="Screenshot 2026-06-21 at 22 36 25" src="https://github.com/user-attachments/assets/a08c48c9-659c-4058-97bf-3edd6413292f" /> | . | Prometheus / OpenTelemetry, PromQL,  [Open Metrics format](https://prometheus.io/docs/specs/om/open_metrics_spec/), [Cortex](https://cortexmetrics.io/docs/) storage (AlertManager), Loki (Ops and Audit logs instances), Fluentbit | .
Open Policy Agent | . | . | OPA Gatekeeper | . | OPA | . 
Monitoring | Loki spec | . | Grafana (per project) | . | Grafana . 
Meta Monitoring | type of HA for the monitoring stack | . | . | . | . | .
Org Policies | . | . | . | . | Open Policy Agent/Kyverno
Project | . | . | . | . | K8s Namespaces or clusters | .
Quota | . | . | [quota](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/application/ao-user/observe-quota-enforcement) [Billing Reports dashboard](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/billing/track-resource-consumption) | . | . | 
SecOps / EDR | . | . |  Siem (Splunk Enterprise, Grafana) Vuln (Tenable Security Center and Nessus(CVE scanning), Burp Suite) Endpoint EDP (Defender, ClamAV) SOAR (ServiceNow, GitLab)  note: Trellix HX is older OIC| . | . | .
Service Mesh | . | . | . | . | Istio | .
Storage | PVC/Block | . | NetApp [StorageGRID](https://docs.netapp.com/us-en/storagegrid/primer/), [Cortex](https://cortexmetrics.io/docs/) storage | . | . | [GCNV](https://cloud.google.com/netapp-volumes?hl=en) [Symcloud](https://symphony.rakuten.com/telecom-cloud/cloud-native-storage) [NetApp Trident](https://github.com/NetApp/Trident)
Service | . | . | ServiceNow (check PagerDuty integration) | . | . | .
Terraform IaC | . | . | yes but KRM is the primary IaC| . | . | .
VM virtualization | VMs on Kubernetes | GCE | GDC VM Manager <img width="1880" height="702" alt="Screenshot 2026-06-21 at 22 32 35" src="https://github.com/user-attachments/assets/39546184-cc6d-4956-8344-e1d3ae71fbeb" /> <img width="1156" height="467" alt="Screenshot 2026-06-21 at 22 16 50" src="https://github.com/user-attachments/assets/2fbba3da-3357-4c20-aafd-944630c951db" /> [N2](https://docs.cloud.google.com/compute/docs/general-purpose-machines#n2_series), N3, [A4](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#a4-machine-type), [M2](https://docs.cloud.google.com/compute/docs/memory-optimized-machines#m2_series), [M3](https://docs.cloud.google.com/compute/docs/memory-optimized-machines#m3_series) | . | [KubeVirt](https://kubevirt.io/) | .
VM APT and RPM package management | . | . | yes | . | . | .
. | . | . | . | . | . | .

ServiceNow uses MariaDB under the covers.
SecOps uses Gitlab and ServiceNow.


Gemini Enterprise (formerly VertexAI) - translate, speech-to-text, workbench
postgreSQL (check alloyDB Omni), Oracle byod

## Gemini Enterprise
Gemini Enterprise models will run locally on GDC - see https://docs.cloud.google.com/distributed-cloud/gemini-on-gdcc/latest/docs/requirements#hardware
- see https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/18

## CAPI - Cluster API
- https://github.com/kubernetes-sigs/cluster-api
CAPI is used under the covers by Anthos via the organization admin cluster in the case of GDC

## Identity
GDC provides only predifined roles.  The Fake OIDC provider has preloaded fake identities and associated JWT tokens.
GDC Authorization uses Kubernetes Identities via RBAC

## Kubernetes
### GDC Namespaces

Namespace | Use Cases | notes
--- | --- | --- 
gpc-system | . | .
obs-system | . | .
infra-obs-obs-system | . | verify
platform-obs-obs-system | . | verify
. | . | .

### GDC Special Projects

Namespace | Project | Use Cases | Headers | Storage | notes
--- | --- | --- | --- | --- | ---
. | Infra-obs | IO personna infra scopped logs/metrics | x-scope-orgIDinfraOBS. | PV then Cortex .
. | Platform-obs | PA personna org scopped logs/metrics |  | PV then Cortex | .

### GDC Organization and Platform Deployments

Namespace | Deployment | Use Cases | notes
--- | --- | --- | ---
gpc-system | . | . | .
obs-system | grafana (obs) | . | .

### GDC Custom Resource Definitions
There are CRDs that implement analogs of traditional GCP operations specific to GDC via KRM.
found/reading https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/apis/service-api-overview

CRD group | API | notes
--- | --- | --- 
Alloy DB omni | . | .
Artifact Registry / Harbor | . | .
Backup | . | .
billing | . | .
cluster | . | .
hsm | . | .
iam | . | .
ipam | . | <img width="834" height="506" alt="Screenshot 2026-07-07 at 00 29 56" src="https://github.com/user-attachments/assets/a11d31f7-87f4-442b-abf7-d4cdd7587597" /> https://partner.skills.google/paths/1681/course_templates/1034/video/519978
kms | . | .
maintenancewindow | . | Verify
marketplace | . | .
monitoring | . | .
networking | . | MonitoringRule
nodeUpgrade | . | .
logging | . | audit logs pulled node file system (DaemonSet), operational and audit logs - user project logs and user workload logs - stored on WORM bucket 1y+
Org policies | . | .
pki | . | .
Resource mAnager | . | .
Storage | . | [NetApp Trident](https://github.com/NetApp/Trident)
upgrade | . | .
Vertex AI | . | .
VM Manager | . | .
. | . | .
. | . | .
MontoringTarget | . | .
NodeUpgrade | . | .
ProjectNetworkPolicy | cross project peering | is it transitive? no
? | Node Maintenance | type of node role for kubernetes upgrades which include unscheduling nodes.
OrganizationNetworkPolicy | . | .
VirtualMachineBackupPlanTemplate | . | .
[VirtualMachineBackupRequest](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform-application/pa-ao-operations/vm-backup/backup-plans/manage-backups#kubectl_1) | VMs | .
VirtualMachineRestoreRequest | . | ```kubectl get virtualmachine.virtualmachine.gdc.goog -n PROJECT```
. | . | VMNetworkPolicy (see k8s workloads as well)
. | . | .

### GDC Kubernetes APIs
Storage Classes (ReadWriteMany and ReadWriteOnce)
### GDC Kubernetes and Project relations
Kubernetes clusters in GDC can be 1:n (1 to many) n:m (many to many) or n:1 (many to 1) for project to cluster mappings. 
Limits are 16 user clusters per org with 42 nodes per user cluster - for a total of 640 + 32 = 672 nodes per org.


## KubeVirt
- https://kubevirt.io/
KubeVirt is used ther the cover by VM Manager - https://docs.cloud.google.com/distributed-cloud/connected/latest/docs/virtual-machines

## Logging Sources
- Kubernetes API
- Hubble via Cilium CSI as part of GKE dataplane V2
- Istio
- Harbor
- Cluster VMs
- deployments
- 
## Storage
### Cortex
- Prometheus for metrics and time series, and Loki for logs storage

### NetApp
- [GCNV](https://cloud.google.com/netapp-volumes?hl=en)
- https://github.com/ObrienlabsDev/blog/issues/183
- https://docs.netapp.com/us-en/storagegrid/primer/
- [NetApp Trident](https://github.com/NetApp/Trident)
- Alternate [QNAP TS-433eU-US](https://www.qnap.com/en-ca/product/ts-433eu) 2.5G NAS [QNAP-CSI](https://github.com/qnap-dev/QNAP-CSI-PlugIn) 
- 
### Rakuten
- Symcloud Storage is used by GDC - https://symphony.rakuten.com/telecom-cloud/cloud-native-storage
- https://docs.cloud.google.com/distributed-cloud/connected/latest/docs/virtual-machines#configure_symcloud_storage
- https://docs.cloud.google.com/distributed-cloud/connected/latest/docs/storage
- 
### Harbor
- https://goharbor.io/
- 
## Openstack

## Open Nebula
- Open Nebula - https://en.wikipedia.org/wiki/OpenNebula


# Personas
From GDC L300 - Physical Networking - https://partner.skills.google/paths/1681/course_templates/1034/video/519975

<img width="933" height="436" alt="Screenshot 2026-07-06 at 13 01 05" src="https://github.com/user-attachments/assets/56499ed9-f63d-458a-95c6-85c583b19792" />

## Infrastructure Operations
## Platform Administrator
## Application Operator

# GDC - Helm Simulation
## Helm Charts

Chart | Site | notes
--- | --- | ---
Cortex | . | (AlertManager)
Fluentbit sidecar | . | . 
Cilium | . | .
Git | [GitLab](https://docs.gitlab.com/install/install_methods/#helm-chart) | .
Grafana | . | per project
KeyCloak | . | .
Loki | . | LogQL
Open Policy Agent | . | .
Prometheus | . | PromQL
. | . | .

# GDC Simulation

## GDC Base Hardware Simulation
### Personal GDC Rack

Based around 3 servers (32g SR250, 64g m90q and 16g Intel mac mini), an Opengear 7248 console concentrator and a 4 HD QNAP NAS rack - with associated older Cisco 3850 switches/routers and new 10G TPLink switches/routers.
I am missing a Palo Alto firewall and Microchip NTP server

<img width="1779" height="588" alt="Screenshot 2026-08-03 at 22 55 53" src="https://github.com/user-attachments/assets/5ec04105-15ae-43c3-af2b-7e4dad54b0d7" />

<img width="537" height="943" alt="Screenshot 2026-08-03 at 22 53 40" src="https://github.com/user-attachments/assets/e103c3c4-f51e-4861-9d45-f25b719592b0" />

<img width="569" height="1012" alt="Screenshot 2026-08-17 at 22 26 31" src="https://github.com/user-attachments/assets/df8eafa6-a3c0-41ab-b749-ba31accdc969" />

### GDC - Virtulized Hardware Simulation
#### GDC via Microsoft Hyper-V
https://github.com/ObrienlabsDev/blog/issues/59

We are deferring to Hyperv on windows OS machines primarily because VMWare no longer does nested virtualization on 13 and 14 generation Intel chips.  HyperV is also a pseudo level 1 hypervisor over level 2 for workstation.  The best scenario is to install ubuntu directly on intel hardware - like the Lenovo SR250 blade, however the p1gen6 provides for a portable cluster on 1 machine.

Spin up 3 generation 2 VMs on either a 128g 14900k desktop or a Lenovo P1gen6 96g laptop.  Make sure to disable secure boot when initially installing ubuntu.  Add an external network via one of the wired ethernet controllers by first creating a reference in virtual switch manager.

https://ubuntu.com/download/desktop or https://ubuntu.com/download/server

AFter creating the VMs, attach to the ext network and disable secure boot in order to allow boot from the ISO.

Add a new SCSI network adapter for "ext"

<img width="1257" height="965" alt="image" src="https://github.com/user-attachments/assets/a23d80a8-424d-46c7-b9c4-0ed3f3516bac" />

Now, there may be an issue running without secure boot once we get into bmctl - for now the bios settings disallow it.

<img width="1614" height="705" alt="image" src="https://github.com/user-attachments/assets/3a92e5ca-1e77-419c-85eb-68543ef76de4" />

Add net-tools and openssh-server
```
sudo apt install net-tools
sudo apt install openssh-server -y

```

#### GDC via VMWare Workstation

#### GDC via VMWare Fusion
Not really applicable except for generic kubernetes clusters as GDC binaries are only in Intel CPU format not ARMv64

### GDC - Bare Metal - Simulated Local Rack

### GDC Bare Metal - Official Google config samples
https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/config-samples

<img width="679" height="966" alt="_gdc_simulated_rackScreenshot 2026-04-30 at 12 30 20" src="https://github.com/user-attachments/assets/5ce286da-5c5e-4327-9360-888a6153c2e8" />

#### Dell 7010 micro PCs ad GDC Simulators
see - https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/25
Reboot the pc and select the usb drive with Ubuntu 24.04.5 LTS server as the ISO
```
systemctl reboot --firmware-setup
```
Follow the instructions in https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/minimal-infrastructure


#### Lenovo m90q tiny PCs as GDC Simulators
- reimaged with Ubuntu or Rocky Linux - https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M90q_Gen_6/ThinkCentre_M90q_Gen_6_Spec.PDF

#### Lenovo BMC Rack Servers as GDC Simulators
- https://lenovopress.lenovo.com/lp1802-thinksystem-sr250-v3-server
- https://www.lenovo.com/ca/lenovopro/en/p/servers-storage/servers/racks/thinksystem-sr250-v3-rack-server/7dcla053na
- https://vmware.lenovo.com/content/recipe/SR250%20V3-Raptor%20lake-ESXi9.0.html
- https://serverproven.lenovo.com/
- https://lenovopress.lenovo.com/lp1215.pdf#:~:text=Lenovo%20has%20certified%20the%20ThinkAgile%20VX%20solution,an%20Anthos%20Ready%20virtualized%20platform%2C%20with%20bare%2Dmetal

#### Lenovo SR250 V3 Rack Server
Lenovo Intel Xeon 6325P blades are cost effective for GDC simulation and include a secondary management CPU/Software stack for configuraiton - lead time is 30 days for shipping.
The following SR250 V3 server can run either Redhat or Ubuntu.

After post shipping diagnostics and setup...
<img width="1254" height="942" alt="Screenshot 2026-03-29 at 20 23 00" src="https://github.com/user-attachments/assets/d9c38913-ae43-408c-bb3d-e065b53b0784" />

The blades can be installed to a standard 19 inch rack in 1U slots and connected to top of rack switches/routers along with separate redundant power sources.
<img width="1485" height="849" alt="Screenshot 2026-03-29 at 20 00 20" src="https://github.com/user-attachments/assets/b3d52b15-0e7c-49e3-8fb6-5ed290194c87" />

For smaller rack depths such as 24 inches - the supplied lenovo specific extendable rails must be replaced with fixed 3rd party rails.
<img width="2052" height="299" alt="Screenshot 2026-03-29 at 21 09 48" src="https://github.com/user-attachments/assets/b06025e4-1298-4761-83a6-88a0aec4a9a2" />

SR250 V3 noise levels - https://youtu.be/E6iNi3QMMcE

### Dell PowerEdge R640 Rack Servers as GDC Simulators
with iDRAC 9 - https://www.dell.com/support/manuals/en-us/poweredge-r640/per640_ism_pub/right-control-panel-view?guid=guid-f4e157d9-f6b9-43fa-8150-8b236fad2a20&lang=en-us

### Dell PowerEdge R260 Rack Servers as GDC Simulators
- https://www.dell.com/en-ca/shop/servers-storage-and-networking/poweredge-r260/spd/poweredge-r260/pe_r260_tm_vi_vp_sb
- https://www.delltechnologies.com/assetlink/doc/en-us/poweredge-rack-quick-reference-guide-en-dl1lsje-original.pdf
- https://gfx3.senetic.com/akeneo-catalog/a/9/b/d/a9bd7dee0928db53fc2f97c515fbf67a89ab8345_1763587_C26KK_icecat_multimedia_manual_pdf_1_en_GB.pdf

#### TOR Networking
Currently using TPLink 10gbps rack switches and routers.

### Kubernetes Installation
- https://github.com/ObrienlabsDev/blog/wiki/Kubernetes
#### docker desktop
- single node with storage provisioner - only for testing out images and helm charts locally
### kubeadm
- https://github.com/ObrienlabsDev/blog/issues/50
- https://github.com/ObrienlabsDev/blog/issues/54
#### minikube
#### microk8s
#### GCP GKE
- https://docs.cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2 on top of Cilium

##### GKE GPU Workloads
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/application/ao-user/containers/deploy-gpu-container-workloads
- 
#### Rancher RKE2 / K3S

##### VM test install
It has been a while since Rancher 1.6 and RKE1.
tracking via https://github.com/GoogleDistributedCloud/GDCBareMetal/issues/6

https://docs.rke2.io/install/quickstart

```
root@ubuntuvm01:/var/lib/rancher/rke2/bin# history
    1  curl -sfL https://get.rke2.io | sh -
    2  systemctl enable rke2-server.service
    3  systemctl start rke2-server.service
root@ubuntuvm01:/var/lib/rancher/rke2/bin# journalctl -u rke2-server
```

# Development
## GDC Provided Developer tools
- Istio Mesh routing? check on Istio service mesh for mTLS, ZTA, 
- Prometheus
- Grafana

- 
# DevOps
## Server Setup
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads

## GKE Enterprise (Anthos) for GDC Bare Metal
see https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/try/admin-user-gce-vms
Creating a GKE cluster on Bare Metal https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/install-prep or Distributed Cloud Edge https://docs.cloud.google.com/distributed-cloud/connected/latest/docs/clusters

<img width="1201" height="839" alt="Screenshot 2026-05-07 at 11 35 52" src="https://github.com/user-attachments/assets/32f13055-02d5-4124-8753-3ddfb65d8c86" />

Make sure to increase default quotas before running the 5 vm script - and don't use northamerica-northeast1 (montreal - it is at capacity)
```
| NAME             | DIMENSIONS | REGION | REQUESTED LIMIT | APPROVED LIMIT |
+------------------+------------+--------+-----------------+----------------+
| CPUS_ALL_REGIONS |            | GLOBAL |              64 |             64 |
| SSD_TOTAL_GB | region=northamerica-northeast2 | northamerica-northeast2 |            1000 |           1000 |
```
<img width="1927" height="252" alt="Screenshot 2026-06-14 at 20 25 06" src="https://github.com/user-attachments/assets/1a0ec381-6aad-4955-b2ca-25a9d3c3d2f5" />


<img width="1964" height="485" alt="Screenshot 2026-06-14 at 20 22 04" src="https://github.com/user-attachments/assets/92064424-1130-4a6d-a828-0790c2715ef9" />

VxLan (or Geneve - https://docs.cilium.io/en/latest/glossary/#term-Geneve) encapsulation over UDP is the default routing mode for Cilium - https://docs.cilium.io/en/latest/network/concepts/routing/
```
|---------------------------------------------------------------------------------------------------------|
| VM Name               | L2 Network IP (VxLAN) | INFO                                                    |
|---------------------------------------------------------------------------------------------------------|
| abm-admin-cluster-cp  | 10.200.0.3            | 🌟 Ready for use as control plane for the admin cluster |
| abm-user-cluster-cp   | 10.200.0.4            | 🌟 Ready for use as control plane for the user cluster  |
| abm-user-cluster-w1   | 10.200.0.5            | 🌟 Ready for use as worker for the user cluster         |
| abm-user-cluster-w2   | 10.200.0.6            | 🌟 Ready for use as worker for the user cluster         |
|---------------------------------------------------------------------------------------------------------|
```
## CICD
Git and build containers on GDC may differ from normal GCP public where Cloud Build, CSR, SSR or SaaS providers like ADO, Github Actions are used.
Essentially anything that can be containerized or have a CRD developed around can be used for git storage and build systems 
### Hardened Container Images
- https://images.chainguard.dev/directory/image/jdk-fips/versions

# Design Issues
## DI00: Differences between Hardware level 3.0 in 2024H1 and 2026H1
### OIRv2 
Optical Interconnect Rack V2 differences from V1
### CIQ - Customer Intake Questionaire
- https://docs.cloud.google.com/distributed-cloud/connected/1.12.0/docs/order
### OIQ - 
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/plan-ip-architecture

## DI01: Meta Monitoring Stack
The monitoring stack itself must me monitored

## DI02: Use of Persistent Volumes on monitoring stack startup - manual IS override required
PV sizes are limited - to 20Gb (verify).  Loki and Cortex use PVs on bootstrap - this must be modified to use Object Storage via NetApp StorageGRID.  As of 202606 this is a manual process that must be automated on cluster startup (TODO: verify which cluster or every cluster down to user clusters)

https://partner.skills.google/paths/1552/course_templates/1193/video/522176

# Use Cases
- https://github.com/ObrienlabsDev/drone-streaming-extraction?tab=readme-ov-file
- https://github.com/ObrienlabsDev/blog/wiki/Drone-Streaming-Extraction
  
# Issues
- https://github.com/ObrienlabsDev/blog/issues/174

# GCP Documentation
- For reference - GCP services superset - https://cloud.google.com/terms/services?hl=en
# GDC Documentation
- https://docs.cloud.google.com/distributed-cloud/docs
- https://cloud.google.com/distributed-cloud?hl=en
- See [VM Runtime](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vm-runtime/enable-disable) (wraps Redhat [KubeVirt)](https://kubevirt.io/) https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vm-runtime/enable-disable
- GDC Software only - bare metal https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/concepts/about-bare-metal
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/try/admin-user-gce-vms


## GDC Documentation - Air Gapped
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/overview
- https://cloud.google.com/blog/topics/hybrid-cloud/using-gdc-sandbox-to-emulate-air-gapped-environments
- GDC Sandbox https://docs.cloud.google.com/distributed-cloud/sandbox/latest
- GDC Air-gapped https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/overview
- https://cloud.google.com/terms/gdcag/services
- GDC Air Gapped - Kubernetes Shared Clusters (organization scope) - https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/clusters
- 
## GDC Documentation - Data Sheets
- https://services.google.com/fh/files/misc/google_distributed_cloud_datasheets_all.pdf
- - GDC Air Gapped - Platform - https://services.google.com/fh/files/misc/gdc_air-gapped_racks_platform_datasheet.pdf
-  - GDC Air Gapped - IaaS - https://services.google.com/fh/files/misc/gdc_air-gapped_racks_iaas_datasheet.pdf
-  - GDC Air Gapped - PaaS - https://services.google.com/fh/files/misc/gdc_air-gapped_racks_paas_datasheet.pdf
-  - GDC Air Gapped - Storage - https://services.google.com/fh/files/misc/gdc_air-gapped_racks_storage_services_product_datasheet.pdf
-  - GDC Software Only - https://services.google.com/fh/files/misc/gdc_software_only_product_datasheet.pdf

# Training
## GCD - Google Cloud Dedicated - EU only
GCD is of interest and alignment - but we are concentrating on GDC here in Canada
- from Partner training resources - https://docs.google.com/presentation/d/1yMnrHQLwZZOQ0RE38eq62vqYa8POEo9qz2skigDTEZ8/edit?slide=id.SLIDES_API797965251_5462#slide=id.SLIDES_API797965251_5462
- https://rsvp.withgoogle.com/events/partner-learning/sovereign - https://drive.google.com/file/d/1003b5ehP5E1-5uCAyWryEOJQwc1FxMOK/edit
- https://partner.skills.google/course_templates/1710 and https://partner.skills.google/course_templates/1708
- 
## GDC - Google Distibuted Cloud Training
- https://partner.skills.google/catalog?keywords=GDC
## GDC Training - Example Sequence
Get yourself a skillsboost subscription via Google Developer Premium or use your partner training subscription.

### GDC Connected
- https://partner.skills.google/paths/1682?catalog_rank=%7B%22rank%22%3A1%2C%22num_filters%22%3A1%2C%22has_search%22%3Atrue%7D&search_id=86660049
- Google Distributed Cloud Introduction - https://partner.skills.google/paths/1682
- Google Distributed Cloud Connected L200 - 8h - https://partner.skills.google/paths/1682/course_templates/1129
- Google Distributed Cloud Connected L300 - 4h - https://partner.skills.google/paths/1682/course_templates/1128
- SecOps on GDC for Tier 3 Analysts - https://partner.skills.google/course_templates/1197?catalog_rank=%7B%22rank%22%3A7%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&search_id=86659311

### GDC Air-gapped
Note: as of July 2026 - the partner L300 GDC Air Gapped training is still at Hardware 3.0 released around Feb 2024. For GDC Connected - we are at GDC Hardware 4.0
The exams are a bit like certification exams - you need 80% and have a limited set of tries (5) - if you launch the test without any interaction - this counts as 1 attempt (attempt 2-5 is blocked by 48-72h gaps

- (NOTE: Partner specific content) - Google Distributed Cloud Air-gapped Introduction - https://partner.skills.google/paths/1681/course_templates/1035 (non-partner link - https://partner.skills.google/paths/1552)
- overall GDC air-gapped (only for partner sales) - https://partner.skills.google/paths/1681?catalog_rank=%7B%22rank%22%3A2%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&search_id=86659706
- GDC air-gapped Practitioner - 6h - https://partner.skills.google/paths/1552?catalog_rank=%7B%22rank%22%3A3%2C%22num_filters%22%3A1%2C%22has_search%22%3Atrue%7D&search_id=86660079
- - gdcloud cli demo - IAM predefined roles - https://partner.skills.google/paths/1552/course_templates/1192/video/521958
- - Demo 1: GUI Create a user and create a project - https://partner.skills.google/paths/1552/course_templates/1192/video/521963
- - Demo 3: VM Creation - https://partner.skills.google/paths/1552/course_templates/1192/video/521970
- - course 2 of 3 - K8S clusters / Node Pools - https://partner.skills.google/paths/1552/course_templates/1198/video/522193
  - Node Pool upgrade - https://partner.skills.google/paths/1552/course_templates/1193/video/522170
- - Networking https://partner.skills.google/paths/1552/course_templates/1198/video/522212
- - KMS Symmetric keys - https://partner.skills.google/paths/1552/course_templates/1198/video/522222
- - KMS Asymmetric keys - https://partner.skills.google/paths/1552/course_templates/1198/video/522223
- - GDC-AG practitioner - air gapped - compute/network/storage notes: https://storage.googleapis.com/cloud-training/T-GDCPR-I/course%202/On-Demand%20C2%20M1_%20Kubernetes%20in%20GDC%20air-gapped%20.pdf
- 
- (Note: Partner specific content) - Google Distributed Cloud Air-gapped L200 - 8h - https://partner.skills.google/paths/1681/course_templates/1033 (no non-partner access)
- Google Distributed Cloud Air-gapped L300 - 12 - https://partner.skills.google/paths/1681/course_templates/1034 (same partner link for non-partner)
- - architecture - https://partner.skills.google/paths/1681/course_templates/1034/video/519991

- Note for non-partner - the L200 GDC Air-gapped course is N/A
https://partner.skills.google/paths/1681?catalog_rank=%7B%22rank%22%3A2%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&search_id=89628698

<img width="1860" height="1087" alt="Screenshot 2026-06-19 at 11 43 35" src="https://github.com/user-attachments/assets/90b06027-4fd1-4864-8de8-f29a6ddd4080" />

### Partner Delivery Readiness Portal
Go over specific course and labs for CEPF L300 certifications specific to GDC and associated services (GKE, LLM training/RAG ...) - https://delivery-readiness-portal.cloud.google/app/gcp-projects/manage-dri-attribute
For example the LLM evaluation on GKE using L4s (these are close to the google specific L300 labs except 2h instead of the normal 10h timeline, max 3 tries without VP reset and complexity (80% pass rate required) - https://partner.skills.google/course_templates/1720

## CEPF labs
These are the CE labs that have a maxiumum of 3 tries, are timed at 2-10 hours and only available via specific account RBAC.  I would recommend pre-automating the labs using at least gcloud IaC first before using up one attempt. 80% is required as usual.
GPU Bencharking for Inference - GKE Node pools - https://partner.skills.google/course_templates/1720/labs/629704 and https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/application/ao-user/containers/deploy-gpu-container-workloads

### Workarounds for GDC training specific to partner logins
I am a GCP partner so I have access to all the L200/L300 GDC training (paths 1681/1033), however if you are in the middle of attaining partner status or do not yet have a login from your org - some of the content is available without a partner login - for example the L300 air gapped training (paths 1681/1034) does not need a partner login.
Some of the partner content (paths 1681/1035 is searchable in non partner skillsboost such as the air gapped introduction (paths 1552).
Another option is to get the youtube URL (bottom right corner) for each course video (this will not solve the section and module tests and credit for the course - but are a workaround).  You will need a correlation of course videos.
For example the L200 GDC Air-Gapped course is only available to partners - however the following intro to start is available on generic youtube.

https://partner.skills.google/paths/1681/course_templates/1033/video/523528 = https://www.youtube.com/watch?v=sVsdfqV5-7g

### Become a GCP Partner
- https://partners.cloud.google.com/learn
- or ask for a request to join an existing company


## Training Deprecation
Some of the GDC training is 1 to 2 years old.  There are sections that are older than 2023 such as the reference to spinnaker CICD which is no longer used at Google.
I would recommend prioritizing the documentation over the training - as GDC and GCP documentation are regularly updated.
- https://partner.skills.google/paths/1552/course_templates/1193/video/522163 = https://www.youtube.com/watch?v=uH1Y9kQyfOs @ 4:16

# Repositories
- https://github.com/GoogleCloudPlatform/gdc-ag from Brett T. sandbox simulator
- 
# Links
- https://cloud.google.com/blog/topics/hybrid-cloud/using-gdc-sandbox-to-emulate-air-gapped-environments
-  GDC on bare metal - https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads
-  Official Google GDC config samples for bare metal - https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/config-samples
- https://www.supermicro.com/en/solutions/google-distributed-cloud-virtual
- https://cloud.google.com/blog/products/infrastructure-modernization/google-distributed-cloud-edge-appliance-use-cases/
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/try/admin-user-gce-vms
- https://www.datacenterdynamics.com/en/news/google-makes-distributed-cloud-edge-hardware-generally-available/
- https://cloud.google.com/blog/products/infrastructure-modernization/google-distributed-cloud-edge-appliance-use-cases/
- GDC Edge Appliance is deprecated - https://docs.cloud.google.com/distributed-cloud/edge-appliance/deprecated-notice
- https://docs.cloud.google.com/distributed-cloud/sandbox/latest
- - https://cloud.google.com/customers/rubin-observatory
- https://cloud.google.com/gov/federal-defense-and-intel

- https://github.com/ObrienlabsDev/secure-private-data-center
- https://github.com/ObrienlabsDev/blog/blob/main/google-distributed-cloud.md
- L300 Anthos Migration notes - https://github.com/ObrienlabsDev/gcp-infrastructure-as-code/issues/22
- https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vm-runtime/enable-disable
- https://partner.skills.google/catalog?keywords=GDC
- https://cloud.google.com/customers/rubin-observatory
- Spanner Omni for GDC Airgapped - Next 2026 BRK1-075 - https://content-cdn.sessionboard.com/content/XEVm6pmaTZSCTzJOClG9_BRK1-075.pdf
- Feb 2026 - blog networking - https://cloud.google.com/blog/products/networking/google-distributed-cloud-gdc-air-gapped-1-15-networking

# Errors
- https://partner.skills.google/paths/1552/course_templates/1193/video/522174 3:35 obs bs system
- alto to Palo Alto in https://partner.skills.google/paths/1681/course_templates/1034/video/519973 1:37

# Private Cloud: PaaS Kubernetes stack with IaaS provisioning - HA and DR
- https://github.com/ObrienlabsDev/blog/blob/main/google-distributed-cloud.md
- https://github.com/ObrienlabsDev/blog/blob/main/private-cloud.md
- https://github.com/ObrienlabsDev/secure-private-data-center
- https://github.com/ObrienlabsDev/blog/issues/172
- https://github.com/ObrienlabsDev/blog/issues/137
- https://github.com/ObrienlabsDev/blog/issues/171
- https://github.com/ObrienlabsDev/blog/issues/170
- https://github.com/ObrienlabsDev/blog/issues/163
- https://github.com/ObrienlabsDev/blog/issues/174
- Google internal-only L300 Anthos Migration notes - https://github.com/ObrienlabsDev/gcp-infrastructure-as-code/issues/22

# Finances / FinOps
## GDC Costs
### GDC virtual
25k/m
### GDC connected
35/m per vCPU - min 96 vCPU


### Anthos credit
Can we use this one time credit
```
Trial for google/anthos.googleapis.com Expired	$1,025.01 f3c....bafc7 Following SKUs. Anthos (Google Cloud) (services/9186-F79E-3871/skus/03CC-5250-7F51) Anthos (Azure) (services/9186-F79E-3871/skus/688E-3D16-399E) January 24, 2022
```

## GKE Costs
GKE control planes are per cluster (regardless of size) - at $0.1/hr - with free credits of 74.4 allocated for a single cluster (autopilot or zonal) - https://cloud.google.com/kubernetes-engine/pricing

### Anthos Costs
Anthos has a one time credit of 1000US - getting details for new accounts.
<img width="910" height="43" alt="Screenshot 2026-03-31 at 16 17 50" src="https://github.com/user-attachments/assets/9b7dfaef-3bc3-404e-93c9-5338951201d2" />

# Compatabiiity
## Ubuntu Certified
Details around various hardware configurations that support Ubuntu.
https://ubuntu.com/certified

### QSFP56 NVIDIA DGX Spark
- https://ca.store.ui.com/ca/en/category/switching-enterprise/collections/enterprise-campus-24/products/ecs-24s-poe

### Dell PowerEdge R260
- https://www.dell.com/en-ca/shop/dell-poweredge-servers/sr/servers/rack?sortBy=price-ascending&appliedRefinements=35985&_gl=1*16moe3p*_up*MQ..&gclid=CjwKCAjwtvvPBhBuEiwAPMijr4DAm7iLn8rjPO24RTsdAkH_53xFtGjcAbJcx_-pgi34XR4-thi6YhoCM7oQAvD_BwE&gclsrc=aw.ds&gbraid=0AAAAACgY6lZxjQ18crNQ2Cp3NDUusWTtj
- https://www.dell.com/en-ca/shop/servers-storage-and-networking/poweredge-r260/spd/poweredge-r260/pe_r260_tm_vi_vp_sb
- 
### Lenovo SR250 V3
- https://lenovopress.lenovo.com/lp1802-thinksystem-sr250-v3-server (acoustics - https://pubs.lenovo.com/uefi_xeon_4th/operating_modes)
- https://datacentersupport.lenovo.com/ca/en/products/servers/thinksystem/sr250v3/7dcl/downloads/driver-list/
- https://pubs.lenovo.com/sr250-v3/sr250_v3_user_guide.pdf
- https://pubs.lenovo.com/sr150/thinksystem_toolless_friction_rail_v2.pdf
- Ubuntu 24 ready - https://lenovopress.lenovo.com/osig#server_families=thinksystem&servers=sr250-v3-xeon-6300-7dcm-7dcl&os_families=ubuntu-server&os_versions=ubuntu-24&support=all&availability=available&form_factors=rack-1u-1s
- https://lenovopress.lenovo.com/lp1802.pdf
- https://lenovopress.lenovo.com/lp1288-thinksystem-raid-adapter-and-hba-reference
- 

### SFP28
- https://ca.store.ui.com/ca/en/category/switching-professional-max-xg/products/usw-pro-xg-24

# Operational Testing
## DR: Disaster Recovery
SLA/SLO/SLIs

## HA Testing

## Failure Testing
- data corruption
- exponential backoff, circuit breaker
- power failures
- pod OOM killed (memory limit)

# SRE Run Books

# Frameworks
## Open Source Frameworks / Specifications

- Cilium
- [Cortex](https://cortexmetrics.io/docs/) storage
- Fluentbit
- Grafana
- Loki (LogQL)
- Prometheus - https://prometheus.io/docs/specs/om/open_metrics_spec/

## Commercial Source
- Siem (Splunk(Cisco) Enterprise, Grafana)
- Vulnerability Management (Tenable Nessus (CVE scanning) and security suite, Burp Suite)
- Endpoint Detection and Response EDR (Defender, ClamAV, Trellix)
- Security Orchestration Automated Response SOAR via SecOps (ServiceNow, GitLab)



## Private and Mirrored Repositories

## PSPF
- Australia - https://www.protectivesecurity.gov.au/

## ISM
## Essential Eight

# Partner Companies 
## Cisco
## Cisco 1G switches
- https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-3850-series-switches/datasheet_c78-720918.html
- 
## Cisco 10G switches

## Cisco 400G switches
- https://www.cisco.com/site/us/en/products/networking/cloud-networking-switches/400g-switches/index.html
- https://www.cisco.com/c/en/us/support/switches/nexus-9332d-gx2b-switch/model.html
- https://www.cisco.com/c/en/us/support/switches/nexus-9364d-gx2a-switch/model.html
- https://www.cisco.com/c/en/us/support/switches/nexus-9336c-fx2-switch/model.html
- https://www.cisco.com/c/en/us/support/switches/nexus-9348gc-fxp-switch/model.html
- https://www.cisco.com/c/en/us/support/switches/nexus-93180yc-fx-switch/model.html
- https://www.cisco.com/c/en/us/support/switches/nexus-93180yc-fx3-switch/model.html
## Cisco 800G switches
- https://www.cisco.com/site/us/en/products/networking/cloud-networking-switches/400g-switches/index.html#accordion-686858bf93-item-948e007e63

## Cirrascale for Gemini GDC deployment
- https://www.cirrascale.com/

## HPE
- Open Network Install Environment - https://www.shi.com/product/32772671/HPE-Altoline-6941-32QSFP-x86-ONIE-AC-Front-to-Back-Switch

## Opengear
- Console port concentrators
- IM7248-2-DAC console/infrastructure manager - https://www.kvm-switches-online.com/im7248-2-dac-us.html
- CM8000 https://opengear.com/products/cm8000-console-manager/

## Microchip

## Palo Alto
- PA-3410 - https://www.paloguard.com/firewall-pa-3410.asp
- PA-5260
- PA-5420 - https://docs.paloaltonetworks.com/hardware/pa-5400-hardware-reference/pa-5400-series-firewall-overview
- PA-500 - https://docs.paloaltonetworks.com/hardware/pa-500-hardware-reference/pa-500-series-firewall-overview
- PA-850 - https://www.paloaltonetworks.com/apps/pan/public/downloadResource?pagePath=/content/pan/en_US/resources/datasheets/pa-800-series-datasheet https://www.amazon.ca/Generation-Firewall-Security-Appliance-Renewed/dp/B0D76ZVK9W/ref=sr_1_8?crid=1DHEE2OAPG0K5&dib=eyJ2IjoiMSJ9.6GFvlmPJHpg27Oc3ckMtDDW5WmgbBly-Ld4QENnRXMOsV7MguGVSiZ1Pu6LBa334OMzP-474XiyjOfRhprabG2axU9ff_mtchT44V9yr5PCnQspbmV-szSIm_STdGqds3msB4Nx7vuEK1Uv6FsfEBfqsTtWoD3gzSYPxSEPMbtQgvniNc1nR2GAg5paweFXLayXGMaFTc7o7pGKGKoKBXfd1t8xtDy0FyB2F5fKZk084uFWDd0hb8q_NlGqUljJH8HSqJbqtUL4ovgqC6u8Rw9wwQ8LnUeCou4QduZjZPEc.NCg17FpTo1eqmBsJ-sS0dDiSUctM-CrLcYiqe3Wssa8&dib_tag=se&keywords=palo+alto+firewall&qid=1785257421&s=electronics&sprefix=palo+alto+firewall%2Celectronics%2C93&sr=1-8
- 
## Thales
- Cypher Trust Manager https://cpl.thalesgroup.com/about-us/newsroom/thales-introduces-imperva-for-google-cloud

## NetApp
- NetApp StorageGRID - https://www.netapp.com/newsroom/press-releases/news-rel-20260415-184580/
- 
### NetApp File Block Storage
- AFF-A250 - https://www.netapp.com/aff-a-series/aff-a250/
- AFF-90 - https://docs.netapp.com/us-en/ontap-systems/a70-90/a90-key-specifications.html 

# Partner CSPs
## Amazon Outposts
## Azure Stack
## Oracle


# Keywords
## ACM (GitOps)
## Anthos
- https://github.com/GoogleDistributedCloud/GDCBareMetal/tree/main#anthos-bmctl-install
## eBPF
Extended Berkeley Packet Filter - part of cilium from Cisco(Isovalent) which is part of GKE Enterprise as GKE Dataplane V2 -  https://docs.cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2
## GENEVE
- IETF Generic Network Virtualization Encapsulation - https://www.rfc-editor.org/info/rfc8926/
- https://docs.cloud.google.com/network-security-integration/docs/understand-geneve
- GDC (and [Anthos](https://github.com/GoogleDistributedCloud/GDCBareMetal/tree/main#anthos-bmctl-install)) use GENEVE (Generic Network Encapsulation) with GKE and Anthos networking overlays between applications in the same VPC and [VXLAN](https://en.wikipedia.org/wiki/VXLAN) between VM nodes in the same org - where this traffic can use IPSEC.
- VxLan (or Geneve - https://docs.cilium.io/en/latest/glossary/#term-Geneve) encapsulation over UDP is the default routing mode for Cilium - https://docs.cilium.io/en/latest/network/concepts/routing/

## GKE
## SIT/UAT
## VRF
Virtual Routing and Forwarding (GDC provides separate VRFs for each organization) - https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucme/vrf/design/guide/vrfDesignGuide.html

## Universe
A GDC universe has 1 to 6 zones (10 to 100 km apart - with 50 km max separation between p2 primary zones) - (representing 2 regions each with an operations center).  Note: 2 zones in a universe can only do manual as opposed to automated recovery.  Therefore the addition of a separate GDC installation at least 10 km apart can be considered a 2nd zone for that particular region.  Normally 1 or more additional zones at a distance of at least 10 km apart can be considered a separate region if they are greater than 100 km apart.  Connecting multiple GDC universes is a TBD topic.

There is only one OIRv2 rack per region - on one selected zone.  This OIRv2 rack (https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/release-notes-1161) with associated root-admin bare metal GKE cluster manages all zones.

See GDC-AG L300 https://partner.skills.google/paths/1681/course_templates/1034/video/519991 or the latest documentation on Zones, Regions and types of Universes in GDC at https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/multi-zone/mz-overview and https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/subnets-overview#subnet-labeling

# Canary Applications
- Biometric https://github.com/ObrienlabsDev/biometric-backend/tree/main/biometric-nbi/src/kubernetes moved to https://github.com/GoogleDistributedCloud/GDCBareMetal/blob/main/src/kubernetes/krm/canary-biometric/README.md

# References
- ONAP - https://onap.org/
- GoC/SSC Aurora (Cross CSP Kubernetes based LZ for use in Public Sector)  - https://github.com/gccloudone-aurora including helm charts - https://github.com/gccloudone-aurora/aurora-platform-charts (not https://github.com/gccloudone/aurora) - tracking https://github.com/ObrienlabsDev/blog/issues/176
- 2022 GCP services list referencing Anthos - https://cloud.google.com/terms/services/index-20220713
- GDC previously Anthos that was rebranded GKE Enterprise late 2023 and consolidated as additions to GKE late 2025 - https://cloud.google.com/blog/products/containers-kubernetes/gke-enterprise-is-now-ga

## HBOM
(derived across 3 gdc and 1 oirV2 racks

## SBOM
(derived - including dependencies)

## VRF

## VXLAN
VxLan (or Geneve - https://docs.cilium.io/en/latest/glossary/#term-Geneve) encapsulation over UDP is the default routing mode for Cilium - https://docs.cilium.io/en/latest/network/concepts/routing/

# Government References
- Controlled Goods Regisration - https://www.canada.ca/en/public-services-procurement/services/industrial-security/controlled-goods/about-program/register.html

# GDC Release Notes
- https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/release-notes-1152
- 
# Links
- 2025 - https://cloud.google.com/blog/topics/hybrid-cloud/using-gdc-sandbox-to-emulate-air-gapped-environments
- 

# GDC Training Content of Interest
The following slides are from the GDC Practitioner, L200 and L300 air-gapped training above - from my previous employeer - Google

## GDC Partner and Vendor Roles

<img width="925" height="467" alt="Screenshot 2026-06-27 at 22 24 47" src="https://github.com/user-attachments/assets/e823d7ca-c83b-4d40-8ee9-168ac3c237c0" />
https://partner.skills.google/paths/1681/course_templates/1033/video/523528 = https://www.youtube.com/watch?v=sVsdfqV5-7g

## GDC Types/Solutions

<img width="906" height="332" alt="Screenshot 2026-06-27 at 22 21 35" src="https://github.com/user-attachments/assets/c0e7a079-92a5-46e2-9a82-7aa6e352596c" />
https://partner.skills.google/paths/1681/course_templates/1033/video/523528 = https://www.youtube.com/watch?v=sVsdfqV5-7g

## GDC Use Cases

<img width="928" height="473" alt="Screenshot 2026-06-27 at 22 13 21" src="https://github.com/user-attachments/assets/4353d42b-64a4-4759-8880-ea30431a72e9" />
https://partner.skills.google/paths/1681/course_templates/1035/video/500364

## GDC Monitoring, Alerting and Metrics

Metrics Data flow

<img width="2407" height="1196" alt="Screenshot 2026-07-04 at 16 28 54" src="https://github.com/user-attachments/assets/67b5c460-aa9d-4a5e-99b6-66590cd30d56" />

Monitoring deployment

<img width="921" height="527" alt="Screenshot 2026-07-04 at 17 57 03" src="https://github.com/user-attachments/assets/9ad1a6b5-1e01-451a-8320-2ab2ccce7861" />

Monitoring data flow

<img width="908" height="479" alt="Screenshot 2026-07-04 at 17 57 21" src="https://github.com/user-attachments/assets/d11bfe97-9709-45a0-aed1-366e053c1101" />

https://partner.skills.google/paths/1552/course_templates/1193/video/522175
# Generic Data Center Specifications
## Naming Conventions
### Devices
By 42U elevation.
- region: ca (only in Canada)
- zone: 2 letter - nw ne
- rack: 2 letter - ie aa, ab
- device type: abbr rep - ie bm, base, torsw, blsw, aggsw, mgmtaggsw, hsm, pfw, fw, ppl, ntp, serctr, mgmtsw
- id: 2 digit - ie 02

### Cables
all interconnections for a directed graph

### Networks
- oobMgmt
- infraCtrl
- infraData
- orgCtrl
- orgData

# Security

## Security Controls
- https://cloud.google.com/blog/topics/public-sector/google-distributed-cloud-gdc-gdc-air-gapped-appliance-achieve-dod-impact-level-6-il6-authorization

# TODO
- lock down Google Cloud Dedicated and it's relationship or rename to Google Cloud Distributed (Air Gapped or Connected).  A: EU focused
- 

