# SAP Fiori List Report Application Project

Project Title

SAP Fiori List Report Application with SAP BTP Integration (BAS + Cloud Foundry + Work Zone)

This project demonstrates a full end-to-end SAP Fiori development lifecycle starting from system setup, application creation, OData integration, deployment to SAP BTP Cloud Foundry, and final exposure through SAP Build Work Zone.
The application consumes the Northwind OData service and displays product data using a Fiori List Report floorplan.

---

Architecture Overview

The solution is built on SAP Business Technology Platform (BTP) using the following components:

* **SAP Business Application Studio (BAS):** Used for developing the Fiori List Report application.
* **Destination Service:** Connects the Fiori application to the external Northwind OData service.
* **Cloud Foundry Environment:** Hosts and runs the deployed application.
* **SAP Build Work Zone:** Provides a launchpad where the application is exposed to business users.
* **SAP Identity Authentication Service (IAS):** Manages user authentication and assigns roles for access control.

Flow:

User → SAP Build Work Zone → HTML5 Application (Cloud Foundry) → Destination Service → Northwind OData Service

---

Setup & Implementation Steps

### 1. Subaccount & Initial Setup

* Created SAP BTP subaccount under Cloud Foundry environment
* Enabled required entitlements (Cloud Foundry, Destination, HTML5 Applications, Work Zone)
* Configured trust using **SAP Identity Authentication Service (IAS)**

---

### 2. Identity & Access Setup

* Created IAS tenant (Identity Authentication Service)
* Established trust between BTP subaccount and IAS
* Assigned users to roles:

  * Launchpad Admin
  * Launchpad User
* Ensured proper role collections were assigned for Work Zone access

---

### 3. Destination Configuration (Northwind)

* Navigated to: Connectivity → Destinations
* Created destination:

  * Name: `Northwind`
  * Type: HTTP
  * URL: Northwind OData Service
  * Proxy Type: Internet
  * Authentication: NoAuthentication
* Tested connection successfully

---

### 4. Fiori Application Development (BAS)

* Created Fiori Elements List Report application using SAP Business Application Studio
* Connected application to Northwind OData service
* Selected **Products entity set** for displaying product information
* Implemented standard features:

  * Filtering
  * Sorting
  * Column display

---

### 5. Run & Test Locally

* Executed application in BAS preview mode
* Verified:

  * Data binding works correctly
  * OData service response is successful
  * UI renders properly

---

### 6. Build & Deployment Attempt

* Built MTA project using:

  ```bash
  mbt build
  ```
* Attempted deployment using:

  ```bash
  cf deploy
  ```

#### Issue Faced:

* Running `cf apps` returned:

  > No apps found

#### Root Cause:

* MTA build artifacts were not correctly generated OR deployment was not completed successfully

---

### 7. Alternative Deployment Solution (Work Zone)

Since Cloud Foundry deployment did not initially expose the application correctly, an alternative approach was used:

* Navigated to **SAP Build Work Zone**
* Created a site and content collection
* Added **HTML5 Applications** from Cloud Foundry
* Found deployed application inside HTML5 Apps repository
* Added application to launchpad

---

### 8. HTML5 Application Exposure

* Retrieved application URL from HTML5 Application Repository
* Application successfully launched from Work Zone

---

## OData Entity Used

### Entity Set: `Products`

### Why this entity?

* Contains structured product business data
* Suitable for List Report UI
* Supports filtering, sorting, and analytics-friendly fields

---

## Challenges Faced & Solutions

### Issue 1: CF Deployment Not Showing Apps

* Problem: `cf apps` returned empty results
* Solution:

  * Rebuilt MTA project using `mbt build`
  * Redeployed using `cf deploy`
  * Verified correct space and org login

---

### Issue 2: Application Not Visible in CF Directly

* Problem: App not accessible directly via CF route
* Solution:

  * Used SAP Build Work Zone as alternative entry point
  * Accessed application via HTML5 Applications registry

---

### Issue 3: Authentication & Access Issues

* Problem: Users could not access Work Zone initially
* Solution:

  * Configured IAS tenant
  * Assigned Launchpad Admin & User roles
  * Established trust between IAS and BTP subaccount

---

##  Final Result

The application was successfully deployed and accessed via SAP Build Work Zone, demonstrating full integration between:

* SAP BAS development
* OData service consumption
* Cloud Foundry deployment
* Work Zone launchpad exposure
* IAS authentication

---

##  Conclusion

This project demonstrates a complete SAP BTP development lifecycle including development, deployment troubleshooting, and enterprise-level integration using SAP standard services.
