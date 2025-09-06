# Patient Management System API

## Overview
This is a **mini project** demonstrating a Patient Management System API built with **FastAPI** and **Pydantic**. The API allows users to **create, read, update, and delete patient records**. Each patient record automatically computes **BMI** and a corresponding **health verdict**.
The API is designed to be **lightweight, fast, and easy to use**, making it perfect for learning and prototyping RESTful services. It demonstrates best practices in API design, including proper **request validation**, **computed fields**, and **consistent JSON responses**. Created various pydantic models for type validation, data validation and data transformation.

---

## Features

* **Create a patient** (POST `/create`) with details: `id`, `name`, `city`, `age`, `gender`, `height`, `weight`.
* **Retrieve all patients** (GET `/view`).
* **Retrieve a single patient** by ID (GET `/patient/{patient_id}`).
* **Update patient details** (PUT `/edit/{patient_id}`) with partial updates.
* **Delete a patient** (DELETE `/delete/{patient_id}`).
* **Sort patients** by `height`, `weight`, or `bmi` (GET `/sort`) in ascending or descending order.
* **Automatically compute BMI** and provide a **health verdict**: `Underweight`, `Normal`, `Overweight`, `Obese`.

---

## Technologies Used

* **Python 3.10+**
* **FastAPI** - Web framework for APIs
* **Pydantic** - Data validation and settings management
* **JSON** - File-based storage for patient data
* **Uvicorn** - ASGI server to run FastAPI apps

---

## Author

Aryan kaisth

---

## License

This project is licensed under the MIT License.

