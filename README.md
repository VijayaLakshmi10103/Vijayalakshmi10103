# Salesforce CRUD Web Application

A full-stack web application that allows users to authenticate with Salesforce and perform CRUD (Create, Read, Update, Delete) operations on multiple Salesforce standard objects through a single dynamic user interface.

## 🚀 Live Application

**Frontend:**  
https://salesforce-crud-app-five.vercel.app

**Backend:**  
https://salesforce-crud-app-9nx7.onrender.com

## 📂 GitHub Repository

https://github.com/YOUR-GITHUB-USERNAME/YOUR-REPOSITORY-NAME

---

# 📌 Project Overview

This project was developed as a full-stack Salesforce CRUD application.

The application integrates with Salesforce using OAuth 2.0 authentication with PKCE and Salesforce REST APIs.

Users can select a Salesforce object from a central dropdown and dynamically view, create, edit, and delete records.

The application supports:

- Account
- Contact
- Lead
- Opportunity
- Case

The application also implements pagination and infinite scrolling, loading records in batches of 20.

---

# ✨ Features

## 🔐 Salesforce Authentication

- Salesforce OAuth 2.0 authentication
- PKCE (Proof Key for Code Exchange)
- Secure OAuth authorization flow
- Session-based storage of PKCE verifier and OAuth state
- Secure backend handling of Salesforce access tokens
- Login and logout functionality
- Authentication status checking

## 📊 Supported Salesforce Objects

The application supports the following Salesforce standard objects:

- Account
- Contact
- Lead
- Opportunity
- Case

## 📝 CRUD Operations

Users can perform:

### Create
Create new Salesforce records using a dynamic form.

### Read
Retrieve Salesforce records through the Salesforce REST API.

### Update
Edit existing Salesforce records.

### Delete
Delete Salesforce records with confirmation.

## 🔄 Dynamic User Interface

The application dynamically changes based on the selected Salesforce object.

For example:

```text
Account
 ├── Name
 ├── Type
 ├── Industry
 ├── Phone
 └── Website
