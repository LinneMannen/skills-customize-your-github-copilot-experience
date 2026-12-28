# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI and learn how routes, HTTP methods, request data, and JSON responses work together.

## 📝 Tasks

### 🛠️ Create the API and a Basic Route

#### Description

Start from `starter-code.py` and create a FastAPI application with a route that verifies the API is running.

#### Requirements

Completed program should:

- Import and create a `FastAPI` application.
- Provide a `GET /` route that returns a JSON message.
- Run successfully with an ASGI server such as Uvicorn.

### 🛠️ Add a Resource Endpoint

#### Description

Create an in-memory collection of items and endpoints for retrieving and creating items.

#### Requirements

Completed program should:

- Provide `GET /items` to return all items.
- Provide `GET /items/{item_id}` to return one item.
- Return an appropriate response when a requested item does not exist.
- Accept item data in JSON request bodies.

### 🛠️ Validate Request Data

#### Description

Use Pydantic models to validate item data sent to the API.

#### Requirements

Completed program should:

- Define a Pydantic model for a named item.
- Use the model as a parameter in a `POST /items` route.
- Return the newly created item in the response.
- Reject invalid request bodies with FastAPI's default validation response.
