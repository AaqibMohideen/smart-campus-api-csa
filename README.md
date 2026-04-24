# Smart Campus - Sensor & Room Management API

**Module:** 5COSC022W Client-Server Architectures (2025/26)  
**University of Westminster - - School of Computer Science and Engineering**

| | |
|---|---|
| **Name** | Aaqib Mohideen |
| **UOW ID** | w2119873 |
| **IIT ID** | 20240479 |

---

## API Design Overview

The Smart Campus API is a **resource-oriented RESTful web service** built with JAX-RS (Jersey 2.41) that models the physical structure of a university campus as a hierarchy of HTTP resources.

**Resource Hierarchy:**
```
/api/v1                          ← Discovery & HATEOAS root
/api/v1/rooms                    ← Room collection
/api/v1/rooms/{roomId}           ← Individual room
/api/v1/sensors                  ← Sensor collection (filterable by ?type=)
/api/v1/sensors/{sensorId}       ← Individual sensor
/api/v1/sensors/{sensorId}/readings  ← Sub-resource: reading history
```

**Key design decisions:**
- **Versioned base path** (**/api/v1**) allows future non-breaking evolution of the API
- **HATEOAS discovery endpoint** at the root so clients never hardcode resource URLs
- **Sub-resource locator pattern** delegates reading history to a dedicated **SensorReadingResource** class, keeping resource classes single-responsibility
- **Centralised exception mappers** (**@Provider**) translate every business exception into a consistent **{status, error, message}** JSON body - no raw stack traces ever reach the client
- **Thread-safe singleton **DataStore**** using **ConcurrentHashMap** and double-checked locking, necessary because JAX-RS creates a new resource instance per request
- **Referential integrity** enforced at write time: a sensor cannot be created without a valid **roomId**, and a room cannot be deleted while sensors are assigned to it

---

## Table of Contents

1. [Technology Stack](#1-technology-stack)
2. [Project Structure](#2-project-structure)
3. [Getting Started](#3-getting-started)
4. [Sample curl Commands](#4-sample-curl-commands)
5. [API Reference](#5-api-reference)
   - [Discovery](#51-discovery)
   - [Rooms](#52-room-management)
   - [Sensors](#53-sensor-operations)
   - [Sensor Readings](#54-sensor-readings-sub-resource)
6. [Data Models](#6-data-models)
7. [Error Handling](#7-error-handling)
8. [Coursework Q&A](#8-coursework-qa)
   - [Part 1 – Service Architecture & Setup](#part-1--service-architecture--setup)
   - [Part 2 – Room Management](#part-2--room-management)
   - [Part 3 – Sensor Operations & Linking](#part-3--sensor-operations--linking)
   - [Part 4 – Deep Nesting with Sub-Resources](#part-4--deep-nesting-with-sub-resources)
   - [Part 5 – Advanced Error Handling & Logging](#part-5--advanced-error-handling--logging)

---

## 1. Technology Stack

| Component | Details |
|-----------|---------|
| Language | Java 11 |
| Framework | Jersey 2.41 (JAX-RS 2.1) |
| Servlet Container | Apache Tomcat 9 |
| Build Tool | Maven |
| JSON Serialisation | Jackson (via **jersey-media-json-jackson**) |
| Data Persistence | In-memory **ConcurrentHashMap** (Singleton) |
| API Base Path | **/api/v1** |

---

## 2. Project Structure

```
smart-campus-api/
├── pom.xml
└── src/main/java/com/smartcampus/
    ├── SmartCampusApplication.java       # JAX-RS entry point (@ApplicationPath)
    ├── filter/
    │   └── LoggingFilter.java            # Request + response logging
    ├── exception/
    │   ├── ErrorResponse.java            # Uniform error DTO
    │   ├── GlobalExceptionMapper.java    # 500 catch-all
    │   ├── LinkedResourceNotFoundException.java        # 422
    │   ├── LinkedResourceNotFoundExceptionMapper.java
    │   ├── RoomNotEmptyException.java                  # 409
    │   ├── RoomNotEmptyExceptionMapper.java
    │   ├── SensorUnavailableException.java             # 403
    │   └── SensorUnavailableExceptionMapper.java
    ├── model/
    │   ├── Room.java
    │   ├── Sensor.java
    │   └── SensorReading.java
    ├── resource/
    │   ├── DiscoveryResource.java        # GET /api/v1
    │   ├── RoomResource.java             # /api/v1/rooms
    │   ├── SensorResource.java           # /api/v1/sensors
    │   └── SensorReadingResource.java    # /api/v1/sensors/{id}/readings
    └── store/
        └── DataStore.java                # Thread-safe singleton data store
```

---

## 3. Getting Started

### Prerequisites

- [NetBeans IDE 17+](https://netbeans.apache.org/) (with Java SE and Web bundles)
- Java JDK 11 (set as the platform in NetBeans)
- Apache Tomcat 9 registered in NetBeans as a Server

### 1. Register Tomcat in NetBeans

1. Go to **Tools → Servers → Add Server**
2. Select **Apache Tomcat or TomEE** and click **Next**
3. Set the **Server Location** to your Tomcat 9 installation directory
4. Complete the wizard and click **Finish**

### 2. Open the Project

1. Go to **File → Open Project**
2. Navigate to the **smart-campus-api** folder and select it
3. NetBeans detects it as a Maven project - click **Open Project**
4. Wait for NetBeans to resolve dependencies (progress shown in the bottom bar)

### 3. Set the Server

1. Right-click the project in the **Projects** panel → **Properties**
2. Go to **Run** category
3. Set **Server** to the Tomcat 9 instance registered in step 1
4. Leave **Context Path** as **/smart-campus-api**
5. Click **OK**

### 4. Clean and Build

1. Right-click the project in the **Projects** panel → **Clean and Build**
2. Wait for the **BUILD SUCCESS** message in the Output window
3. This produces the deployable WAR file under **target/**

### 5. Run the Project

- Right-click the project → **Run**, or click the green **Run** button (▶), or press **F6**
- NetBeans deploys the WAR to Tomcat and opens a browser tab automatically

### 6. Verify

Open your browser or an API client (e.g. Postman) and navigate to:

```
http://localhost:8083/Smart-Campus-API/api/v1
```

Expected response:

```json
{
  "name": "Smart Campus Sensor & Room Management API",
  "version": "1.0.0",
  "description": "RESTful API for managing campus rooms and IoT sensors.",
  "contact": "admin@smartcampus.ac.uk",
  "resources": {
    "self": "/api/v1",
    "rooms": "/api/v1/rooms",
    "sensors": "/api/v1/sensors"
  }
}
```

---

## 4. Sample curl Commands

All commands assume the server is running at **http://localhost:8083/Smart-Campus-API**. The API ships with seed data so every GET command works immediately after startup.

### 1. Discover the API root

```bash
curl -X GET http://localhost:8083/Smart-Campus-API/api/v1
```

### 2. List all rooms

```bash
curl -X GET http://localhost:8083/Smart-Campus-API/api/v1/rooms
```

### 3. Create a new room

```bash
curl -X POST http://localhost:8083/Smart-Campus-API/api/v1/rooms \
  -H "Content-Type: application/json" \
  -d '{"id": "Library-02", "name": "Library Room 10", "capacity": 200}'
```

### 4. Register a new sensor in an existing room

```bash
curl -X POST http://localhost:8083/Smart-Campus-API/api/v1/sensors \
  -H "Content-Type: application/json" \
  -d '{"id": "TEMP-102", "type": "Temperature", "status": "ACTIVE", "currentValue": 32.0, "roomId": "HALL-01"}'
```

### 5. Filter sensors by type

```bash
curl -X GET "http://localhost:8083/Smart-Campus-API/api/v1/sensors?type=Temperature"
```

### 6. Post a new reading for a sensor

```bash
curl -X POST http://localhost:8083/Smart-Campus-API/api/v1/sensors/TEMP-001/readings \
  -H "Content-Type: application/json" \
  -d '{"value": 24.7}'
```

### 7. Retrieve reading history for a sensor

```bash
curl -X GET http://localhost:8083/Smart-Campus-API/api/v1/sensors/TEMP-001/readings
```

### 8. Delete a room with no sensors

```bash
curl -X DELETE http://localhost:8083/Smart-Campus-API/api/v1/rooms/HALL-01
```

### 9. Attempt to delete a room that has sensors (expect 409 Conflict)

```bash
curl -X DELETE http://localhost:8083/Smart-Campus-API/api/v1/rooms/LIB-301
```

---

## 5. API Reference

All endpoints consume and produce **application/json**. Base URL: **http://localhost:8083/Smart-Campus-API/api/v1**

### 5.1 Discovery

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| **GET** | **/api/v1** | Returns API metadata and HATEOAS navigation links | **200 OK** |

---

### 5.2 Room Management

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| **GET** | **/api/v1/rooms** | List all rooms | **200 OK** |
| **POST** | **/api/v1/rooms** | Create a new room | **201 Created** |
| **GET** | **/api/v1/rooms/{roomId}** | Get a specific room by ID | **200 OK** |
| **DELETE** | **/api/v1/rooms/{roomId}** | Delete a room (blocked if sensors are assigned) | **204 No Content** |

**POST /rooms - Request Body**

```json
{
  "id": "HALL-02",
  "name": "Seminar Room B",
  "capacity": 40
}
```

**Constraints**

- **id** is required → **400 Bad Request** if missing
- Duplicate **id** → **409 Conflict**
- DELETE on a room with sensors → **409 Conflict**
- DELETE on a non-existent room → **404 Not Found**

---

### 5.3 Sensor Operations

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| **GET** | **/api/v1/sensors** | List all sensors | **200 OK** |
| **GET** | **/api/v1/sensors?type={type}** | Filter sensors by type (e.g. **CO2**, **Temperature**) | **200 OK** |
| **POST** | **/api/v1/sensors** | Register a new sensor | **201 Created** |
| **GET** | **/api/v1/sensors/{sensorId}** | Get a specific sensor by ID | **200 OK** |

**POST /sensors - Request Body**

```json
{
  "id": "TEMP-002",
  "type": "Temperature",
  "status": "ACTIVE",
  "currentValue": 21.0,
  "roomId": "HALL-01"
}
```

**Constraints**

- **id** is required → **400 Bad Request** if missing
- **roomId** must reference an existing room → **422 Unprocessable Entity**
- Duplicate **id** → **409 Conflict**
- **status** defaults to **"ACTIVE"** if omitted
- Valid statuses: **ACTIVE**, **MAINTENANCE**, **OFFLINE**

---

### 5.4 Sensor Readings (Sub-Resource)

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| **GET** | **/api/v1/sensors/{sensorId}/readings** | Retrieve full reading history | **200 OK** |
| **POST** | **/api/v1/sensors/{sensorId}/readings** | Append a new reading | **201 Created** |

**POST /readings - Request Body**

```json
{
  "value": 23.4
}
```

> **id** (UUID) and **timestamp** (epoch ms) are auto-generated by the server if omitted.

**Side-effects on POST**

- Updates the parent **Sensor.currentValue** to the new reading's **value**.

**Constraints**

- Sensor must be in **ACTIVE** status → **403 Forbidden** if **MAINTENANCE** or **OFFLINE**
- Sensor must exist → **404 Not Found**

---

## 6. Data Models

### Room

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| **id** | **String** | Yes | Unique identifier, e.g. **"LIB-301"** |
| **name** | **String** | No | Human-readable label |
| **capacity** | **int** | No | Maximum occupancy |
| **sensorIds** | **List<String>** | Auto | IDs of sensors deployed in this room |

### Sensor

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| **id** | **String** | Yes | Unique identifier, e.g. **"TEMP-001"** |
| **type** | **String** | No | **Temperature**, **CO2**, **Occupancy**, etc. |
| **status** | **String** | No | **ACTIVE** / **MAINTENANCE** / **OFFLINE** (default: **ACTIVE**) |
| **currentValue** | **double** | No | Most recent measurement |
| **roomId** | **String** | Yes | Foreign key - must reference an existing Room |

### SensorReading

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| **id** | **String** | No | UUID; auto-generated if omitted |
| **timestamp** | **long** | No | Epoch ms; auto-generated if omitted |
| **value** | **double** | Yes | Measured metric value |

---

## 7. Error Handling

All error responses share a consistent JSON body:

```json
{
  "status": 409,
  "error": "Conflict",
  "message": "Room 'LIB-301' cannot be deleted because it still has active sensors assigned to it."
}
```

| Scenario | Exception | HTTP Status |
|----------|-----------|-------------|
| Delete room with active sensors | **RoomNotEmptyException** | **409 Conflict** |
| Sensor references non-existent room | **LinkedResourceNotFoundException** | **422 Unprocessable Entity** |
| POST reading to unavailable sensor | **SensorUnavailableException** | **403 Forbidden** |
| Any unhandled runtime exception | **Throwable** (catch-all) | **500 Internal Server Error** |

Raw Java stack traces are **never** returned in HTTP responses. All exceptions are intercepted by **@Provider** ExceptionMappers; full stack traces are written to the server log only.

---

## 8. Coursework Q&A

### Part 1 – Service Architecture & Setup

#### Part 1.1 JAX-RS Resource Lifecycle & In-Memory Data Management

JAX-RS follows a per-request lifecycle by default. This means that a new instance of a resource class is created for every incoming HTTP request, and once the request has been processed, that instance is discarded.

Because of this, any data stored inside resource class variables will not persist between requests. To handle shared data such as rooms and sensors, it must be stored in a central shared structure, such as a singleton DataStore.

In this implementation, a singleton DataStore using thread-safe collections such as ConcurrentHashMap is used. This ensures that data is shared across all requests, allows multiple users to access the system safely, and prevents race conditions and data corruption. If a regular HashMap was used instead, concurrent requests could lead to inconsistent data or runtime errors.

---

#### Part 1.2 HATEOAS and Hypermedia in RESTful Design

HATEOAS (Hypermedia as the Engine of Application State) means that API responses include links to related resources, allowing clients to navigate the API dynamically.

Instead of relying only on external documentation, the client can discover available actions directly from the API responses. This approach improves decoupling, as clients do not depend on hardcoded URLs. It also improves discoverability, since clients can explore the API starting from a single entry point. Additionally, it provides flexibility because if endpoints change, clients can continue to function by following the links provided in the responses.

Compared to static documentation, this approach makes APIs easier to use and more adaptable.

---

### Part 2 – Room Management

#### Part 2.1 Returning IDs vs Full Room Objects

When returning a list of rooms, returning only IDs reduces response size and saves network bandwidth. However, it requires additional requests from the client to retrieve full room details, which increases overall latency and complexity.

Returning full room objects provides all necessary information in a single response, reducing the need for multiple API calls. However, it increases the payload size, especially when dealing with large datasets.

In this system, returning full objects is appropriate because the dataset is small. For larger systems, a better approach would be to use pagination along with partial data to balance performance and bandwidth usage.

---

#### Part 2.2 Idempotency of DELETE

The DELETE operation is considered idempotent, meaning that repeating the same request does not change the final state of the server.

In this implementation, the first DELETE request removes the room and returns a 204 No Content response. If the same DELETE request is sent again, the room no longer exists and a 404 Not Found response is returned. Although the response codes differ, the final state of the system remains the same, which means the operation is idempotent.

If the room still contains sensors, the DELETE request is blocked and a 409 Conflict response is returned. Repeating the request will produce the same result until the sensors are removed. Therefore, the system state remains consistent, and the DELETE operation maintains idempotency.

---

### Part 3 – Sensor Operations & Linking

#### Part 3.1 @Consumes(MediaType.APPLICATION_JSON) Behavior

The @Consumes(MediaType.APPLICATION_JSON) annotation ensures that the API only accepts requests with a JSON format.

If a client sends data using another content type such as text/plain or application/xml, the JAX-RS runtime will reject the request before it reaches the resource method and return a 415 Unsupported Media Type response.

This protects the API by preventing invalid input formats, avoiding incorrect data processing, and ensuring consistent request handling across all endpoints.

---

#### Part 3.2 QueryParam vs Path Parameter for Filtering

Using a query parameter (GET /api/v1/sensors?type=CO2) is better than using path-based filtering such as (GET /api/v1/sensors/type/CO2) because query parameters represent optional filters rather than separate resources. They allow multiple filters to be applied easily, for example type and status together. They are also more flexible and keep the base resource unchanged.

Path parameters are intended to represent specific resources, while query parameters are better suited for filtering, searching, and refining collections.

---

### Part 4 – Deep Nesting with Sub-Resources

#### Part 4.1 Sub-Resource Locator Pattern

The Sub-Resource Locator pattern allows one resource to delegate part of its path to another class.

For example:

/sensors/{sensorId}/readings

In this case, SensorResource handles the main sensor endpoints, while SensorReadingResource handles the nested readings endpoints.

This approach improves code organization by ensuring each class has a clear responsibility. It avoids large, complex classes and makes the code easier to maintain. It also improves reusability and simplifies testing, since each class focuses on a specific part of the system.

---

#### Part 4.2 Historical Data Management

Each sensor maintains a list of readings. The GET operation retrieves all past readings, while the POST operation adds a new reading.

When a new reading is added, the sensor’s currentValue is also updated. This ensures data consistency between the sensor summary and its reading history.

As a result, the latest value is always available directly from the sensor, and there is no need to scan the full reading history to obtain the most recent value.

---

### Part 5 – Advanced Error Handling & Logging

#### Part 5.1 Resource Conflict (409 Conflict)

When attempting to delete a room that still has sensors assigned to it, the request is blocked to prevent data inconsistency.

A custom exception such as RoomNotEmptyException is used, and the API returns a 409 Conflict response with a clear message explaining that the room cannot be deleted while sensors are still assigned.

---

#### Part 5.2 HTTP 422 vs HTTP 404

When creating a sensor with an invalid roomId, the request format is valid and the endpoint exists, but the data itself is incorrect.

In this case, a 422 Unprocessable Entity response is more appropriate because the server understands the request but cannot process it due to invalid data.

Using a 404 Not Found response would be incorrect, as the endpoint itself is valid.

---

#### Part 5.3 State Constraint (403 Forbidden)

If a sensor is in MAINTENANCE state, it should not accept new readings.

In this situation, the API returns a 403 Forbidden response, indicating that the request is valid but the operation is not allowed due to the current state of the sensor.

---

#### Part 5.4 Risks of Exposing Java Stack Traces

Exposing raw Java stack traces is a security risk because it reveals internal implementation details such as package structures, framework information, method names, and line numbers.

Attackers can use this information to identify system weaknesses and exploit vulnerabilities. To prevent this, a global exception mapper is used to return a generic 500 Internal Server Error response to the client, while logging full details securely on the server.

---

#### Part 5.5 JAX-RS Filters for Logging

Using JAX-RS filters such as ContainerRequestFilter and ContainerResponseFilter is more effective than adding logging statements in every resource method.

Filters allow centralized logging, ensuring consistency across all requests and responses. They also keep business logic separate from logging concerns, making the code cleaner and easier to maintain.

Additionally, filters capture all requests, including those that fail before reaching the resource methods, ensuring complete visibility of API activity.