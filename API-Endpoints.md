| Action          | Endpoint             | Request Type |
|-----------------|----------------------|--------------|
| 1. Add crumb    | `/crumbs`            | POST         |
| 2. Delete crumb | `/crumbs/<id>`       | DELETE       |
| 3. Update crumb | `/crumbs/<id>`       | PATCH        |
| 4. Get crumbs   | `/users/<id>/crumbs` | GET          |

# Crumbs
## Create
### Parameters
* latitude (`float`): Latitude of the breadcrumb's location
* longitude (`float`): Longitude of the breadcrumb's location
* user_id (`int`): Facebook ID of the user
* timestamp (`int`): Unix time when the breadcrumb is dropped
* message (`string`): Optional message attached to the breadcrumb

## Get
### Parameters
* latitude (`float`): Latitude of the breadcrumb's location
* longitude (`float`): Longitude of the breadcrumb's location
* user_id (`int`): Facebook ID of the user
* offset (`int`): offset the first crumb to return
* limit (`int`): number of crumbs to return

### Response
* Crumbs (`JSON Array`): Array of Crumb JSON objects
 * latitude (`float`): Latitude of the breadcrumb's location
 * longitude (`float`): Longitude of the breadcrumb's location
 * message (`string`): Notes associated with the crumb
 * user_id (`int`): Facebook ID of the user
 * name: name of the user