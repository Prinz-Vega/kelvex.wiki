# Licensing

## Free tier

The first approved endpoint (Kelvex Agent) is always free — no license needed.
Approving a 2nd agent without a valid license is rejected (`HTTP 402`).

## How licenses work

Licenses are JSON files signed with Ed25519 and verified **entirely offline** — Core
never calls out to a license server.

- The **private** signing key never ships in this repository and never leaves the
  vendor's machine.
- Only the corresponding **public** key is embedded in the source
  (`core/licensing/public_key.py`), which can verify a signature but cannot create
  one. This is why publishing the full source code here does not let anyone forge
  their own license.
- Every field in a license (type, seats, expiry, hardware ID, modules) is covered by
  the signature — changing even one byte by hand invalidates it.
- Licenses are bound to a specific machine's hardware ID (a hash of the OS-native
  stable machine identifier — `/etc/machine-id` on Linux, the registry `MachineGuid`
  on Windows) and always have an expiry date.

## Requesting a license

1. Open the **Licenses** page in your Core dashboard — it shows your machine's
   hardware ID.
2. Send that hardware ID to request a license (see the repository's `LICENSE` file
   for contact details).
3. Paste (or upload) the signed license file you receive into the **Licenses** page
   and activate it.

## Tamper lockout

If Core detects a license whose content doesn't match its signature (i.e. it was
edited by hand), that installation is **permanently locked** from any further
activation — even a subsequently valid license is rejected — until a separately
issued, signed unban certificate for that exact hardware ID is applied. There is no
dashboard button for this; it only happens through a new signed certificate.
