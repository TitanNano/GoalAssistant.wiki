## Goals

Error Code Base: 001

### /api/v1/goals/{id}

#### GET Filters

| Name | Type | Invalid |
| --- | --- | --- |
| isFinished | boolean | 001.201 |

##### Trait

| Name | Type | Missing | Invalid |
| --- | --- | --- | --- |
| \_id | string | 001.001 | 001.101 |
| title | string | 001.002 | 001.102 |
| steps | Step[] |   | 001.103 |
| dueTo | number |   | 001.104 |
| public | boolean | 001.005 | 001.105 |
| description | string | 001.006 | 001.106 |
| isFinished | boolean | 001.007 | 001.107 |
| owner | string | 001.008 | 001.108 |

## Step

Error Code Base: 002

### /api/v1/steps

#### Trait

| Name | Type | Missing | Invalid |
| --- | --- | --- | --- |
| \_id | string | 002.001 | 002.101 |
| title | string | 002.002 | 002.102 |
| dueTo | number |   | 002.103 |
| noteData | string |   | 002.104 |

