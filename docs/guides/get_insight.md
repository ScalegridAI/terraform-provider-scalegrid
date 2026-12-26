---
page_title: "get_insight"
description: |-
  Get Insight
---

# get_insight

See the [`scalegrid_operation` resource documentation](../resources/operation#get_insight) for the full reference.

**HTTP:** `GET /scalegridserviceclusters/{scalegridServiceClusterUid}/insights/{insightUid}`

## Terraform Example

```terraform
resource "scalegrid_operation" "example" {
  operation_id = "get_insight"
  path_params = {
    scalegridServiceClusterUid = "00000000-0000-0000-0000-000000000001"
    insightUid = "00000000-0000-0000-0000-000000000001"
  }
}
```
