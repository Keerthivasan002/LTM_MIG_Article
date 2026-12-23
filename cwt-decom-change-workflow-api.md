# CWT server decommission change workflow API

Create a Standard change from a Server Automation Request and associate it back to the SR.

Freshservice Workflow Automator cannot select a change template or tick **Capture details from parent ticket**. Recreate both in the API:

- Put the Step 1 or Step 2 template values in the create-change body.
- Copy parent SR values with workflow placeholders.

Use a **Web Request** node, not a plain webhook. A webhook cannot read the new change ID, so it cannot associate the SR afterward.

Sandbox IDs below are for `amexgbt-sandbox.freshservice.com`. **Standard** is `change_type: 7`. `2` is **Egencia Standard**.

The Step 1 and Step 2 field values come from live changes created with these templates:

- `APPROVED STANDARD CHANGE - CWT - Decommission change for server (Decom Step 1 of 2)`
- `APPROVED STANDARD CHANGE - CWT - Decommission change for server (Decom Step 2 of 2)`

## APIs

Auth for both calls: Basic. Username = Freshservice API key. Password = `X`.

Header: `Content-Type: application/json`

### 1. Create the change

`POST https://amexgbt-sandbox.freshservice.com/api/v2/changes`

### 2. Associate it to the SR

`PUT https://amexgbt-sandbox.freshservice.com/api/v2/tickets/{{ticket.id_numeric}}`

```json
{
  "change_initiated_by_ticket": {
    "display_id": 1864
  }
}
```

Replace `1864` with `$.change.id` from the create response. In the workflow, parse that with a JSON Parser node.

Use `{{ticket.id_numeric}}` in API URLs and ID fields. `{{ticket.id}}` returns `SR-75910`.

## Step 1 payload

Use this when the SR is **Server Decommission** and the description is Part 1 / Step 1.

```json
{
  "workspace_id": 2,
  "email": "{{ticket.requester.email}}",
  "subject": "APPROVED STANDARD CHANGE - CWT - Decommission change for server (Decom Step 1 of 2)",
  "description": "Decommission change for server (Decom Step 1 of 2)<br>Based on the request, we have initiated the Decommission process via standard change.<br>Parent SR: {{ticket.id}}<br>Requester: {{ticket.requester.name}}<br>{{ticket.service_item_fields}}",
  "change_type": 7,
  "status": 1,
  "priority": 1,
  "impact": 1,
  "risk": 1,
  "group_id": 33000162223,
  "planned_start_date": "2026-12-24T10:00:00Z",
  "planned_end_date": "2026-12-27T10:00:00Z",
  "custom_fields": {
    "environment_type": "Production",
    "jadr_request_number": "{{ticket.id_numeric}}",
    "has_this_change_been_tested_in_the_lower_environment": "No",
    "information": "Initiated from {{ticket.id}}",
    "is_new_code_being_deployed_to_applications": "No",
    "does_change_activity_impact_security": "No",
    "does_this_changecreate_a_risk_to_gbt_data": "No",
    "does_this_change_diminish_or_remove_security_controls_in_place": "No",
    "does_this_changemodify_human_or_nonhuman_account_privileges": "No",
    "will_this_change_impact_traveler_care_at_all": "No",
    "does_this_change_require_downtime": "Yes",
    "msf_business_unit": ["CWT"],
    "is_this_a_change_to_a_pcicde_environment": "No",
    "will_this_change_impact_3rd_parties_or_gbt_outsource_vendors": "No",
    "is_there_a_possibility_of_loss_or_exposure_of_privacy_andor_pci_data_if_the_change_fails": "No",
    "are_there_ports_being_opened_that_are_considered_high_risk": "No",
    "is_this_a_change_for_epaas_environment": "No",
    "is_this_change_for_aws_networking": "No",
    "will_this_impact_services_gbt_uses_to_support_its_customers": "No"
  },
  "planning_fields": {
    "reason_for_change": {
      "description": "Decommission change for server (Decom Step 1 of 2)"
    },
    "change_impact": {
      "description": "PERMANENT OUTAGE: These server will be shutdown as part of this change request. There will be a minimum 5-day grace period prior to moving onto the next phase."
    },
    "rollout_plan": {
      "description": "Cloud Operations Tasks<br>1. Update CMDB CI status to DE-COMMISSIONING<br>2. For virtual: Append \"_decommissioning\" to VM name. Move the guest within the vCenter inventory to the appropriate Decommissioning folder.<br>3. Logon to the server to shut it down properly. Server is to be shutdown for minimum 7-day waiting period prior to initiating the final DECOM change.<br>4. Virtual machines need to have all network interfaces disabled and \"reconnect at power-on\" unchecked.<br>Closing this CR will update the status of the CI(s) within CMDB to DE-COMMISSIONING."
    },
    "backout_plan": {
      "description": "Power on server. Add to monitoring tools. Enable backup routines. Remove appended name from guest within vcenter. Remove/Reverse proposed changes from CI within CMDB."
    },
    "custom_fields": {
      "cfp_validation_plan": {
        "description": "Ensure that the servers are powered off and not replying to network ping requests. Ensure that the CI has the proper CMDB status (DE-COMMISSIONING) once this change ticket is closed."
      }
    }
  }
}
```

## Step 2 payload

Use this for **Decom Step 2 of 2**.

```json
{
  "workspace_id": 2,
  "email": "{{ticket.requester.email}}",
  "subject": "APPROVED STANDARD CHANGE - CWT - Decommission change for server (Decom Step 2 of 2)",
  "description": "Decommission Change (Step 2 of 2)<br>Decommission the following server(s) from parent SR {{ticket.id}}.<br>Requester: {{ticket.requester.name}}<br>{{ticket.service_item_fields}}",
  "change_type": 7,
  "status": 1,
  "priority": 1,
  "impact": 1,
  "risk": 1,
  "group_id": 33000162223,
  "planned_start_date": "2026-12-27T10:00:00Z",
  "planned_end_date": "2026-12-27T12:00:00Z",
  "custom_fields": {
    "environment_type": "Production",
    "jadr_request_number": "{{ticket.id_numeric}}",
    "has_this_change_been_tested_in_the_lower_environment": "Yes",
    "information": "NA",
    "is_new_code_being_deployed_to_applications": "No",
    "does_change_activity_impact_security": "No",
    "does_this_changecreate_a_risk_to_gbt_data": "No",
    "does_this_change_diminish_or_remove_security_controls_in_place": "No",
    "does_this_changemodify_human_or_nonhuman_account_privileges": "No",
    "will_this_change_impact_traveler_care_at_all": "No",
    "does_this_change_require_downtime": "No",
    "msf_business_unit": ["CWT"],
    "is_this_a_change_to_a_pcicde_environment": "No",
    "will_this_change_impact_3rd_parties_or_gbt_outsource_vendors": "No",
    "is_there_a_possibility_of_loss_or_exposure_of_privacy_andor_pci_data_if_the_change_fails": "No",
    "are_there_ports_being_opened_that_are_considered_high_risk": "No",
    "is_this_a_change_for_epaas_environment": "No",
    "is_this_change_for_aws_networking": "No",
    "will_this_impact_services_gbt_uses_to_support_its_customers": "No"
  },
  "planning_fields": {
    "reason_for_change": {
      "description": "Decommission Change (Step 2 of 2); Decommission the following server(s) from {{ticket.id}}"
    },
    "change_impact": {
      "description": "None server is no longer needed"
    },
    "rollout_plan": {
      "description": "Cloud Operations Tasks<br>1. Delete from the Monitoring tool (Appdynamics)<br>2. Update CMDB CI status to RETIRED<br>3. Submit requests to Delete IP/DNS, Remove firewall rules, Remove from Backup, Remove from CS/SEIM Consoles<br>4. Remove guest VM from vCenter using delete from disk<br>5. For Windows servers, delete AD objects: computer object and privileged security group (ADMIN.servername)<br>6. Physical machines need to have all power cables disconnected<br>Closing this CR will update the status of the CI(s) within CMDB to RETIRED."
    },
    "backout_plan": {
      "description": "Restore from backup and cancel all of the RITMs and proposed CMDB changes, recreate the active directory objects, join the restored guest to a workgroup, rejoin the domain, remove the orphaned SID from the local administrators group, then add in the new privileged security group, and add the computer object in AD to an SCCM collection."
    },
    "custom_fields": {
      "cfp_validation_plan": {
        "description": "Ensure that all tasks are executed accordingly. Ensure that the CI has the proper CMDB status (RETIRED) once this change ticket is closed."
      }
    }
  }
}
```

## Parent SR placeholders

| UI capture | Workflow value |
|---|---|
| Requester | `{{ticket.requester.email}}` |
| SR number | `{{ticket.id}}` / `{{ticket.id_numeric}}` |
| SR subject | `{{ticket.subject}}` |
| Requested item fields, including VM | `{{ticket.service_item_fields}}` |

## Workflow order

1. Ticket workflow: **Service Request is raised**, requested item is **Server Automation Request**, **Request Type** is **Server Decommission**.
2. Branch on Part 1 vs Part 2.
3. Web Request `POST` the matching payload.
4. JSON Parser: `$.change.id`.
5. Web Request `PUT` the associate body to `/api/v2/tickets/{{ticket.id_numeric}}`.

Replace the sample planned dates with the workflow run time. For SR-75910, Step 1 should cover the 3-day scream test.

Testing a Web Request creates a real sandbox change. Use a test SR, then confirm the change is linked on the SR **Associations** tab.

## Sandbox vs live

| Item | Sandbox | Live |
|---|---|---|
| Domain | `amexgbt-sandbox.freshservice.com` | `amexgbt.freshservice.com` |
| Workspace | `2` | `2` |
| Group | `33000162223` CWT Cloud Operations | `17000393502` CWT Cloud Operations |
| Required extra field | `jadr_request_number` | `group_id` |

On live, keep `group_id` in the payload because Group is required there.
