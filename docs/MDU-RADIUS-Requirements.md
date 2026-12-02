# Mango Cloud MDU — RADIUS Requirements Specification

**Version:** 0.1  |  **Status:** For engineering review  
**Target repository:** `routerarchitects/rdcore`
**Design baseline:** Mango Cloud MDU – Subscriber Lifecycle and Network Activation Design Specification v0.2 (27 November 2026)

## 1. Purpose and scope

Provide direct credential management integration for MDU and RADIUS authentication/VLAN assignment for APs. This follows the agreed direct API approach, not Kafka-based credential provisioning.

This document specifies required behavior, not verified existing functionality. New API paths, schemas and event names are proposed unless identified as existing in the baseline. Implementation details remain subject to contract finalization.

## 2. Functional requirements

### Credential provisioning

- **MDU-RAD-01:** Expose an authenticated management API that can idempotently prepare and persist an occupancy-associated private PPSK and existing apartment VLAN mapping in a disabled state, then independently confirm preparation without making it usable for authentication. Reuse the existing `permanent_users.active` mechanism where sufficient; do not introduce a redundant credential-status field. Validate existing management API capabilities and extend only where required.
- **MDU-RAD-02:** Require the MDU-owned immutable occupancyId and accessGeneration for credential preparation, enablement, replacement and revocation. Persist the latest MDU-issued occupancyId/accessGeneration and authorization state as a durable fence independent of credential existence, and credential state across restart; persist terminal REVOKED even if no PPSK was ever created, never reopen revoked occupancy even with a higher generation, never allocate accessGeneration locally, atomically reject stale/revoked/replaced-occupancy operations with each credential mutation, and make duplicate requests idempotent. Uncertain responses must be reconcilable against the same prepared PPSK; new occupancy receives one new PPSK only on its first authorized preparation.
- **MDU-RAD-03:** Do not prepare a private PPSK merely on registration or pending payment. MDU authorizes initial preparation and supplies existing apartment VLAN context; the credential remains inactive until a separate authenticated MDU enablement request after gateway policy application. Disabled credentials must not authenticate or return a private apartment VLAN, and default/shared PPSK fallback must never grant unauthorized access to that private VLAN. Gateway forwarding restrictions do not substitute for Layer 2 credential isolation.

### Authentication and lifecycle

- **MDU-RAD-04:** Support AP RADIUS authentication and return authorized VLAN mapping for valid private PPSK. Do not manage commercial plan, bandwidth or internet deadline.
- **MDU-RAD-05:** Retain PPSK during renewal, plan change, suspension and reactivation; retain after termination only while occupancy valid and LAN policy permits. Gateway controls internet forwarding independently.
- **MDU-RAD-06:** Support authorized credential replacement and revocation using occupancyId/accessGeneration. On invalidation, atomically persist the terminal REVOKED fence and revoke any existing credential even when no credential row exists; reject delayed create/ensure-active, preparation, enablement and replacement for the revoked occupancy at the mutation boundary across replicas and restarts. Reconcile uncertain in-flight effects; absence alone is insufficient without persisted fence and authoritative absence of credentials/sessions or confirmed enforcement/isolation. Acknowledge fence persistence separately from enforcement completion; MDU invalidation and RADIUS persistence are separate local transactions. After establishing the fence, then coordinate targeted disconnection or independently verified secure isolation of associated sessions on every relevant AP, plus invalidation of PPSK, authentication and roaming authorization caches so revoked state cannot reconnect or roam. Credential database revocation, request acceptance or controller unreachability alone is not enforcement confirmation. Durably track per-AP incomplete enforcement, reconcile it before affected private access after AP restart/reconnect, account for topology changes through OWPROV and reject delayed/stale operations against replacement credentials. Report confirmed enforcement or verified isolation separately from request acceptance.
- **MDU-RAD-07:** Support explicit, authenticated and idempotent enablement of a previously prepared credential by MDU. Confirm preparation and enablement independently and expose truthful status/reconciliation for uncertain preparation, enablement, revocation and replacement outcomes. Never generate a second PPSK to recover an uncertain response, and do not return/expose a prepared but unauthorized plaintext PPSK to subscribers or unauthorized callers. Do not log or publish plaintext PPSKs.

### Reliability and security

- **MDU-RAD-08:** Require scoped service authentication and secure transport for management API. Protect credentials in persistence and restrict retrieval to authorized operations.
- **MDU-RAD-09:** Preserve idempotency keys, occupancyId/accessGeneration and terminal authorization-state fences independent of credential rows, inactive/active credential state and revocation state across restart. Enforce fencing atomically at the point of credential modification, reject conflicting stale requests and report temporary/permanent failures to MDU. Do not rely solely on an upstream MDU pre-check and avoid direct dependency on Billing or Lago.

## 3. Interfaces and communication

| Interface | Requirement |
| --- | --- |
| MDU → RADIUS | Direct authenticated management API: prepare-disabled, preparation status, enable, enablement status, revoke and replace; every occupancy-specific mutation carries occupancyId/accessGeneration; idempotent revocation status confirms durable terminal fence separately from authoritative absence or enforcement; exact paths/schema TBD. |
| AP ↔ RADIUS | Existing/required authentication/VLAN behavior plus revocation disconnect/cache/roaming enforcement and confirmation; exact supported mechanism requires validation. |
| RADIUS → MDU | Confirm credential mutation separately from per-AP session/cache enforcement or verified isolation; report durable pending/failure state; no Kafka provisioning requirement. |

The PPSK generation owner, secret representation and secure retrieval contract must be finalized in the credential-management workflow; this document does not introduce a specific generation algorithm.

## 4. Data ownership and persistence

RADIUS owns persisted authentication credential, inactive/active authentication state, VLAN mapping and durable occupancyId/accessGeneration/authorization-state fence independent of credential existence. MDU owns occupancyId/accessGeneration and activation orchestration with a safe PPSK reference; Billing owns authoritative commercial entitlement/resourceVersion. Do not duplicate commercial state.

## 5. Dependencies and implementation boundaries

MDU drives authorization/lifecycle; OWPROV provides authoritative AP topology/infrastructure; AP authenticates through RADIUS; gateway enforces access. Verify targeted RADIUS Disconnect-Request or equivalent, PPSK/authentication/roaming cache invalidation, AP-side confirmation, restart/reconnect reconciliation and prevention of private VLAN access while enforcement is incomplete against OpenWiFi AP source/runtime. Exact mechanism and control-plane responsibility remain implementation-design decisions and are not asserted as existing.

## 6. Acceptance criteria

| ID | Scenario and expected result |
| --- | --- |
| AC-RAD-01 | Initial activation prepares exactly one inactive occupancy PPSK/VLAN mapping; it cannot authenticate or obtain the private VLAN before explicit enablement (P08). |
| AC-RAD-02 | Duplicate preparation/enablement or retry after lost response/restart operates on the same credential with independent confirmations and no duplicate PPSK (P10, P14). |
| AC-RAD-03 | RADIUS unavailable or unconfirmed preparation/enablement leaves activation pending; gateway deployment failure leaves the prepared credential disabled (P09). |
| AC-RAD-04 | Renewal and suspension retain PPSK; local LAN remains authorized while gateway blocks internet (P12). |
| AC-RAD-05 | Move-out revokes old credential; delayed old-occupancy operation cannot alter replacement (P13). Existing client sessions are disconnected or isolated, and devices cannot reconnect using revoked credentials. |
| AC-RAD-06 | Unauthorized management request denied; plaintext credentials absent from logs/events. |
| AC-RAD-07 | A default/shared PPSK fallback cannot grant a disabled or unauthorized client access to a private apartment VLAN. |
| AC-RAD-08 | Revocation before credential creation persists a terminal fence even with no PPSK row; absence alone cannot complete cleanup. Delayed create/ensure-active, preparation, enablement or replacement is rejected at the mutation boundary after fencing, including after restart or with a higher generation for the revoked occupancy. Reconcile uncertain effects and confirm authoritative absence or enforcement before completion; old-occupancy operations cannot modify replacement credentials. |
| AC-RAD-09 | Successful gateway application followed by enablement failure remains independently observable and does not report the credential active. |
| AC-RAD-10 | Move-out disconnects or securely isolates a connected client and prevents cached reconnect/roam on every relevant AP; credential deletion alone cannot complete network cleanup. |
| AC-RAD-11 | An offline AP or changed topology remains durably pending until post-reconnect/restart enforcement or independently verified isolation; stale work cannot affect replacement credentials and unrelated residents remain unaffected. |

## 7. Contract finalization / open items

The existing PPSK lookup already filters candidates with `permanent_users.active = 1`, so inactive preparation can reuse that field. Confirm whether existing management APIs can atomically create inactive users, idempotently enable them, persist occupancyId/accessGeneration fences and reconcile each operation; extend only where absent. Verify OpenWiFi AP support for targeted Disconnect-Request or equivalent, PPSK/authentication/roaming cache invalidation, per-AP enforcement confirmation, restart/reconnect reconciliation and secure isolation. Finalize credential generation, secure retrieval/disclosure, revocation/control-plane ownership and fencing contracts, including prevention of private-VLAN access through any default PPSK fallback.
