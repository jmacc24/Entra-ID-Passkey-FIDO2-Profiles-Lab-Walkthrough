# Entra ID Passkey (FIDO2) Profiles — Lab Walkthrough

Hands-on lab configuring Microsoft Entra ID's Passkey (FIDO2) authentication method, including passkey profiles, attestation, and key restrictions.

## What This Covers

- Enabling and configuring the Passkey (FIDO2) authentication method policy in Microsoft Entra ID
- Creating and comparing multiple **passkey profiles** (Default profile vs. a custom attestation-enforced profile)
- Understanding the tradeoffs between **attestation**, **passkey type** (device-bound vs. synced), and **AAGUID-based key restrictions**
- Registering and testing both device-bound and synced passkeys via Microsoft Authenticator

## Video Walkthrough

📹  https://youtu.be/areQyGqY51Y

## Environment

- Tenant: Microsoft Entra ID (Contoso Marketing Company 2), hybrid-joined lab environment
- Test user: `bob@google042.onmicrosoft.com` (Ben Tran)
- Authenticator: Microsoft Authenticator on iOS, both device-bound and synced (iCloud Keychain) passkeys registered

## Key Concepts

| Setting | What it controls |
|---|---|
| **Passkey profile** | A named rule-set (attestation requirement + allowed passkey types + AAGUID restrictions) assigned to a target group. Up to 10 profiles supported per tenant. |
| **Enforce attestation** | Whether Entra cryptographically verifies the authenticator's make/model at registration. Enforcing attestation automatically excludes synced passkeys, since synced passkeys can't be attested. |
| **Passkey type: Device-bound** | Private key lives on one physical device only — strongest guarantee, recommended for admins/privileged accounts. |
| **Passkey type: Synced** | Private key syncs across devices via a passkey provider (iCloud Keychain, Google Password Manager) — more convenient, but admins can't see which devices hold a copy. |
| **AAGUID / key restrictions** | Allow-list or block-list of specific passkey provider models. Only a hard security control when combined with attestation enforced — without attestation, an AAGUID list is advisory only, since the AAGUID can be spoofed at registration. |

## Takeaway

Passkey profiles give admins granular, group-based control over passkey requirements instead of one tenant-wide setting — enabling stricter policies (attestation, device-bound only, AAGUID allow-lists) for privileged accounts while allowing more flexible, user-friendly options (synced passkeys) for the general population.
