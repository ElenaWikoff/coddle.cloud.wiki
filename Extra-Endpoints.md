## Extra (Fun) Endpoints

These endpoints are not part of the core RESTful model routes like `/api/fish`, `/api/lures`, or `/api/locations`. Instead, they serve a variety of utility, quality-of-life, metadata, and project informational purposes. While not typically accessed by end users, they provide crucial functionality for developers and the frontend team.

---

### Redirect and Dev Endpoints

#### `/api`

* **Purpose**: Automatically redirects to the API documentation.
* **Behavior**: Performs a `302 Redirect` to `/api/docs/`.
* **Use case**: If a developer or user lands on `/api`, they're routed to helpful docs instead of seeing a blank page.

#### `/api/docs/`

* **Purpose**: Serves the HTML documentation (`introduction.html`) for the API.
* **Use case**: Convenient access to API overview for devs without needing external tools.

#### `/api/ping`

* **Purpose**: Simple health check endpoint.
* **Response**: `{"status": "backend alive"}`
* **Use case**: Used by frontend or deployment scripts to verify the backend is responsive.

---

### About Project Endpoint

#### `/api/about`

* **Purpose**: Provides metadata about the development team and project contributions.
* **Includes**:
  * A filtered list of members (excluding GitLab system users and bots)
  * Individual commit counts per user (via email matching)
  * Total number of commits and issues on the repository
* **Use case**:
  * Transparency on contributions
  * Fun way to credit contributors
  * Could be extended to power a “Team” page on the frontend

---

### Metadata Endpoints for Search Filtering

These endpoints generate dynamic filter options by querying distinct values from the database. This offloads computation from the frontend and ensures options are always up to date with backend data.

#### `/api/lures/searching_metadata`

* **Purpose**: Supplies filter and sort options for the lures page.
* **Returns**:
  * Filter keys: `type`, `application`, `fish_types`
  * Each key has deduplicated, sorted values (prepended with `"all"`)
  * Valid sort keys for frontend dropdowns
* **Use case**: Powers dropdowns and sorting menus on the Lures search interface.

#### `/api/fish/searching_metadata`

* **Purpose**: Supplies filter and range options for the fish page.
* **Returns**:
  * Filters: `type`, `distribution`, `environment`
  * Ranges: `length`, `weight`
  * Sort options based on ID, weight, and length
* **Use case**: Supports robust search and filter capabilities for fish listings.

---

### Quality of Life Endpoints

These endpoints enable the frontend to fetch only the data it needs, in a format it can use directly, thereby significantly reducing frontend logic and unnecessary payload size.

#### `/api/fish/fish_info`

* **Query Params**:
  * `fish_ids`: comma-separated list of fish IDs
  * `fields`: comma-separated list of desired attributes
* **Returns**: Minimal JSON objects with only the requested fields for each fish
* **Use case**: When showing related fish on another page (e.g., matched lures), the frontend can query just the necessary fields (e.g., `name`, `image_url`, `length`) instead of fetching entire fish objects.

#### `/api/lures/lure_info`

* **Query Params**:
  * `lure_ids`: comma-separated list of lure IDs
  * `fields`: comma-separated list of desired attributes
* **Returns**: Similar to `fish_info`, provides only requested fields for matching lure IDs
* **Special behavior**: Gracefully returns an empty list instead of erroring on invalid input (useful for edge cases)
* **Use case**: Enables contextual lure previews without requiring multiple API calls.

---

### Summary

These endpoints demonstrate a strong backend–frontend collaboration pattern:

| Type | Endpoint | Primary Consumer |
|------|----------|------------------|
| Redirect/Docs | `/api`, `/api/docs/` | Developers |
| Health check | `/api/ping` | DevOps, Frontend |
| Team stats | `/api/about` | Internal dashboards |
| Lure search meta | `/api/lures/searching_metadata` | Frontend (filters) |
| Fish search meta | `/api/fish/searching_metadata` | Frontend (filters) |
| Selective Fish Data | `/api/fish/fish_info` | Frontend optimization |
| Selective Lure Data | `/api/lures/lure_info` | Frontend optimization |

These endpoints aren’t essential to basic API functionality, but they’re incredibly useful. They enhance developer productivity, improve frontend performance, and make your API more ergonomic and maintainable overall.