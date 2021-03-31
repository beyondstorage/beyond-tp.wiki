## fs

POSIX File System

| Name | Description | Required | Default |
| - | - | - | - |
| `work_dir` | common options, refer to [[work_dir]] | N | `/` |

## qingstor

QingStor Object Storage Service

| Name | Description | Required | Default |
| - | - | - | - |
| `work_dir` |  common options, refer to [[work_dir]] | N | `/` |
| `credential` | common options, refer to [[credential]] | Y | - |
| `endpoint` | common options, refer to [[endpoint]] | N | `https:qingstor.com` |
| `bucket_name` | QingStor Object Storage's bucket name | Y | - |