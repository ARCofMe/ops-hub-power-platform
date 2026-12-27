# ARCOM OPS HUB 1.0.0.19 export checkpoint

Source: private unmanaged development export `ARCOMOPSHUB_1_0_0_19.zip`.

SHA-256: `f20a5c6322469d65a4c15d5aee4871abadac00803689b66064599cae49b86c09`

This inventory records packaged components. It does not establish live activation, runtime verification, or deployability. Keep the original archive in private storage.

## Workflows

- `A01-INT-BF-CHILD-SyncTechnicians-4DFE1332-EDF8-F111-A2CE-70A8A5AF3252.json`
- `A02-INT-BF-CHILD-ResolveServiceLocation-1E818406-E8DE-F111-84E7-7CED8D717FA5.json`
- `A03-INT-BF-CHILD-UpsertServiceRequest-4CFE1332-EDF8-F111-A2CE-70A8A5AF3252.json`
- `A04-INT-BF-CHILD-SyncServiceMaterials-178B2C32-D5FA-F111-A2CE-70A8A5AF3252.json`
- `A05-INT-BF-UpsertAssignment-6B4EC8B0-73E8-F111-84E9-70A8A5AF3252.json`
- `A06-INT-BF-CHILD-SyncTechnicianDay-188B2C32-D5FA-F111-A2CE-70A8A5AF3252.json`
- `A07-INT-BF-CHILD-SyncServiceRequestsbyFilter-ACA1931E-92FC-F111-A2CE-70A8A5AF3252.json`
- `A08-INT-BF-ORCH-RefreshAssignmentDateRange-1F912299-D2FC-F111-A2CE-70A8A5AF3252.json`
- `A09-INT-BF-ORCH-ScheduledBlueFolderRefresh-F3F2188C-97FD-F111-A2CE-70A8A5AF3252.json`
- `B01-RD-CHILD-AssessSRReadiness-DD226C55-61FE-F111-A2CE-70A8A5AF3252.json`
- `B02-RD-ACTION-MarkServiceRequestReady-DC226C55-61FE-F111-A2CE-70A8A5AF3252.json`
- `B03-RD-AUTO-RefreshReadinessProjection-287F7BFC-65FE-F111-A2CE-70A8A5AF3252.json`
- `B04-RD-AUTO-TomorrowsDispatchReview-CFB66AE3-75E8-F111-84E9-70A8A5AF3252.json`
- `BF-WeeklyAssignmentSync-A2950C46-A4C4-F111-AAAD-000D3A3083C4.json`
- `BlueFolder-ManualSyncTest-EFBCC06F-F4BF-F111-AAAF-00224802911B.json`
- `D01-FD-ACTION-StartVisit-15D0258F-AB00-F211-A2CE-70A8A5AF3252.json`
- `D02-FD-ACTION-CompleteorEndVisit-628874FA-C900-F211-A2CE-70A8A5AF3252.json`
- `D03-FD-AUTO-VisitOutcomeandExceptionHandoff-5FD9FE64-5001-F211-A2CE-70A8A5AF3252.json`
- `E01-RD-CHILD-GeocodeServiceLocation-14D0258F-AB00-F211-A2CE-70A8A5AF3252.json`
- `E02-RD-CHILD-ClassifyServiceTerritory-A8567F03-B300-F211-A2CE-70A8A5AF3252.json`
- `E03-RD-CHILD-AssessAppointmentFeasibility-54198F6B-B400-F211-A2CE-70A8A5AF3252.json`
- `E04-RD-ACTION-PublishAppointment-CF41D5EF-B600-F211-A2CE-70A8A5AF3252.json`
- `E05-RD-ACTION-RescheduleorCreateReturnAppointment-2C28EBFB-6101-F211-A2CE-70A8A5AF3252.json`
- `F01-RD-ACTION-CreateNativeServiceRequest-60D9FE64-5001-F211-A2CE-70A8A5AF3252.json`
- `F02-RD-AUTO-IntakeServiceRequestEmail-F66DD315-5A01-F211-A2CE-70A8A5AF3252.json`
- `F03-OPS-AUTO-DispatchandPartsAttentionNotification-D21E87B8-5B01-F211-A2CE-70A8A5AF3252.json`
- `F04-RD-AUTO-CustomerAppointmentNotifications-EF2C4B69-3802-F211-B015-70A8A5AF3252.json`
- `FieldDesk_SaveWaiverSignature-59874D7B-22C8-F111-AAAD-000D3A3083C4.json`
- `GetBFUsers-1188A72D-68C6-F111-AAAD-000D3A3083C4.json`
- `INT-BF-TEST-CallUpsertAssignment-B43F58EB-73E8-F111-84E9-70A8A5AF3252.json`
- `RouteDesk-ScheduledBlueFolderSync-BD543DAA-B9DF-F111-84E7-70A8A5AF3252.json`
- `RouteDesk-SyncBlueFolderServiceRequests-A1376436-24D9-F111-A05B-7CED8D717FA5.json`
- `RouteDesk-SyncOpenServiceRequests-97330E22-4DD9-F111-A05B-7CED8D717FA5.json`
- `RouteDeskTestLocationResolver-E91907D7-E8DE-F111-84E7-7CED8D717FA5.json`
- `SyncBFTechnicians-Scheduled-CD603729-93C6-F111-AAAD-000D3A3083C4.json`

## Dataverse tables

- `Account`
- `arcom_Assignment`
- `arcom_JobException`
- `arcom_JobPhoto`
- `arcom_PartDisposition`
- `arcom_PartRequest`
- `arcom_PartRequestLines`
- `arcom_ServiceMaterial`
- `arcom_ServiceRequest`
- `arcom_ServiceRequestContact`
- `arcom_ServiceRequestTags`
- `arcom_ServiceTags`
- `arcom_ServiceWaivers`
- `arcom_Technician`
- `arcom_TechnicianNote`
- `arcom_TechnicianZoneAssignment`
- `arcom_Visit`
- `Contact`
- `cr746_ActiveVisitClaim`
- `cr746_InventoryLots`
- `cr746_LocationContact`
- `cr746_PurchaseOrder`
- `cr746_PurchaseOrderLine`
- `cr746_PurchaseReceipt`
- `cr746_ReadinessBlocker`
- `cr746_RoutePlace`
- `cr746_ServiceLocation`
- `cr746_ServiceTerritory`
- `cr746_ServiceTerritoryArea`
- `cr746_ServiceZone`
- `cr746_StockAllocations`
- `cr746_Suppliers`
- `cr746_TechnicianRouteDay`
- `cr746_VehicleAssignments`
- `cr746_VehicleIssues`
- `cr746_VehicleMaintenanceRecords`
- `cr746_VehicleMileageLogs`
- `cr746_Vehicles`
- `SystemUser`

## Construction status

- The archive includes A01-A09, B01-B04, D01-D03, E01-E05 and F01-F04 workflow definitions.

- C02 was resumed after export. This archive is the baseline before its input-validation batch.

- The package includes the BlueFolder and Geoapify connector definitions and both FieldDesk and RouteDesk Canvas apps. Raw workflow, connector, Canvas, plan and customization payloads are kept in the private export.

- Preserve the 1.0.0.14 source checkpoint for historical comparison. This inventory is a newer component reference for construction, with flow testing and cutover tracked separately.
