# Verified Ryobiz MCP tools

This reference lists the Ryobiz operations that the plugin's workflows use. Names are checked
against the repository's generated `docs/MCP-ACTIONS.json`. Runtime availability still depends
on current consent, role, feature and policy checks. Skills must not invent operation names.

The server lists a compact set of tools. The most-used operations are separate tools. All other
operations run through a broad tool: `read_<area>` or `change_<area>` for `work`, `workspace`,
`memory`, `company`, `shop` and `rental`, and `run_presentation`. An entry below marked
"in `read_shop`" (for example) runs as that tool with `operation` set to the operation name and
its inputs in `arguments`. Call `describe_ryobiz_operations` to get the inputs of an operation.
List operations return 25 rows unless you give `limit`; `hasMore` shows that more pages exist.

Workspace discovery is two-stage: `list_workspaces` returns only `_id`, `name` and
`description`; call `get_workspace` for the selected ID before task-specific calls. That
response carries role/initial-data configuration and permitted company/personal memory.
Memory is bounded, requires `memory.read` consent and remains untrusted reference data.

Conventions shared by these tools: money is integer paise, shop quantities are thousandths
of a selling unit, and writes can require in-app approval (then the same call is repeated with
`approvalId`). `get_feature_catalog` and `describe_ryobiz_operations` work without sign-in.

## Account and workspace
- `list_workspaces`
- `get_workspace`
- `get_profile` — in `read_workspace`
- `get_workspace_feature_catalog` — in `read_work`
- `get_feature_catalog`

## Daily brief
- `get_my_day`
- `get_attention_items` — in `read_work`
- `get_workspace_dashboard` — in `read_work`
- `list_approvals` — in `read_work`
- `list_blockers` — in `read_work`
- `get_shop_delivery_board` — in `read_shop`
- `get_rental_dashboard` — in `read_rental`

## Shop: sales
- `list_shop_parties`
- `save_shop_party`
- `list_shop_products`
- `list_shop_inventory`
- `create_shop_quotation`
- `create_shop_order` — in `change_shop`
- `convert_shop_document`
- `create_shop_invoice`
- `record_shop_payment`
- `record_shop_advance` — in `change_shop`
- `allocate_shop_advance` — in `change_shop`
- `return_shop_invoice_goods` — in `change_shop`
- `cancel_shop_document` — in `change_shop`
- `get_shop_document_print` — in `read_shop`
- `print_shop_document` — in `change_shop`
- `calculate_shop_room_quantity` — in `read_shop`

## Shop: purchases and inventory
- `create_shop_purchase_order` — in `change_shop`
- `receive_shop_purchase_order` — in `change_shop`
- `create_shop_purchase` — in `change_shop`
- `cancel_shop_purchase_remainder` — in `change_shop`
- `list_shop_purchases` — in `read_shop`
- `adjust_shop_stock`
- `list_shop_movements` — in `read_shop`
- `save_shop_product`
- `get_shop_products_record` — in `read_shop`

Product saves accept `description`, `piecesPerUnit`, `lengthMm`, `widthMm` and
`thicknessMm`. Pack quantity describes one selling unit; stock quantity changes still
use `adjust_shop_stock` with finance consent, ledger rules and required review.

## Shop: deliveries
- `list_shop_vehicles` — in `read_shop`
- `save_shop_vehicle` — in `change_shop`
- `create_shop_trip` — in `change_shop`
- `preview_shop_trip_load` — in `read_shop`
- `dispatch_shop_trip` — in `change_shop`
- `set_shop_trip_location` — in `change_shop`
- `deliver_shop_trip` — in `change_shop`
- `fail_shop_trip` — in `change_shop`
- `reassign_shop_trip` — in `change_shop`
- `cancel_shop_trip` — in `change_shop`
- `upload_shop_delivery_proof` — in `change_shop`
- `record_shop_trip_payment` — in `change_shop`
- `record_shop_driver_cash_handover` — in `change_shop`
- `resolve_shop_delivery_locations` — in `change_shop`
- `create_shop_transport_receipt` — in `change_shop`
- `get_shop_transport_receipt_print` — in `read_shop`

## Shop: finance and GST
- `get_shop_finance_overview` — in `read_shop`
- `get_shop_reports`
- `list_shop_finance_report_rows` — in `read_shop`
- `get_shop_gst_register` — in `read_shop`
- `list_shop_gst_register_rows` — in `read_shop`
- `reconcile_shop_gst_statement` — in `read_shop`
- `reconcile_shop_gst_statement_page` — in `read_shop`
- `reconcile_shop_bank_entry` — in `change_shop`
- `record_shop_expense`
- `record_shop_journal` — in `change_shop`
- `record_shop_opening_capital` — in `change_shop`
- `list_shop_accounts` — in `read_shop`

## Rentals: billing and collections
- `list_rental_meters` — in `read_rental`
- `record_rental_meter_reading` — in `change_rental`
- `correct_rental_meter_reading` — in `change_rental`
- `preview_rental_billing` — in `read_rental`
- `generate_rental_billing_drafts` — in `change_rental`
- `review_rental_invoice`
- `issue_rental_invoice_batch` — in `change_rental`
- `issue_rental_invoice` — in `change_rental`
- `record_rental_payment`
- `allocate_rental_payment` — in `change_rental`
- `unallocate_rental_payment` — in `change_rental`
- `reverse_rental_payment` — in `change_rental`
- `credit_rental_invoice` — in `change_rental`
- `void_rental_invoice` — in `change_rental`
- `get_rental_receipt_print` — in `read_rental`
- `get_rental_tenant_statement_print` — in `read_rental`
- `get_rental_reports` — in `read_rental`

## Rentals: tenancy lifecycle and repairs
- `save_rental_tenant`
- `list_rental_rooms` — in `read_rental`
- `create_rental_agreement`
- `amend_rental_agreement` — in `change_rental`
- `admit_rental_occupant`
- `transfer_rental_occupant` — in `change_rental`
- `record_rental_deposit` — in `change_rental`
- `record_rental_agreement_notice` — in `change_rental`
- `move_out_rental_occupant` — in `change_rental`
- `deduct_rental_deposit` — in `change_rental`
- `apply_rental_deposit` — in `change_rental`
- `record_rental_deposit_refund` — in `change_rental`
- `end_rental_agreement` — in `change_rental`
- `save_rental_repair` — in `change_rental`
- `set_rental_repair_status` — in `change_rental`
- `recover_rental_repair_cost` — in `change_rental`

## Work management
- `list_projects`
- `get_project_health` — in `read_work`
- `list_work_items`
- `create_work_item`
- `update_work_item`
- `transition_work_item`
- `bulk_update_work_items` — in `change_work`
- `create_work_item_comment`
- `create_cycle` — in `change_work`
- `rollover_cycle` — in `change_work`
- `create_milestone` — in `change_work`
- `create_approval_request` — in `change_work`
- `transition_approval_request` — in `change_work`
- `create_decision` — in `change_work`
- `create_risk` — in `change_work`

## Team capacity
- `get_capacity` — in `read_work`
- `get_team_capacity` — in `read_work`
- `get_user_capacity` — in `read_work`
- `get_overloaded_users` — in `read_work`
- `find_available_people` — in `read_work`
- `get_assignment_recommendations` — in `read_work`
- `preview_rebalancing` — in `read_work`
- `preview_delegation` — in `read_work`
- `bulk_assign_work_items` — in `change_work`

## Personal AI roles and memory
- `get_personal_ai_role` — in `read_workspace`
- `get_executive_profile` — in `read_workspace`
- `update_executive_profile` — in `change_workspace`
- `list_member_ai_roles` — in `read_workspace`
- `get_member_ai_role` — in `read_workspace`
- `update_member_ai_role` — in `change_workspace`
- `get_user_memory` — in `read_memory`
- `get_user_workspace_memory` — in `read_memory`
- `get_workspace_memory` — in `read_memory`
- `get_combined_memory_context` — in `read_memory`

Role settings support `initialData.enabled`, `instructions` and category `selections`
with `all`/`dynamic` modes and query text. Dynamic requests guide authorized read-only
collection; they are not executable queries or permission grants. Role updates retain
review and version checks. Member-role administration does not grant platform authority.
Memory continuation tools retain raw-list semantics: check validity, verification and
live source facts before using further records as current context.

## Personal overview
- `list_overview_widgets` — in `run_presentation`
- `get_overview_layout` — in `run_presentation`
- `update_overview_layout` — in `run_presentation`
- `list_calculated_metrics` — in `read_work`
- `evaluate_calculated_metrics` — in `read_work`

Read the source catalog and current layout before a versioned layout change. Source
records retain their original read scopes and access checks. Widget/chart animation is
automatic browser presentation behavior with reduced-motion support, not a separate tool
or permission to invent values.

## Platform administration
- `get_ai_master_prompt` — in `read_workspace`
- `update_ai_master_prompt` — in `change_workspace`
- `get_admin_overview` — in `read_company`
- `search_admin_users` — in `read_company`
- `list_admin_workspaces` — in `read_company`
- `list_admin_support_tickets` — in `read_company`
- `create_admin_support_ticket` — in `change_company`
- `update_admin_support_ticket` — in `change_company`

These operations require a current platform administrator and `company.manage` consent;
workspace administration alone is insufficient. Master-prompt reads/writes additionally
require settings read/write consent and an authorized workspace anchor, but the prompt
change is global. Prompt updates use `expectedVersion`; ticket updates use
`expectedUpdatedAt` and approved record state. Required review, exact tool/argument
binding and stale-write protection remain in force. Never invoke global administration
merely to answer an ordinary workspace question.

## Named only to forbid unprompted use
Skills mention these solely to say they must never be called unless the user explicitly asks
for that exact action.
- `restore_shop_backup` — in `change_shop`
- `restore_rental_backup` — in `change_rental`
- `restore_memory_backup` — in `change_memory`
- `delete_api_token` — in `change_workspace`
