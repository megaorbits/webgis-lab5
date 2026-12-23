# Web GIS Laboratory 5 Report — A Spatial API: Querying and Collecting Data with GeoDjango

**Name:** Muhammad Ahmad  
**Roll no.:** 538160  
**Course:** MS Remote Sensing and GIS — Web GIS  
**Institute:** Institute of Geographical Information Systems (IGIS), SCEE, NUST Islamabad  
**Instructor:** Dr. Shahid Nawaz Khan  
**Project folder:** `C:\webgis-lab\lab5`  
**Repository:** https://github.com/megaorbits/webgis-lab5  

### Application Endpoints (Local GeoDjango Server)

> **Note:** This GeoDjango + PostGIS application runs locally on `127.0.0.1:8000` (GitHub hosts the source code and report, not a live PostgreSQL/Django server). To open the local endpoints below, start the server first:
> ```powershell
> cd C:\webgis-lab\lab5
> .\venv\Scripts\Activate.ps1
> $env:WEBGIS_DB_PASSWORD = "postgres"
> python manage.py runserver
> ```

| Feature | Local Endpoint (requires `runserver`) | Implementation File (GitHub) | Verification |
| :--- | :--- | :--- | :--- |
| **Interactive Map** | `http://127.0.0.1:8000/` | [districts/templates/districts/map.html](districts/templates/districts/map.html) | [Map Screenshot](extra%20api%20screenshots/interactive%20map%20.png) |
| **API Root** | `http://127.0.0.1:8000/api/` | [webgis/urls.py](webgis/urls.py) | [API Root Screenshot](screenshots/02_api_root.png) |
| **Districts API (Read-Only)** | `http://127.0.0.1:8000/api/districts/` | [districts/views.py](districts/views.py) / [districts/serializers.py](districts/serializers.py) | [Districts API Screenshot](extra%20api%20screenshots/districts%20api.png) |
| **Districts Spatial & Attribute Filters** | `http://127.0.0.1:8000/api/districts/?province=Sindh` & `?in_bbox=74.0,31.2,74.7,31.8` | [districts/views.py](districts/views.py) | [Filter Screenshot](screenshots/03_spatial_filters.png) |
| **Facilities API (GET / POST)** | `http://127.0.0.1:8000/api/facilities/` | [facilities/views.py](facilities/views.py) / [facilities/serializers.py](facilities/serializers.py) | [Facilities API Screenshot](extra%20api%20screenshots/facilities%20api.png) |
| **Facilities 25 km Distance Filter** | `http://127.0.0.1:8000/api/facilities/?dist=25000&point=72.9906,33.6423` | [facilities/views.py](facilities/views.py) | [25 km Search Screenshot](screenshots/12_distance_search.png) |
| **Django GIS Admin** | `http://127.0.0.1:8000/admin/` | [facilities/admin.py](facilities/admin.py) / [districts/admin.py](districts/admin.py) | [Admin Screenshot](screenshots/06_facility_admin.png) |

---

## Executive Summary

This laboratory builds a full read-and-write spatial REST API using **Django REST Framework (DRF)** and **DRF-GIS**, backed by a **PostgreSQL / PostGIS** spatial database and an interactive **Leaflet** frontend. Building directly upon the foundation of Laboratory 4, the application addresses bandwidth efficiency through bounding-box spatial filtering (`InBBoxFilter`), supports attribute filtering (`django-filter`), and implements secure, validated point data collection with server-side PostGIS containment validation (`ST_Contains`), XSS escaping, CSRF enforcement, and 25 km proximity queries (`DistanceToPointFilter`).

---

## 1. Checkpoint Screenshots & Technical Deliverables

### Checkpoint 1 — Setup, Virtual Environment, and District Verification

The Lab 5 project was set up in `C:\webgis-lab\lab5` with a fresh Python virtual environment (`venv`, Python 3.13.16) without copying the Lab 4 virtual environment or `__pycache__` folders. The required API libraries (`djangorestframework`, `djangorestframework-gis`, and `django-filter`) were installed and recorded into `requirements.txt`.

**1.1** `pip freeze` output recording the exact installed library versions:
```text
asgiref==3.13.0
Django==6.1.2
django-filter==26.2
djangorestframework==3.18.3
djangorestframework-gis==1.3.0
psycopg==3.3.6
psycopg-binary==3.3.6
sqlparse==0.6.0
tzdata==2026.5
```

> **Version Note (per Lab 5 Manual Section 1.2):** `djangorestframework-gis==1.3.0` does not yet explicitly list Django 6.1 in its trove classifiers, though its dependency specification allows it. All Lab 5 endpoints, spatial filters, and serializers were tested and confirmed working with Django `6.1.2`, DRF `3.18.3`, `djangorestframework-gis 1.3.0`, and `django-filter 26.2` on PostgreSQL 18 / PostGIS 3.6.2 (GDAL 3.9.2, GEOS 3.14.1dev).

**1.2** PostGIS connection and district count check in the Django shell:
```powershell
python manage.py shell -c "from districts.models import District; print(District.objects.count())"
# Output: 160
```
This confirms that all 160 districts of Pakistan from the `webgis` PostGIS database are connected and operational.

![Checkpoint 1: Virtual Environment, pip freeze, and District Count (160)](screenshots/01_setup.png)

**1.3** Base GeoDjango District App Code (`districts/models.py`, `districts/load.py`, and `districts/admin.py` carried forward from Lab 4):

![Code: districts/models.py — District MultiPolygon Model](screenshots/code_districts_models.png)

![Code: districts/load.py — GeoJSON DataSource Loader for 160 Districts](screenshots/code_districts_load.png)

![Code: districts/admin.py — GeoDjango GISModelAdmin Registration](screenshots/code_districts_admin.png)

---

### Checkpoint 2 — District Spatial API and Browsable Interface

**2.1** `DistrictSerializer` in `districts/serializers.py` inherits from `GeoFeatureModelSerializer` with `geo_field = "geom"` and attributes `["id", "name", "province", "pcode", "pop_2023", "area_km2"]`. `DistrictViewSet` is configured as a `ReadOnlyModelViewSet` so administrative boundaries can be queried but never altered through the public API. `districts/urls.py` was removed and replaced by DRF's `DefaultRouter` in `webgis/urls.py`.

**2.2** Browsable API Root at `/api/`, detail view at `/api/districts/1/`, and FeatureCollection list view at `/api/districts/`:

![Checkpoint 2: DRF Browsable API Root (/api/)](screenshots/02_api_root.png)

![Checkpoint 2: Single District Instance in Browsable API (/api/districts/1/)](screenshots/02_district_api.png)

![Checkpoint 2: Districts API Endpoint GeoJSON FeatureCollection (/api/districts/)](extra%20api%20screenshots/districts%20api.png)

- **Network size of `/api/districts/?format=json` (all 160 districts):** **934,929 bytes (~913 KB)**.

---

### Checkpoint 3 — Dynamic Map Loading by View & Measurement Table

**3.1** In `districts/views.py`, `filter_backends = [InBBoxFilter, DjangoFilterBackend]` was implemented with `bbox_filter_field = "geom"`, `bbox_filter_include_overlapping = True`, and `filterset_fields = ["province"]`.
- Filtering by province `/api/districts/?province=Sindh` returns **29 districts**.
- Spatial bounding-box query `/api/districts/?in_bbox=74.0,31.2,74.7,31.8` returns the **4 districts** touching the Lahore bounding box (`Kasur`, `Nankana Sahib`, `Sheikhupura`, `Lahore`).

![Code: districts/views.py — DistrictViewSet with InBBoxFilter and DjangoFilterBackend](screenshots/code_districts_views.png)

![Checkpoint 3: Spatial Bounding-Box Filter Query (/api/districts/?in_bbox=...)](screenshots/03_spatial_filters.png)

**3.2** The Leaflet map (`districts/templates/districts/map.html`) uses a single reusable `L.geoJSON(null, ...)` layer that fetches only districts intersecting the current viewport on `moveend`, using `AbortController` to cancel superseded in-flight requests during rapid panning or zooming.

![Checkpoint 3: Dynamic Map View — Islamabad at Zoom 9 (37 districts in view, 184 KB)](screenshots/04_dynamic_map.png)

**3.3 Part 3 Performance Measurement Table:**

| View Description | Viewport / Bounding Box (W, S, E, N) | Districts in View | Response Size (Bytes) | Response Size (KB) | Bandwidth Reduction (%) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **/api/districts/?format=json, everything** | National Extent | 160 | 934,929 B | 913 KB | Baseline (0%) |
| **Initial view: Islamabad at zoom 9** | `71.2408, 32.6926, 74.7565, 34.4998` | 37 | 188,214 B | 184 KB | **79.9% savings** |
| **Zoomed out to zoom 6** | `55.4370, 22.7559, 83.5620, 37.6838` | 160 | 934,929 B | 913 KB | 0.0% savings |
| **Zoomed in on Lahore at zoom 11** | `73.9043, 31.3184, 74.7832, 31.7807` | 4 | 27,567 B | 27 KB | **97.1% savings** |

**3.4 Live Chrome DevTools Network Tab Inspections Across Zoom Scales:**
The screenshots below confirm live `?in_bbox=` XHR requests, HTTP `200 OK` responses, `AbortController` request cancellations during zoom transitions, and dramatic payload drops as the viewport zooms in (from 675 KB at regional zoom 6 down to 30 KB / 13 KB at city/sector scale):

![Figure 3.1: Zoom Level 6 with Chrome DevTools Network Tab (117 districts in view, 675 KB; AbortController cancellations visible)](screenshots/05a_zoom6_network.png)

![Figure 3.2: Zoom Level 9/10 Islamabad with Chrome DevTools Fetch/XHR Network Tab (in_bbox 200 OK Headers & Size)](screenshots/05b_zoom9_network.png)

![Figure 3.3: Zoom Level 11+ Close-Up Islamabad with Chrome DevTools Network Tab (2 districts in view, 13 KB)](screenshots/05c_zoom11_network.png)

---

### Checkpoint 4 — Facility Model, SQL Migration, and Admin

**4.1** The `Facility` model in `facilities/models.py` defines `name`, `kind` choices (`school`, `health`, `water`, `other`), `added = DateTimeField(auto_now_add=True)`, and `geom = PointField(srid=4326)`, with `verbose_name_plural = "facilities"` and `ordering = ["-added"]`. It is registered in `facilities/admin.py` using `admin.GISModelAdmin`.

**4.2** Output from `python manage.py sqlmigrate facilities 0001`:
```sql
BEGIN;
--
-- Create model Facility
--
CREATE TABLE "facilities_facility" (
    "id" bigint NOT NULL PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "name" varchar(100) NOT NULL,
    "kind" varchar(10) NOT NULL,
    "added" timestamp with time zone NOT NULL,
    "geom" geometry(POINT,4326) NOT NULL
);
CREATE INDEX "facilities_facility_geom_ba199118_id"
    ON "facilities_facility" USING GIST ("geom");
COMMIT;
```

**Comparison with Lab 4's `District` table (`python manage.py sqlmigrate districts 0001`):**
```sql
CREATE TABLE "districts_district" (
    "id" bigint NOT NULL PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "name" varchar(100) NOT NULL,
    "geom" geometry(MULTIPOLYGON,4326) NOT NULL
);
CREATE INDEX "districts_district_geom_4bac833c_id"
    ON "districts_district" USING GIST ("geom");
```
- **Geometry column (`Facility`):** `"geom" geometry(POINT,4326) NOT NULL` vs. `District`'s `"geom" geometry(MULTIPOLYGON,4326) NOT NULL`.
- **Spatial index (`Facility`):** `CREATE INDEX "facilities_facility_geom_ba199118_id" ON "facilities_facility" USING GIST ("geom");`
- **Architectural similarity:** Both tables store WGS 84 geographic coordinates (`SRID 4326`) and automatically create PostgreSQL **GiST** (`USING GIST`) spatial indexes so bounding-box (`InBBoxFilter`), containment (`geom__contains`), and distance (`ST_DWithin`) queries avoid full table scans.

**4.3** Initial facilities added through the Django Admin GIS map interface (including multiple points within 25 km of NUST, Islamabad):
1. `NUST Medical Centre` (`kind="health"`, Point: `[72.9880, 33.6440]`, Islamabad — within 25 km of NUST)
2. `Rawal Lake Filtration Plant` (`kind="water"`, Point: `[73.1250, 33.7020]`, Islamabad — within 25 km of NUST)
3. `Govt High School Model Town Lahore` (`kind="school"`, Point: `[74.3210, 31.4850]`, Lahore)

![Checkpoint 4: Facilities Admin List (/admin/facilities/facility/)](screenshots/06_facility_admin.png)

---

### Checkpoint 5 — Write-Enabled Facility API & Validation Rejection

**5.1** `FacilitySerializer` was implemented in `facilities/serializers.py`. The containing `district` is not stored in the database; instead it is computed dynamically by PostGIS (`District.objects.filter(geom__contains=facility.geom).first()`). `validate_geom()` rejects any point falling outside Pakistan's district polygons, and `read_only_fields = ["added"]` prevents clients from forging timestamps.

**5.2** `FacilityViewSet` restricts allowed methods via `http_method_names = ["get", "post", "head", "options"]`, blocking `DELETE`, `PUT`, and `PATCH` with `HTTP 405 Method Not Allowed` (`Method "DELETE" not allowed.`). Verified programmatically via `test_endpoints.py`:
- `DELETE /api/facilities/<id>/` → `HTTP 405 Method Not Allowed`
- `PUT /api/facilities/<id>/` → `HTTP 405 Method Not Allowed`

**5.3 Successful POST Submission:**
Submitting GeoJSON for `IGIS, NUST` via `/api/facilities/` (Raw data → `application/json`):
```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [72.9906, 33.6423] },
  "properties": { "name": "IGIS, NUST", "kind": "school" }
}
```
Result: **`HTTP 201 Created`** with dynamically computed `"district": "Islamabad"`.

![Checkpoint 5: Facility API 201 Created Response](screenshots/07_facility_api_success.png)

![Checkpoint 5: Facilities API Endpoint GeoJSON FeatureCollection (/api/facilities/)](extra%20api%20screenshots/facilities%20api.png)

**5.4 Three Required Validation Error Tests (Section 5.3):**
1. **Arabian Sea Coordinates `[64.0, 23.0]`:**
   - **Status:** `HTTP 400 Bad Request`
   - **Exact Error Message:** `{"geom": ["This point is not inside any district of Pakistan."]}`
2. **Invalid Kind `"kind": "castle"`:**
   - **Status:** `HTTP 400 Bad Request`
   - **Exact Error Message:** `{"kind": ["\"castle\" is not a valid choice."]}`
3. **Swapped NUST Coordinates `[33.6423, 72.9906]`:**
   - **Status:** `HTTP 400 Bad Request`
   - **Exact Error Message:** `{"geom": ["This point is not inside any district of Pakistan."]}`

![Checkpoint 5: Server-Side Validation Error Messages (HTTP 400 Bad Request)](screenshots/08_validation_errors.png)

---

### Checkpoint 6 — Interactive Facility Collection & Security Tests

**6.1 Leaflet Integration (`districts/templates/districts/map.html`):**
- Passes `DISTRICTS_URL = "{% url 'district-list' %}"`, `FACILITIES_URL = "{% url 'facility-list' %}"`, and `CSRF_TOKEN = "{{ csrf_token }}"` from Django into JavaScript.
- Renders facility circle markers in a dedicated `facilities` pane (`zIndex: 450`) above district polygons, styled by category (`school`: `#2563eb`, `health`: `#dc2626`, `water`: `#0891b2`, `other`: `#6b7280`) with `bubblingMouseEvents: false` so clicking a marker opens its popup without triggering a map click.
- Uses standard OpenStreetMap tiles (`https://tile.openstreetmap.org/{z}/{x}/{y}.png`) with `<meta name="referrer" content="origin">` and `referrerPolicy: 'origin'` for clean OSM tile rendering.
- Clicking in **Add a facility** mode opens the popup form, rounds coordinates to 5 decimal places (`~1 m` precision) in GeoJSON `[lng, lat]` order, and sends an asynchronous `POST` with `Content-Type: application/json` and `X-CSRFToken: CSRF_TOKEN`.

![Checkpoint 6: Interactive Add Facility Form on Map](screenshots/09_add_facility_form.png)

![Checkpoint 6: Full-Screen Interactive Map with Districts and Facilities](extra%20api%20screenshots/interactive%20map%20.png)

**6.2 Four Security & Validation Tests (Section 6.4):**
1. **Arabian Sea Click Test:** In **Add a facility** mode, clicking south of Karachi and submitting displayed the API's server-side validation error (*"This point is not inside any district of Pakistan."*) inline in `.error` via `.textContent`, without creating a marker or closing the form.
2. **Stored XSS Escaped Test:** Adding a facility named `<img src=x onerror=alert(1)> Test`, switching to **Look** mode, and clicking its marker displayed the literal string `<img src=x onerror=alert(1)> Test` safely in the popup via `escapeHtml()`, with zero JavaScript execution.
3. **Unescaped XSS Verification (Temporarily Removed `escapeHtml`):** Replacing `escapeHtml(p.name)` with raw `p.name` in `facilityPopup()`, reloading, and clicking the marker caused the browser to parse `<img src=x onerror=alert(1)>` as HTML; the broken image immediately fired `onerror` and executed `alert(1)`. `escapeHtml()` was restored immediately afterward.
4. **CSRF Enforcement Test (Admin Session Logged In):** While logged into Django Admin in another tab, adding a facility succeeded with `X-CSRFToken: CSRF_TOKEN` (`201 Created`). Temporarily removing the `'X-CSRFToken'` header and reloading caused the POST to fail with `HTTP 403 Forbidden` (`{"detail": "CSRF Failed: CSRF token missing."}`). The `'X-CSRFToken'` header was restored immediately afterward.

![Checkpoint 6: XSS Escaping Verification Popup](screenshots/10_xss_test.png)

![Checkpoint 6: CSRF Protection 403 Verification](screenshots/11_csrf_test.png)

---

### Checkpoint 7 — 25 km Proximity Search (Extension)

**7.1 Distance Filter Backend (`facilities/views.py`):**
Added `DistanceToPointFilter` alongside `InBBoxFilter` and `DjangoFilterBackend`, configured with `distance_filter_field = "geom"` and `distance_filter_convert_meters = True` so distance queries accept metres rather than degrees.

**7.2 API Distance Query Verification:**
```text
GET /api/facilities/?dist=25000&point=72.9906,33.6423
```
PostGIS executes `ST_DWithin` in metres and returns the facilities within 25 km of NUST (including `IGIS, NUST`, `NUST Medical Centre`, `Rawal Lake Filtration Plant`, and `<img src=x onerror=alert(1)> Test`), while excluding the Lahore facility (`Govt High School Model Town Lahore`).

**7.3 Interactive Map Search:**
Clicking in **Find within 25 km** mode calls `findNear(latlng)`, draws a purple ground-measured `L.circle(latlng, { radius: 25000, color: '#7c3aed', ... })` on `nearLayer`, queries `/api/facilities/?dist=25000&point=LNG,LAT`, and lists every escaped facility name found inside the 25 km radius.

![Checkpoint 7: 25 km Distance Search Around NUST (4 Facilities Found Inside Purple Circle)](screenshots/12_distance_search.png)

---

## 2. Answers to Assignment Questions (Section 8.2)

### Question 1
> **From your Part 3 table: why does loading by view save so much at zoom 9 and so little at zoom 6? What would help at the scale of the whole country?**

**Answer:**
- **Why it saves so much at zoom 9:** At zoom 9, the viewport covers only a regional bounding box around Islamabad (`71.24°E, 32.69°N` to `74.76°E, 34.50°N`), intersecting just 37 of Pakistan's 160 districts. PostGIS uses the GiST spatial index via `InBBoxFilter` to discard the other 123 polygons, dropping the payload from 913 KB to 184 KB (**79.9% reduction**). At zoom 11 around Lahore, only 4 districts are sent (27 KB — **97.1% reduction**).
- **Why it saves so little at zoom 6:** At zoom 6, the viewport spans virtually the entire country (`55.44°E, 22.76°N` to `83.56°E, 37.68°N`). Because `bbox_filter_include_overlapping = True`, almost all (or all 160) districts intersect the bounding box, so nearly the entire 913 KB GeoJSON file still has to be sent.
- **What would help at the scale of the whole country:** At national scale, the solution is to send **less geometric detail** rather than fewer features:
  1. **Geometry Simplification / Generalization:** Simplify polygons by zoom level (e.g., PostGIS `ST_SimplifyPreserveTopology`), removing sub-pixel vertices that cannot be seen at zoom 5–6.
  2. **Vector Tiles (MVT):** Serve Mapbox Vector Tiles (e.g., via PostGIS `ST_AsMVT`), which automatically clip, simplify, and binary-compress geometries per zoom level into lightweight tiles.

---

### Question 2
> **The facility’s district is worked out each time it is sent, instead of being stored. Give one advantage and one cost.**

**Answer:**
- **Advantage:** The district name can **never go stale or out of date**. If administrative boundaries are updated, split, or renamed in the `districts_district` table, every API response immediately reflects the authoritative current district without running data migrations or batch updates on `facilities_facility`.
- **Cost:** **N+1 spatial query overhead** — `get_district()` executes a separate PostGIS `ST_Contains` query for every single facility on every read request. While negligible for a few dozen records, at thousands of facilities this causes high database load and slow API latency compared to storing a foreign key or annotating the district in a single SQL spatial join.

---

### Question 3
> **The map already stops you clicking in the sea, so why must the server check the point as well?**

**Answer:**
Browser-side constraints are only a UI convenience — the Leaflet map is just one client talking to `/api/facilities/`. Anyone can bypass the map completely and send raw HTTP `POST` requests directly via `curl`, Python scripts, Postman, or the DRF browsable API. Without server-side PostGIS validation in `validate_geom()`, points in the Arabian Sea, outside Pakistan, or accidentally submitted with **swapped `[lat, lng]` coordinates** (like `[33.6423, 72.9906]`) would be stored directly in the database. Server-side validation enforces data integrity regardless of the client.

---

### Question 4
> **Why did posting fail only after you logged in to the admin?**

**Answer:**
Django REST Framework's `SessionAuthentication` only enforces CSRF protection when a request is authenticated via a Django session cookie. An anonymous visitor has no `sessionid` cookie to forge, so `POST` requests succeed even without an `X-CSRFToken` header. Once you log into `/admin/` in the same browser, the browser automatically attaches your `sessionid` cookie to every subsequent `fetch()` call to the same origin; DRF detects the logged-in session and requires a valid `X-CSRFToken` header, rejecting any request without it with `HTTP 403 Forbidden: CSRF Failed: CSRF token missing.`.

---

### Question 5
> **What happened in step 3 of Part 6.4, and who would it affect on a real site?**

**Answer:**
- **What happened:** Removing `escapeHtml(p.name)` introduced a **Stored Cross-Site Scripting (Stored XSS)** vulnerability. Leaflet inserted the raw string `<img src=x onerror=alert(1)> Test` directly into the popup's HTML DOM; when the broken image failed to load, the browser executed the `onerror=alert(1)` JavaScript payload.
- **Who it affects on a real site:** Because the malicious name is saved permanently in PostgreSQL, the injected script runs inside the browser session of **every visitor and logged-in administrator** who clicks that facility marker. On a real site, an attacker could replace `alert(1)` with code that steals session data, performs authenticated API/admin actions on behalf of victims, or redirects users to phishing pages.

---

### Question 6
> **What must exist before this API can safely allow DELETE?**

**Answer:**
Before allowing `DELETE` (or `PUT`/`PATCH`), the API must implement:
1. **Authentication (Logins):** Every mutating request must identify a verified user (e.g., session, token, or JWT authentication) rather than allowing anonymous visitors to remove data.
2. **Authorization / Object-Level Permissions:** Permission checks (such as `IsAdminUser` or owner-only permissions recording a `created_by` foreign key on each `Facility`) so users can only delete records they own or are explicitly authorized to manage.

---

## 3. Submission & Deliverables Verification

- [x] Lab 5 project set up in `C:\webgis-lab\lab5` with isolated `venv` (`Python 3.13.16`), `Django 6.1.2`, `DRF 3.18.3`, `DRF-GIS 1.3.0`, `django-filter 26.2`, `psycopg 3.3.6`, and `District.objects.count() == 160`.
- [x] Read-only District API (`GeoFeatureModelSerializer`, `ReadOnlyModelViewSet`, `DefaultRouter`) returning all 160 districts as GeoJSON.
- [x] Bounding-box (`InBBoxFilter` with `bbox_filter_include_overlapping = True`) and attribute (`province`) filters implemented and verified.
- [x] Leaflet map loading districts dynamically on `moveend` with `AbortController`, standard OSM tile layer (`referrerPolicy: 'origin'`), and completed Part 3 measurement table + Chrome DevTools Network tab captures.
- [x] `Facility` point model (`SRID 4326`, GiST index) and `GISModelAdmin` configured and verified with `sqlmigrate`.
- [x] Write-enabled `Facility` API (`GET`/`POST` only; `DELETE`/`PUT` blocked with `405`) with PostGIS `validate_geom` containment check and dynamic `district` lookup.
- [x] Interactive Leaflet facility creation form (`[lng, lat]`, `toFixed(5)`, `X-CSRFToken`, `escapeHtml`, `bubblingMouseEvents: false`) and all 4 Part 6.4 security tests documented.
- [x] Part 7 extension (`DistanceToPointFilter`, 25 km purple `L.circle` search) implemented and verified.
- [x] All 7 checkpoints, code screenshots, and Chrome DevTools captures embedded with verified relative paths (zero broken links, zero redundant duplicates).
- [x] All 6 questions in Section 8.2 thoroughly answered.
- [x] `.gitignore` excludes `venv/`, `__pycache__/`, `*.pyc`, and `.env`; repository committed and pushed to `https://github.com/megaorbits/webgis-lab5`.
