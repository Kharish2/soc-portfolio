Hands-on home lab using ManageEngine Log360 and PAM360 on Windows (DESKTOP-AIE78BI). Demonstrates Windows Security event triage (Event IDs 4624, 4625, 4732), privileged credential vaulting, live remote password rotation vs. vault drift, and Resource Audit analysis.

# ManageEngine Log360 & PAM360 Hands-On Lab

Home lab built on Windows (`DESKTOP-AIE78BI`) to practice SIEM log triage in **ManageEngine Log360** and privileged credential lifecycle management in **ManageEngine PAM360**.

## 1. ManageEngine Log360 (SIEM & Log Triage)
- Focused on Windows Security event logs to separate normal background activity from suspicious behavior.
- **Event ID `4624` (Successful Logon) vs. `4625` (Failed Logon):** Used **Logon Type** to distinguish local interactive sign-ins (`Type 2`) and network logons (`Type 3`) from background service noise (`Type 5` via `services.exe` / `SYSTEM` / `NETWORK SERVICE`).
- **Event ID `4732` (Local Group Membership Change):** Monitored additions to privileged local groups (e.g., Administrators) for potential privilege escalation.
- Observed IPv6 loopback (`::1`) appearing in local event logs and learned to correlate source IPs, account names, and process paths before dismissing alerts.

## 2. ManageEngine PAM360 (Vaulting, Remote Rotation & Drift Audit)
Tested two different accounts side by side in **Resource Audit** (`More -> Audit -> Resource Audit`) to compare vault-only storage against live remote password management:

| Resource / Account | Type | Observed Audit Outcome | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **`LAB-WIN-TEST-01` / `lab_admin_test`** | Dummy vault-only account | `Password Change Failed` (`FAILED`) -> `Password Changed` (`Password changed locally`) | Failed remote reset refuses to overwrite the vault blindly. Local-only updates cause **vault drift** (vault and OS fall out of sync). |
| **`My-Laptop` / `pamtest`** | Live local Windows account | `Password Verified` (`Password in Sync`) -> `Password Changed` (`Password changed remotely`) | Confirmed active OS-to-vault synchronization and successful remote password rotation. |

### Key Lab Findings
- **Default Trial Behavior:** Out of the box, the built-in `admin` can view vaulted passwords without a ticket prompt (`Reason: N/A` in Resource Audit). Production setups require enabling **Access Control Workflow** (and ITSM/SMTP integration) to enforce ticketed approvals and real-time alerts.
- **Dual Control:** Attempting to add a custom **Password Reset Plugin** enforces a minimum of two administrators for approval.
- **IPv6 Loopback:** `0:0:0:0:...` in Resource Audit maps to the IPv6 loopback address (`::1` / `localhost`).

## 3. Production Integration (How I'd Tie Them Together)
In a live SOC environment, forward **PAM360 Resource Audit** logs into **Log360** to correlate credential retrievals and rotations with Windows Security events (`4724`, `4732`, `4624`) and alert on any out-of-band password changes.

- `resource-audit-comparison.png` — Side-by-side `My-Laptop` (`Password in Sync` / `changed remotely`) vs. `LAB-WIN-TEST-01` (`changed locally` / `FAILED`)
- `password-changed-filter.png` — Filtered `Password Changed` audit view
