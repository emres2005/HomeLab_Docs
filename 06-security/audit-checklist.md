# Audit Checklist

- [ ] **Secret Hygiene:** Verify zero passwords, CHAP secrets, bind passwords, tokens, or private keys appear in `git diff` or tracked `.md` files.
- [ ] **Windows Server 2025 Firewall:** Review why `Domain`, `Private`, and `Public` firewall profiles are all disabled on `Emre-WindowsServer` (`192.168.10.10`).
- [ ] **iSCSI CHAP & Initiator Hygiene:** Review `san-target` (`authmethod: NONE`) and empty initiator allowlists on both `san-target` and `huge-san` on TrueNAS (`192.168.10.30`).
- [ ] **Certificate Expiry Tracking:** `truenas_default` self-signed cert expires `2027-01-16` — plan renewal or internal CA replacement before expiry.
- [ ] **Host Disk Space:** Free up space on host volume `C:` (only **13.87 GiB** free / `Warning` observed during discovery).
- [ ] **Snapshot & Backup Verification:** Confirm TrueNAS daily snapshot task (`DiskHavuzu/SMB_dataset0`) transitions from `PENDING` and document VMware Workstation snapshots and off-box backups.
- [ ] **Mermaid Topology Accuracy:** Confirm VMnet8/VMnet1 diagrams and offline placeholders (`pfSense`, `ESXi`, `vCSA`) match current lab state.
- [ ] **Local-Only Prompt Log:** Confirm `./raw/` and `./PROMPT_LOG.md` remain gitignored (`git check-ignore -v ./raw/ ./PROMPT_LOG.md`).