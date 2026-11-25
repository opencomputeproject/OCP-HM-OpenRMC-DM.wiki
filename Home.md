# Welcome

Welcome to the OCP OpenRMC Subproject. OpenRMC, a sub-project of the OCP Hardware Management Project, defines open, interoperable management for racks in modern high-density and disaggregated data centers. Under its revised charter, rack management is no longer tied to fixed firmware on a dedicated controller: it can run as firmware, as a host application or in containers, move between hosts, and scale from a single rack to multi-rack PODs and scale-up domains. On a stable Redfish foundation, the sub-project adds standard rack policies, predictive failure analysis, AI/ML-driven optimization, security requirements for AI agents and a resilient management plane.

This Project is open to the public and we welcome all those who would like to be involved.

**Disclaimer**: Please do not submit any confidential information to the Project Community. All presentation materials, proposals, meeting minutes and/or supporting documents are published by OCP and are open to the public in accordance to OCP's Bylaws and IP Policy. This can be found on the [OCP Policies](http://www.opencompute.org/about/ocp-policies) page.  If you have any questions please contact OCP.

## Co-Leads

* Han Wang (Meta)
* Brian Vandecoevering (HPE)

## Get Involved

* Participate in the discussion on the mailing lists:
   * OpenRMC - OpenRMC@OCP-All.groups.io
* Attend the OpenRMC meetings
* Provide feedback and comments to working documents
* Contribute to the rack manager implementation - [DM repository](https://github.com/opencomputeproject/HWMgmt-DeviceMgr-DeviceManager)
    * Conforms to OpenRMC Profile v1.1
    * Implemented in Go (GoLang)
* Contribute to the Redfish software agent implementation - [PSME repository](https://github.com/opencomputeproject/HWMgmt-DeviceMgr-PSME)
    * Conforms to Baseline Profile v1.0
    * Implemented in C++

## Meetings

regular meetings are held on the 4th Tuesday of the month. For meeting logistics, see the calendar at the bottom of the [OpenRMC-DM webpage](https://www.opencompute.org/projects/hardware-management/openrmc).

* [Agenda and Minutes](https://docs.google.com/document/d/1jtuQt90Z0uzcDO7hF4baM_wxUcPOchzkTd-71KqNwCE)
* Recording of past calls are available at the bottom of this wiki page

# Documents

## Contributions


* Usage Guide and Requirements for OpenRMC v1.1 (2023) [link](https://www.opencompute.org/documents/openrmc-usageguide-r1-1-draft0-6-1-1-pdf)
* Usage Guide and Requirements for OpenRMC v1.0.0 (2021) [link](https://www.opencompute.org/documents/openrmc-1-0-0-usageguide-final-b-1-pdf)
* OpenRMC Design Specification v1.0.0 (Oct 2020) [link](https://www.opencompute.org/documents/openrmc-design-specification-v1-0-1-pdf)

## Working Documents

* [OpenRMC Charter Expansion Doc](https://docs.google.com/document/d/1qa7ihSwfe8uC0N6owTRt5RSo9ar0AbO2)
* [OpenRMC Charter Expansion Presentation](https://docs.google.com/presentation/d/1GWm3Icw5kZCKG7qjwcLPnQzC3cVaCpWwmOoz6x9X8rI)
* [OpenRMC Use Cases](https://docs.google.com/presentation/d/1BCNLc_A0NM_gxp0wAkZtmmU1YDzbbisg)
* [Redfish Aggregation Architecture Proposal](https://docs.google.com/document/d/1hIkPywmmw1IxrcoEESw1-LoCmty1Bx79Wl7egtD7Gdo)
* [RMS - NVidia Rack Management Service](https://drive.google.com/file/d/1OZ2WLTMBxt6A7oNvfqqfbA5r3zmAMDVV/view)
* [Usage Guide for OpenRMC API v1.2](https://drive.google.com/file/d/12B9-ZUWyNGrY4GMCB-IeGncGfajY9E9q) - [Markdown source](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/tree/master/RackManager)
* [Usage Guide for OpenRMC API v1.3](https://drive.google.com/file/d/1UrFMiblk02kpijes-32dPA828mAOu9sI/view) - [Markdown source](https://drive.google.com/file/d/1Cur0YKDeeXrNobOsQcCye6n4pKkFEaOi/view)


## Open Source Repositories

* [Rack Manager Manageability Interface](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/tree/master/RackManager)
   * Usage Guide in PDF and Markdown
   * OpenRMC Profiles drafts
* [Rack Manager](https://github.com/opencomputeproject/HWMgmt-DeviceMgr-DeviceManager)
   * Conforms to OpenRMC Profile v1.1
   * Written in Go
* [Redfish Service Agent](https://github.com/opencomputeproject/HWMgmt-DeviceMgr-PSME)
   * Execs on Open Network Linux (ONL)
   * Conforms to Baseline Profile v1.0
   * Written in C++

# Presentations and Other Documents

### External Presentations

* OCP Rack Manager - interface spec and implementation - [Recording](https://www.youtube.com/watch?v=lfbCHr4qy8o), [Slides](https://drive.google.com/file/d/1HXVAmOMQkalmt1pT2U4ORe-zl-yRUsjB/view) - 2023 OCP Global Summit
* [Adding Redfish to Device Manager](https://drive.google.com/file/d/1aVPWcXrSvKfiXsyZMJUTr3H8ZrXeDAps) - 2022 OCP Global Summit
* [OpenRMC Update](https://drive.google.com/file/d/1wLE_s6dmTLKmWUuiC8rLuem1MXpHKhfj) - 2020 OCP Global Summit
* [Open Rack Management Controller Subproject](https://drive.google.com/file/d/1tOHMkFI79cu9k8aSvK5ZXGnWSK21Mr2l) - 2019 OCP Regional Summit
* [OpenRMC Subproject](https://drive.google.com/file/d/1nPFCYYxGmnwkJnE-9ZziLsPI8leyIyWF) - 2019 OCP Global Summit
* [Inspur RMC Solution Facilitates Datacenter Management"](https://146a55aca6f00848c565-a7635525d40ac1c70300198708936b4e.ssl.cf1.rackcdn.com/images/d0853afde562b53c96929e6fd5a260e3bd7a422f.pdf) - 2019 OCP Regional Summit
* [OpenRMC project overview presentation](https://drive.google.com/file/d/1XTMYmLzXj3NvupEOvqqKS4W2lZ9udyOe) - 2019


# Company Contributions

When the subproject started in 2017, several companies contributed their rack manager implementations.  These contributions are recognized below.

## Inspur

* [OpenRMC Hardware](https://drive.google.com/file/d/1Ngtj6jBClkVzG5rkstkziFYK6wiZ6g1i) - 2020
* [Overview presentation of Inspur Rack Manager](https://drive.google.com/file/d/1LScl_BYTKQrLtLBMlRNbYRfbYF3JA1fa)
* [Overview presentation of Inspur OpenRMC code contribution](https://drive.google.com/file/d/1wIRTXTKp4NkqVu1hhLV0rmVJ-WjLoNaK) - 2019
* [Demo video of Inspur OpenRMC GUI](https://drive.google.com/file/d/1EWciChEdPchyl6Bsgmo2Du1HUJcVkRxr) - 2019
* [Code contribution](https://github.com/opencomputeproject/Rack-Manager/tree/master/Contrib-Inspur)

## Intel

* [Intel's Rack Management Module (RMM) API Specification](https://www.intel.com/content/dam/www/public/us/en/documents/guides/rmm-api-spec-v2-3.pdf) - 2019
* [Code contribution](https://github.com/opencomputeproject/Rack-Manager/tree/master/Contrib-Intel/RSD-PSME-RMM)

## Microsoft

* [Microsoft's Rack Manager presentation](https://drive.google.com/file/d/1cU7D-hehZ4EIzxXyMBoKGIqUPd7RIeCy) - Jan 2019
* [Code contribution](https://github.com/opencomputeproject/Rack-Manager/tree/master/Contrib-Microsoft)

# Meeting Recordings
* Oct 27, 2026 [Recording](https://www.youtube.com/watch?v=t0USNfy_FLE&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=28) - [RMS - NVidia Rack Management Service](https://drive.google.com/file/d/1OZ2WLTMBxt6A7oNvfqqfbA5r3zmAMDVV/view)
* Sep 22, 2026 [Recording](https://www.youtube.com/watch?v=0ttXgFysmLk&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=27)
* Aug 25, 2026 - [Recording](https://www.youtube.com/watch?v=gCDeJY047Eg&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=26) - [Redfish Aggregation Architecture](https://docs.google.com/document/d/1hIkPywmmw1IxrcoEESw1-LoCmty1Bx79Wl7egtD7Gdo)
* June 23, 2026 - [Recording](https://www.youtube.com/watch?v=lHGXIWWv_dE&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=25)
* April 28, 2026 - [Recording](https://www.youtube.com/watch?v=GqkxYyN3kd8&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=24)
* March 24, 2026 - [Recording](https://www.youtube.com/watch?v=SFaKmbsxPtg&list=PLAG-eekRQBSjpTZ3ivXsx4ZKkJe_mU8Kw&index=21&t=1s)
* Feb 24, 2026 - [Recording](https://drive.google.com/file/d/1Oxiin_xoBCiiqHpYf8ArIR2OZ9QNyVU6/view) - [OpenRMC Charter Presentation](https://docs.google.com/presentation/d/1GWm3Icw5kZCKG7qjwcLPnQzC3cVaCpWwmOoz6x9X8rI)
* Jan 27, 2026 - Recording Missing - [AI Generated Notes](https://docs.google.com/document/d/1kayf8PxcR51rkTDxhaSfoQkrjtGasdxV_hrFF3UI1dY/edit?tab=t.0)
* Dec 9, 2025 - [Recording](https://drive.google.com/file/d/12X2fe9qbTmKG3h1XOey4ZllgkxbC7mri/view?usp=drive_link)
* Oct 28, 2025 - [Recording](https://www.youtube.com/watch?v=pjFcyXmXeb8)
* Sep 23, 2025 - [Recording](https://www.youtube.com/watch?v=G_lFiZx5Ixw)
* Aug 26, 2025 - [Recording](https://www.youtube.com/watch?v=8RMz0hJbf4o)
* Jul 22, 2025 - [Recording](https://www.youtube.com/watch?v=xSlrdDtCtcY)
* June 24, 2025 - [Recording](https://www.youtube.com/watch?v=0Jbam6pOrBM)
* May 27, 2025 - [Recording](https://www.youtube.com/watch?v=WFEHwfIKh2k) - [BMC Aggregation Models](https://docs.google.com/document/d/1sfxKvOBfYoroc8UTAY0JINKMtr44al2x)
* Apr 22, 2025 - [Recording](https://www.youtube.com/watch?v=JI2bJe0laYo)
* Mar 25, 2025 - [Recording](https://www.youtube.com/watch?v=j1IMEZ8Rbyg)
* Feb 25, 2025 - [Recording](https://www.youtube.com/watch?v=R2JQv8797Kg)
* Jan 14, 2025 - [Recording](https://www.youtube.com/watch?v=NajjchK-Osg)
* Nov 12, 2024 - [Recording](https://www.youtube.com/watch?v=BM_C82ouZyo)
* Oct 08, 2024 - [Recording](https://www.youtube.com/watch?v=GD1vz9ZQqiU)
* Sep 10, 2024 - [Recording](https://www.youtube.com/watch?v=LkU2Y-ZYO8w)
* Aug 13, 2024 - [Recording](https://www.youtube.com/watch?v=naYNi_ntNqI)
* Jul 09, 2024 - [Recording](https://www.youtube.com/watch?v=pLrIhEtTDDE)
* Jun 11, 2024 - [Recording](https://www.youtube.com/watch?v=G-PORwzWA70)
* May 14, 2024 - [Recording](https://www.youtube.com/watch?v=U3E2SytQZUM)
* Apr 09, 2024 - [Recording](https://www.youtube.com/watch?v=qRcQkFNrjDU)
* Feb 13, 2024 - [Recording](https://www.youtube.com/watch?v=Fs-EoiWhjiY)
* Jan 23, 2024 - [Recording](https://www.youtube.com/watch?v=AOzVjyQUAMg)
* Nov 14, 2023 - [Recording](https://www.youtube.com/watch?v=dwpJjItVoDI)
* Sep 26, 2023 - [Recording](https://www.youtube.com/watch?v=ldu3r0RBnWI)

[Recording Archive (2017-2022)](https://github.com/opencomputeproject/OCP-HM-OpenRMC-DM/wiki/Recording-Archive)
[DM Recording Archive (2021-2022)](https://github.com/opencomputeproject/OCP-HM-OpenRMC-DM/wiki/DM-Recordings-Archive)
