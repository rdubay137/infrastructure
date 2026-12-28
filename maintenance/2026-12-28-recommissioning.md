# Infrastructure Recommissioning
Date: December 28, 2026

## Objective
Restore and validate the existing homelab infrastructure.

## Completed Work
- Verified ESXi host accessibility.
- Audited physical and virtual networking.
- Recovered the Ubuntu documentation VM.
- Verified DHCP, DNS and internet connectivity.
- Restored remote SSH administration.
- Updated Ubuntu to 24.04.5 LTS.
- Successfully rebooted and validated the system.
- Verified GitHub authentication and synchronization.
- Identified six installed SSDs totaling 2.75 TB.

## Outstanding Work
- Complete storage partition audit.
- Investigate possible previous ZFS configuration.
- Verify ESXi licensing.
- Back up ESXi configuration.
- Configure additional datastores.
- Deploy pfSense and segmented networking.

## Change Control
No existing storage partitions or ESXi network
configurations were modified.

## ESXi Licensing
- Product: vSphere 8 Hypervisor.
- License expiration: Never.
- Maximum 8 vCPUs per virtual machine.
- No licensing changes required.

## ESXi Configuration Backup
- Verified ESXi 8.0.3, build 24677879.
- Established temporary SSH administration.
- Synchronized persistent host configuration.
- Generated and downloaded configuration backup.
- Stored backup privately on a separate computer.
- Verified backup file size of 261 KB.
- Restoration has not been tested.

## Physical Storage Audit
- Confirmed six recognized SATA SSDs.
- Total nominal capacity: 2.75 TB.
- Dedicated 250 GB ESXi boot drive.
- Five 500 GB SSDs with existing ZFS partitions.
- Existing VMFS6 datastore: 104.75 GiB.
- Available datastore capacity: 56.08 GiB.
- No drives reported offline.
- SMART health assessment remains pending.

## Deferred ZFS Investigation
The five 500 GB SSDs were previously used for ZFS.

Before repurposing these drives:
- Create an Ubuntu Live USB.
- Boot the physical server temporarily into Ubuntu.
- Discover the existing ZFS pool.
- Import the pool in read-only mode.
- Inspect and recover any valuable data.
- Return the server to ESXi.

No partitions were erased or modified.

## Next Session
1. Investigate existing ZFS storage.
2. Assess SSD health.
3. Determine datastore allocation.
4. Configure VMFS6 datastores after approval.
5. Deploy pfSense.
6. Establish an isolated enterprise lab network.
7. Deploy Active Directory and Windows endpoints.
