# Storage Demos

Storage demos run against the Amazon FSx for NetApp ONTAP file system created by the **Deploy a Storage Stack on AWS** workflow (defined in [cloud/setup.yml](../cloud/setup.yml)).

| Demo | Description |
|---|---|
| [NetApp ONTAP DISA STIG](docs/storage-ontap-stig.md) | Audit and remediate FSx for ONTAP against the DISA NetApp ONTAP DSC 9.x STIG |

## Getting started

1. Run APD setup and select **Cloud** and **Storage**.
2. Run **Deploy a Storage Stack on AWS**. It adds the file system to the *Ansible Product Demos Storage Inventory*.
3. Launch a storage demo. These jobs run on the `storage` execution node and need the Product Demos 2.7 execution environment (it contains `netapp.ontap`).

Roles live in the `demo.compliance` collection under `collections/ansible_collections/demo/compliance/roles`.
