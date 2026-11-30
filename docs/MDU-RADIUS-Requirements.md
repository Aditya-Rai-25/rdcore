# Mango Cloud MDU — RADIUS Requirements Specification

**Version:** 0.1  |  **Status:** For engineering review  
**Target repository:** **TBD — repository destination not confirmed**  
**Design baseline:** Mango Cloud MDU – Subscriber Lifecycle and Network Activation Design Specification v0.2 (27 November 2026)

## 1. Purpose and scope

Provide direct credential management integration for MDU and RADIUS authentication/VLAN assignment for APs. This follows the agreed direct API approach, not Kafka-based credential provisioning.

This document specifies required behavior, not verified existing functionality. New API paths, schemas and event names are proposed unless identified as existing in the baseline. Implementation details remain subject to contract finalization.

## 2. Functional requirements

### Credential provisioning

- **MDU-RAD-01:** Expose an authenticated management API for MDU to create or ensure an occupancy-associated private PPSK and existing apartment VLAN mapping. Confirm success only after credential mapping is persistently applied and usable for authentication.
- **MDU-RAD-02:** Accept stable occupancy/generation correlation and support idempotent retries; uncertain responses must be reconcilable without generating a second PPSK. New occupancy gets a new PPSK on first activation.
- **MDU-RAD-03:** Do not provision private PPSK merely on registration or pending payment. MDU authorizes first activation and supplies the required existing apartment VLAN context. Private PPSK authentication shall become usable only when authorized by MDU for the current occupancy and local network entitlement. Credential provisioning must not bypass gateway internet access restrictions.

### Authentication and lifecycle

- **MDU-RAD-04:** Support AP RADIUS authentication and return authorized VLAN mapping for valid private PPSK. Do not manage commercial plan, bandwidth or internet deadline.
- **MDU-RAD-05:** Retain PPSK during renewal, plan change, suspension and reactivation; retain after termination only while occupancy valid and LAN policy permits. Gateway controls internet forwarding independently.
- **MDU-RAD-06:** Support authorized credential replacement with old-key revocation; on move-out revoke credential and support coordinated session disconnection. Reject stale occupancy/generation operations so old work cannot overwrite replacement occupancy. Support identification and termination of active client sessions associated with the revoked occupancy. Ensure revoked credentials and cached authentication state cannot authorize reconnection. Provide confirmation of successful cleanup to MDU.
- **MDU-RAD-07:** Expose truthful provisioning/revocation results and safe references for reconciliation. Do not log or publish plaintext PPSKs or expose credentials to unauthorized callers.

### Reliability and security

- **MDU-RAD-08:** Require scoped service authentication and secure transport for management API. Protect credentials in persistence and restrict retrieval to authorized operations.
- **MDU-RAD-09:** Preserve idempotent state across restart; reject conflicting stale requests and report temporary/permanent failures to MDU. Avoid direct dependency on Billing or Lago.

## 3. Interfaces and communication

| Interface | Requirement |
| --- | --- |
| MDU → RADIUS | Direct management API: create/ensure, status/reconcile, revoke and replace credential; exact paths and schema TBD. |
| AP ↔ RADIUS | Existing/required RADIUS authentication and VLAN assignment behavior; validate AP integration. |
| RADIUS → MDU | Confirm persistent application or failure; no Kafka provisioning requirement. |

The PPSK generation owner, secret representation and secure retrieval contract must be finalized in the credential-management workflow; this document does not introduce a specific generation algorithm.

## 4. Data ownership and persistence

RADIUS owns persisted authentication credential and VLAN mapping. MDU owns occupancy association, entitlement and workflow with safe PPSK reference. Do not duplicate commercial state.

## 5. Dependencies and implementation boundaries

MDU drives authorization and lifecycle; OWPROV provides infrastructure; AP authenticates through RADIUS; gateway enforces access. Detailed rotation and move-out execution remain separate workflows.

## 6. Acceptance criteria

| ID | Scenario and expected result |
| --- | --- |
| AC-RAD-01 | Initial paid activation creates/ensures one occupancy PPSK and correct VLAN (P08). |
| AC-RAD-02 | Retry after lost response/restart returns same intended credential, no duplicate PPSK (P10, P14). |
| AC-RAD-03 | RADIUS unavailable or unconfirmed leaves activation pending; no false success (P09). |
| AC-RAD-04 | Renewal and suspension retain PPSK; local LAN remains authorized while gateway blocks internet (P12). |
| AC-RAD-05 | Move-out revokes old credential; delayed old-occupancy operation cannot alter replacement (P13). Existing client sessions are disconnected or isolated, and devices cannot reconnect using revoked credentials. |
| AC-RAD-06 | Unauthorized management request denied; plaintext credentials absent from logs/events. |

## 7. Contract finalization / open items

Confirm RADIUS repository, existing implementation/API and AP authentication/VLAN mechanism. Finalize credential generation, storage, secure retrieval, revoke/disconnect and occupancy fencing contracts.
