# DESIGN DASHBOARD WORKFLOW GUIDE

## Team Responsibilities

| Team | Members (User IDs) | Responsible Statuses |
|------|-------------------|---------------------|
| **Admin** | 62375 | All statuses (full permission) |
| **FD Team** (Fashion Design) | 302068 | Design, Sample, Trash |
| **MC Team** (Merchandiser) | 3137, 346709, 346710 | Pre-Costing, Material Collection, Size Set |
| **Production Team** | — | Production, Completed |

---

## Status Flow Diagram

```
╔═══════════════════════════════════════════════════════════════════════════════════════════╗
║                                    DESIGN WORKFLOW                                        ║
╚═══════════════════════════════════════════════════════════════════════════════════════════╝

 ┌──────────────────────────────────────────────────────────────────────────────────────────┐
 │                                  FASHION DESIGN TEAM                                     │
 │                                      (Blue Zone)                                         │
 │  ┌──────────────┐                                    ┌──────────────┐                    │
 │  │              │                                    │              │                    │
 │  │    DESIGN    │ ─────── Request Approval ────────▶ │    SAMPLE    │                   │
 │  │              │         (FD Team Approves)         │              │                    │
 │  └──────────────┘                                    └──────────────┘                    │
 │                                                             │                            │
 │                                                             │ Requirement: Techpack      │
 │                                                             │ Approval: MC Team          │
 └─────────────────────────────────────────────────────────────┼────────────────────────────┘
                                                               │
                                                               ▼
 ┌──────────────────────────────────────────────────────────────────────────────────────────┐
 │                                   MERCHANDISER TEAM                                      │
 │                                      (Green Zone)                                        │
 │                                                                                          │
 │  ┌──────────────┐          ┌────────────────────┐         ┌──────────────┐               │
 │  │              │          │                    │         │              │               │
 │  │ PRE-COSTING  │ ──────▶ │ MATERIAL COLLECTION│ ──────▶ │   SIZE SET   │               │
 │  │              │          │                    │         │              │               │
 │  └──────────────┘          └────────────────────┘         └──────────────┘               │
 │        │                          │                             │                        │
 │   Requirement:              Requirement:                  Requirement:                   │
 │   Pre-costing               Materials Ready               Size Set Approved              │
 │   Value Entered             (checkbox)                    + Product Linked               │
 │                                                                                          │
 │   NO Approval               NO Approval                   Approval: FD Team              │
 │   Needed                    Needed                        or Designer                    │
 │                                                                                          │
 └──────────────────────────────────────────────────────────────┼───────────────────────────┘
                                                                │
                                                                ▼
 ┌──────────────────────────────────────────────────────────────────────────────────────────┐
 │                                    PRODUCTION TEAM                                       │
 │                                     (Yellow Zone)                                        │
 │                                                                                          │
 │  ┌──────────────┐                                    ┌──────────────┐                    │
 │  │              │                                    │              │                    │
 │  │  PRODUCTION  │ ─────── Mark as Completed ───────▶ │  COMPLETED  │                    │
 │  │              │         (No Approval Needed)       │              │                    │
 │  └──────────────┘                                    └──────────────┘                    │
 │                                                                                          │
 │   PO Tracking Active                                  PO Tracking Active                 │
 │                                                                                          │
 └──────────────────────────────────────────────────────────────────────────────────────────┘


 ┌──────────────────────────────────────────────────────────────────────────────────────────┐
 │                                    SPECIAL STATUSES                                      │
 │                                                                                          │
 │  ┌──────────────┐         ┌──────────────┐                                               │
 │  │  CANCELLED   │         │    TRASH     │    Only Admin, FD Team, MC Team can move      │
 │  │              │         │              │    designs to these statuses                  │
 │  └──────────────┘         └──────────────┘                                               │
 │                                                                                          │
 └──────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Detailed Status Transitions

### 1. DESIGN → SAMPLE

| Item | Details |
|------|---------|
| **Action** | Request Approval |
| **Requirements** | None |
| **Approval Required** | YES |
| **Who Approves** | FD Team (302068) or Admin (62375) |
| **Documents Needed** | Design photos |

---

### 2. SAMPLE → PRE-COSTING

| Item | Details |
|------|---------|
| **Action** | Request Approval |
| **Requirements** | At least 1 Techpack must be uploaded |
| **Approval Required** | YES |
| **Who Approves** | MC Team (3137, 346709, 346710) or Admin (62375) |
| **Documents Needed** | Techpack (PDF or Image) |

---

### 3. PRE-COSTING → MATERIAL COLLECTION

| Item | Details |
|------|---------|
| **Action** | Direct Move (Click Button) |
| **Requirements** | Pre-costing value must be entered (> 0) |
| **Approval Required** | NO |
| **Who Can Move** | Any user with access |
| **Data Needed** | Pre-costing amount in BDT |

---

### 4. MATERIAL COLLECTION → SIZE SET

| Item | Details |
|------|---------|
| **Action** | Direct Move (Click Button) |
| **Requirements** | Materials must be marked as ready (checkbox) |
| **Approval Required** | NO |
| **Who Can Move** | Any user with access |
| **Data Needed** | Material readiness confirmation |

---

### 5. SIZE SET → PRODUCTION

| Item | Details |
|------|---------|
| **Action** | Request Approval |
| **Requirements** | Size set must be approved (checkbox) |
| **Approval Required** | YES |
| **Who Approves** | FD Team (302068), Designer (owner), or Admin (62375) |
| **Data Needed** | Size set approval, Product linked (for PO tracking) |
| **Note** | PO tracking begins at this stage |

---

### 6. PRODUCTION → COMPLETED

| Item | Details |
|------|---------|
| **Action** | Direct Move (Click Button) |
| **Requirements** | None |
| **Approval Required** | NO |
| **Who Can Move** | Any user with access |

---

## Approval Permission Matrix

| Current Status | Pending Approval For | Who Can Approve/Deny |
|---------------|---------------------|---------------------|
| Design | Moving to Sample | FD Team (302068), Admin (62375) |
| Sample | Moving to Pre-Costing | MC Team (3137, 346709, 346710), Admin (62375) |
| Size Set | Moving to Production | FD Team (302068), Designer (owner), Admin (62375) |

---

## Required Documents/Actions Checklist

| Before Leaving Status | Required Items |
|----------------------|----------------|
| **Design** | ☐ Design photos uploaded |
| **Sample** | ☐ Techpack uploaded (PDF/Image) - MANDATORY |
| **Pre-Costing** | ☐ Pre-costing value entered (amount > 0) |
| **Material Collection** | ☐ "Materials Ready" checkbox marked |
| **Size Set** | ☐ "Size Set Approved" checkbox marked |
| | ☐ Product linked (recommended for PO tracking) |
| **Production** | ☐ No requirements to complete |

---

## Quick Reference: Who Does What?

### FD Team (Fashion Design) - User ID: 302068
- Approves: Design → Sample transitions
- Approves: Size Set → Production transitions
- Can move designs to Cancelled/Trash
- Works in: Design, Sample stages

### MC Team (Merchandiser) - User IDs: 3137, 346709, 346710
- Approves: Sample → Pre-Costing transitions
- Can move designs to Cancelled/Trash
- Works in: Pre-Costing, Material Collection, Size Set stages
- Responsible for: Techpack review, Pre-costing, Material readiness

### Admin - User ID: 62375
- Full permission on all statuses
- Can approve/deny any transition
- Can move designs to Cancelled/Trash

### Designer (Owner)
- Can approve Size Set → Production for their own designs

---

## PO (Purchase Order) Tracking

PO tracking becomes active when a design reaches **Size Set** status.

| Status | PO Tracking |
|--------|-------------|
| Design | Not Active |
| Sample | Not Active |
| Pre-Costing | Not Active |
| Material Collection | Not Active |
| **Size Set** | **ACTIVE** - Link product recommended |
| **Production** | **ACTIVE** |
| **Completed** | **ACTIVE** |

**Note:** If a design reaches Size Set with a linked product but no PO, it will be flagged as "PO Pending".

---

## Workflow Summary Diagram (Simple Version)

```
    DESIGN ──▶ SAMPLE ──▶ PRE-COSTING ──▶ MATERIAL COLLECTION ──▶ SIZE SET ──▶ PRODUCTION ──▶ COMPLETED
       │          │            │                  │                  │            │
       │          │            │                  │                  │            │
    Approval   Approval     Direct             Direct            Approval      Direct
    Required   Required      Move               Move             Required       Move
       │          │            │                  │                  │            │
    FD Team    MC Team    Pre-cost           Materials          FD Team/         -
    Approves   Approves    Value              Ready            Designer
                          Required           Required           Approves
               Techpack
               Required
```

---

## Contact for System Issues

For technical issues with the Design Dashboard, contact your system administrator.

---

*Document Version: 1.0*
*Last Updated: January 2026*
