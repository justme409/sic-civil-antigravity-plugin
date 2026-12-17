---
name: get-started
description: >-
  Introduces Civil (SI Civil) and walks a user through signing in, opening
  interactive 3D models, payment claims, programmes, estimates, quality
  registers, and uploading initial tender packs in SI Civil. Use when the user
  mentions Civil, SI Civil or SIC Civil, asks how to connect or sign in, or
  asks about their civil project's 3D model, payment claims, hold points, ITPs,
  programme, estimate, lots, SWMS, method statements, risks, feasibility plans,
  or documents.
---

# Get started with Civil

Civil connects Antigravity to SI Civil (Super Intelligence Civil). SI Civil builds a civil construction job as a 3D model with every component, prices every component with regional labour, plant, and material rates, and links ITPs, SWMS, construction methods, programme, lots, and contractor payment claims.

## Sign in

1. In the Antigravity App or IDE, open Agent settings, go to Customizations, and choose **Authenticate** next to the Civil server. In CLI, run `/mcp` and authenticate `sic-civil`.
2. Sign in at `auth.sicivil.com` with your SI Civil account (or **Continue with Claude** where enabled) and choose **Sign in and allow**.
3. Directors, project managers, and Superintendents also enter a 6-digit code from their authenticator app.

## Interactive workspaces (inline and side pane)

- `open_3d_model`: interactive 3D civil model with orbit, pan, zoom, work-group/area filters, lot inspection, and lot conformance updates.
- `open_payment_claims`: interactive 3D contractor payment claims with click-to-claim lots, GST totals, and PDF/CSV invoice export.
- `open_programme`: construction programme Gantt and breakdown grouped by Work Area or Work Type.
- `open_estimate`: cost estimate pivoting between Work Type and Work Area with Labour, Plant, and regional Materials columns.
- `open_quality_safety`: interactive Lots, ITPs, and SWMS workspace.
- `open_tender_upload`: initial tender intake form, uploaded file tracker, and full-folder upload link.

## Read and action tools

- `my_projects`, `list_feasibility_plans`, `project_status`, `whats_waiting`
- `find_documents`, `read_document`, `search_project`
- `hold_witness_schedule`, `lot_status`, `programme_position`, `list_risks`
- `update_lot_status`, `update_payment_claim`, `start_tender_upload`, `attach_tender_files`, `upload_project_document`, `add_comment`

Name the document, ITP item, lot, or milestone each answer comes from. What a person sees follows their role.
