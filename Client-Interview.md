# Fact-Finding Session: Client Interview #02

## Meeting Details

Project: SmartStream – Integrated Business Management System

Date: May 23, 2026

Time: 10:00 AM – 11:00 AM

Method/Location: Google Meet / Online

Interviewers: Akila Abenayaka, Avishka Medagamagodage

Interviewee: Tharidu Dilan, Director – KDT Lanka (PVT) Ltd.

Status: Completed

---

## Interview Objectives

* To validate the initial requirements gathered during the first client interview.
* To better understand the operational problems caused by manual inventory and invoice management.
* To identify the exact user roles required for the Role-Based Access Control (RBAC) implementation.
* To clarify the distributor workflow, alert system, and invoice handling process.
* To discuss the proposed AI-based invoice automation and distributor tracking features.

---

## Key Findings

### 3.1 Inventory Management & Operational Challenges

The company currently depends on Microsoft Excel sheets and manual paper invoices to manage inventory and distribution operations.

This manual process creates several problems:

* Lost or misplaced invoices
* Duplicate and inconsistent data entries
* Delays in identifying stock shortages
* Slow invoice preparation process
* Lack of real-time inventory visibility

The company imports large quantities of Korean ramen and Baskin Robbins beverages from Korea, making inventory tracking more difficult as the business expands.

The client confirmed that automated low-stock alerts through Email and SMS/instant messaging are essential requirements to avoid supply chain delays and lost sales.

---

### 3.2 Distributor Workflow & AI Automation Requirements

The client introduced a unique operational requirement related to distributor monitoring and invoice processing.

Before starting deliveries, distributors must enable GPS/location tracking through the mobile application. Directors and accountants need real-time visibility of distributor routes because the company provides fuel allowances for delivery operations.

After delivering products to retail shops, distributors receive signed paper invoices from shops. Instead of manually entering invoice data into the system, distributors should only upload an image of the invoice through the web or mobile application.

The proposed AI-powered OCR (Image-to-Text) system should:

* Extract invoice details automatically
* Identify product names and quantities
* Capture shop and delivery information
* Automatically update inventory records
* Generate notifications and alerts for management

The client emphasized that this automation would significantly reduce manual workload and human errors.

---

### 3.3 Roles and Access Control (RBAC)

The client confirmed the need for secure Role-Based Access Control with different access levels:

#### Director / Executive

* Access executive dashboard
* Monitor reports and analytics
* Track distributor locations
* Receive business alerts

#### Manager / Accountant

* Generate invoices
* Access accounting tools
* Monitor financial reports

#### Inventory Staff

* Update inventory
* Monitor stock levels
* Receive low-stock notifications

#### Distributor

* Enable GPS tracking
* Upload invoice images
* Confirm deliveries

---

### 3.4 Infrastructure & Security Requirements

The client requested a fully cloud-based system accessible remotely from any device or location.

The system must include:

* Secure cloud storage
* Automatic backup mechanisms
* Disaster recovery support
* Secure authentication and role-based permissions

The client stressed the importance of protecting business documents and ensuring uninterrupted access during system failures or unexpected disasters.

---

## Notable Client Quotes

> “We need a smart business management system in order to increase the accuracy of company data and improve decision-making by directors and management.”

> “The current invoice and Excel process is difficult to manage because invoices can be lost and inventory updates are delayed.”

> “We want distributors to upload invoice images directly into the system so the AI can automatically update inventory and notify the company immediately.”

> “In case of any disaster or system failure, all company documents and data should remain secure and accessible.”
