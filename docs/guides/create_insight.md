---
page_title: "create_insight"
description: |-
  Create Insight
---

# create_insight

See the [`scalegrid_operation` resource documentation](../resources/operation#create_insight) for the full reference.

**HTTP:** `POST /scalegridserviceclusters/{scalegridServiceClusterUid}/insight`

## Terraform Example

```terraform
resource "scalegrid_operation" "example" {
  operation_id = "create_insight"
  path_params = {
    scalegridServiceClusterUid = "00000000-0000-0000-0000-000000000001"
  }
  body_json = "{\"organizationUid\":\"e2e-smoke\",\"scalegridServiceClusterUid\":\"e2e-smoke\",\"scalegridService\":\"RABBIT_MQ\",\"insightsWindowInDays\":0,\"datasource\":\"e2e-smoke\",\"persist\":false,\"insightsWindowInHours\":0,\"insightsIntervalStart\":\"e2e-smoke\",\"insightsIntervalEnd\":\"e2e-smoke\"}"
}
```
