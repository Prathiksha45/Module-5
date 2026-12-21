# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
# Base Class
class Details:
    def __init__(self, name="", age=0):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


# Derived Class 1
class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


# Derived Class 2
class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Disease: {self.disease}")


# Main Program: Get user input
print("Enter Employee Information:")
emp_name = input("Enter Name: ")
emp_age = int(input("Enter Age: "))
emp_id = input("Enter Employee ID: ")
emp_dept = input("Enter Department: ")

emp = Employee(emp_name, emp_age, emp_id, emp_dept)

print("\nEnter Patient Information:")
pat_name = input("Enter Name: ")
pat_age = int(input("Enter Age: "))
pat_id = input("Enter Patient ID: ")
pat_disease = input("Enter Disease: ")

pat = Patient(pat_name, pat_age, pat_id, pat_disease)

# Display collected information using class methods
emp.getEmployeeDetails()
pat.getPatientDetails()
## Sample Output

<img width="1625" height="708" alt="Screenshot 2026-12-21 204534" src="https://github.com/user-attachments/assets/9368eb62-5191-4e7f-9e63-83a94da1bf5a" />

