# 01 — Lab setup as built

**Built:** August 2026 · Hyper-V on a Windows 11 Pro host
**Trial:** Microsoft Intune Plan 1 (EMS bundle) — started 5 August 2026, expires ~4 September 2026

---

## Host

| Requirement | Why it matters |
|---|---|
| Windows 11 Pro / Enterprise / Education | Hyper-V is unavailable on Home — hard stop |
| Hardware virtualisation enabled in UEFI | Hyper-V will not start without it |
| ~60 GB free disk | OS install plus checkpoints plus growth |
| 16 GB RAM comfortable | 4 GB allocated to the guest |

Hyper-V enabled via Windows Features. Hyper-V administration requires an **elevated**
PowerShell session — note that this is the opposite of the Graph SDK work in
`entra-id-automation`, where elevation breaks the WAM authentication handle. Two different
contexts: elevated for Hyper-V, non-elevated for Graph.

---

## Virtual machine

Windows 11 Enterprise evaluation (90-day, no product key), from the Microsoft Evaluation
Center. The 90-day OS evaluation comfortably outlasts the 30-day Intune trial, so the OS
licence is never the binding constraint.

| Setting | Value | Why it is not optional |
|---|---|---|
| Generation | **2** | Gen 1 has no UEFI, Secure Boot or TPM — Windows 11 setup refuses. Cannot be changed after creation |
| Secure Boot | Enabled, Microsoft Windows template | Windows 11 prerequisite *and* a compliance policy setting evaluated later |
| Trusted Platform Module | **Enabled** | Windows 11 prerequisite; also what makes BitLocker work |
| Virtual processors | 2 minimum | Windows 11 will not install on a single vCPU |
| Memory | 4 GB dynamic | — |
| Disk | 60 GB dynamic | — |
| Network | Default Switch | Internet required for Entra join |

**On the vTPM specifically.** It is off by default and is not part of the new-VM wizard — it
is set in the VM's Security settings after creation. Omitting it blocks Windows 11 setup,
which is obvious. The subtler failure is what it does to the evidence: the compliance policy
checks BitLocker, Secure Boot and TPM state, and without a vTPM those checks return results
that do not reflect a real device. Screenshots of them would be worthless. The VM has to be
able to genuinely satisfy the policy for the lab to prove anything.

**Checkpoint `clean-preenrol`** taken the moment the desktop appeared, before any Entra join.
Enrolment gets re-run — to redo a screenshot, to test a different profile, to recover from a
bad configuration — and rebuilding from ISO each time costs an hour.

---

## Tenant

A **fresh tenant**, separate from the one used for the PowerShell/Graph work. The Intune trial
sign-up creates its own tenant, which routes around the "base tenant does not have a paid
licence, add-on tenant creation is not allowed" restriction encountered previously.

The Microsoft 365 Developer Program E5 sandbox would be the better lab — 90 days, renewing on
activity — but eligibility now requires an active Visual Studio Professional/Enterprise
subscription or partner membership. Personal accounts no longer qualify. Checked, not assumed.

The Intune Plan 1 trial is delivered as an **EMS bundle**, which is the part that matters:
it includes Microsoft Entra ID P1/P2. That covers two things that would otherwise need
separate licensing —

- **Conditional Access**, required for the compliance tie-in, needs Entra ID Premium
- **Automatic MDM enrolment is itself a Premium feature** — without it, devices enrol manually,
  which is neither production practice nor what job descriptions ask about

### Configuration performed

1. Signed up for the Intune Plan 1 trial — **this starts the 30-day clock**
2. Created a native cloud admin, `lab.admin@<tenant>.onmicrosoft.com`, Global Administrator,
   and used it from that point on. A personal Microsoft account is an external identity in
   the directory and breaks WAM and device code authentication — established the hard way
   during Phase 0 of the Graph work, and the cause is not PowerShell-specific
3. **Assigned licences to lab users.** An unlicensed user cannot enrol a device — the single
   most common cause of "enrolment mysteriously fails"
4. Entra admin centre → Mobility (MDM and MAM) → Microsoft Intune → **MDM user scope: All**
5. Verified MDM authority is set to Intune

---

## Enrolment

On the VM: **Settings → Accounts → Access work or school → Connect → "Join this device to
Microsoft Entra ID"**, signing in as a licensed `lab.` user.

The distinction matters and interviewers probe it. The **Connect button alone** performs a
workplace join — device *registration*, the BYOD-shaped path. The **"Join this device to
Microsoft Entra ID"** link underneath performs a full Entra join, the corporate-managed path.
Automatic enrolment then pulls the device into Intune off the back of that join, which is
exactly why MDM user scope had to be configured first.

Verified in three places — see the screenshots in the README.

---

## Known traps, in the order they are hit

1. **Gen 1 VM** — unrecoverable without a rebuild
2. **vTPM not enabled** — blocks install, and if worked around, silently invalidates compliance evidence
3. **Single vCPU** — Windows 11 setup refuses
4. **Unlicensed user** — enrolment fails with an unhelpful message
5. **MDM user scope left at None** — device Entra-joins but never appears in Intune. Looks like broken enrolment; is not
6. **Signing in as a personal Microsoft account** — external identity, authentication breaks
7. **No pre-enrolment checkpoint** — every re-test becomes a full rebuild

---

## Next

- Configuration profile and compliance policy — BitLocker, Secure Boot, minimum OS build
- Conditional Access requiring a compliant device — the control this lab exists to demonstrate
- Screenshot continuously, not at the end; the tenant is temporary
