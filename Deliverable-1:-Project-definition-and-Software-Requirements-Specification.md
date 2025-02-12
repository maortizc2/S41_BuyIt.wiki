# Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1. Purpose](#11-purpose)
  - [1.2. Scope](#12-scope)
  - [1.3. Product Overview](#13-product-overview)
    - [1.3.1. Product Perspective](#131-product-perspective)
    - [1.3.2. Product Functions](#132-product-functions)
    - [1.3.3. User Characteristics](#133-user-characteristics)
    - [1.3.4. Limitations](#134-limitations)
  - [1.4. Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific Requirements](#3-specific-requirements)
  - [3.1. External Interfaces](#31-external-interfaces)
  - [3.2. Functions](#32-functions)
  - [3.3. Usability Requirements](#33-usability-requirements)
  - [3.4. Performance Requirements](#34-performance-requirements)
  - [3.5. Logical Database Requirements](#35-logical-database-requirements)
  - [3.6. Design Constraints](#36-design-constraints)
- [4. Video](#4-video)
- [5. Project Management](#5-project-management)

-----------------------------------------------------------------------------------------

# 1. Introduction

## 1.1. Purpose
The purpose of this Software document is to define the requirements for the development of a website designed to facilitate the comparison of clothing products from various national brands. This software is being developed to address the need for a centralized platform where users can explore, compare, and make informed purchasing decisions across multiple brands, while providing entrepreneurs with a space to advertise their products. The platform will leverage AI-driven web scraping to gather product data and enhance user interaction, simulating a shopping mall experience without payment processing.

## 1.2. Scope
- Software Product Name:
The software product to be developed is named "BuyIt".

- Functionality of the Software Product:
BuyIt will provide the following functionalities, first, allow users to browse and compare clothing products from multiple national brands (e.g., Falabella, Dafiti, Undergold, True, Vélez). Second, enable users to filter and search for products based on criteria such as price, brand, size, and style.Third, provide entrepreneurs with a registration system to upload and promote their brands and products.Finally, integrate AI for web scraping to gather product data and improve user interaction and simulate a shopping mall experience without handling payment transactions.

- Application of the Software:
BuyIt will serve as a tool for consumers to make informed purchasing decisions by comparing products across brands. It will also act as a promotional platform for entrepreneurs to advertise their products. The software aims to:

     - Enhance the online shopping experience by providing a centralized comparison tool.
     - Support small and medium-sized businesses by offering them a platform to reach 
     potential customers.
     - Leverage AI to improve data accuracy and user engagement.

- Consistency with Higher-Level Specifications:
The requirements outlined in this document align with the broader goal of creating a user-friendly, scalable, and secure platform that meets the needs of both consumers and entrepreneurs

## 1.3. Product  Overview
### 1.3.1. Product Perspective
BuyIt is a web-based application but may interact with external systems for data collection and user authentication. The system’s relationship to other products and its operational constraints are as follows:

- System Interfaces:
BuyIt will integrate with external e-commerce websites (e.g., Falabella, Dafiti) to scrape product data using AI-web scraping.
It will also interact with third-party APIs for user authentication (e.g., Google OAuth, Facebook Login).

- User Interfaces:
BuyIt will feature a responsive web interface accessible to everyone with a browser.
The interface will include interactive elements such as filters, product comparison recomendations, scrolling features and it will have a login window.

- Hardware Interfaces:
The software will be compatible with standard web browsers and devices (e.g., PCs, smartphones, tablets).

- Software Interfaces:  
BuyIt will use Python-based libraries (e.g., Scrapy, BeautifulSoup) for web scraping.
The backend will be built using a framework such as Django or Node.js, and the frontend will use React.js or Vue.js.

- Communications Interfaces:
The platform will use HTTPS for secure communication between the client and server and also it will have IA integrated to personalize the experience.

- Memory:
The system will optimize memory usage to handle large datasets from multiple brands efficiently.

- Operations:
BuyIt will operate 24/7, with periodic maintenance for updates and data synchronization.

- Site Adaptation Requirements:
The platform will be designed to adapt to different screen sizes and resolutions for optimal user experience, but in the beginning it will be more focus on webside for laptops.

### 1.3.2. Product Functions
The primary functions of BuyIt include:
- Product Browsing and Comparison: Users can view and compare products across multiple brands.

- Search and Filtering: Users can filter products by price, brand, size, color, and other attributes.

- Entrepreneur Registration and Management: Entrepreneurs can register, upload product information, and manage advertisements.

- AI-Driven Data Collection: The platform will use AI to scrape and update product data from external websites and also to have better atencion to the user.

- User Interaction: The platform will simulate a shopping mall experience with interactive features.

### 1.3.3. User Characteristics
The majority of users of BuyIt fall into the following categories:

Consumers: Individuals looking to compare and dicide what kind of products are better for them , also they may know a little bit about website scrolling and know how to search somenthing in internet.

Entrepreneurs: Small and medium-sized business owners who want to promote their brands. They may require guidance on how to upload and manage their product information.

Administrators: Technical staff responsible for managing the platform, including user accounts, content moderation, and system maintenance.

### 1.3.4. Limitations
The development and operation of BuyIt are subject to the following limitations:
- Regulatory Policies: Compliance with data protection regulations (e.g., GDPR) for user and entrepreneur data.
- Hardware Limitations: The platform must be optimized to run efficiently on standard consumer devices.
- Interfaces to Other Applications: Dependence on third-party APIs for authentication and data scraping.
- Parallel Operation: The system must handle multiple users and entrepreneurs simultaneously without performance degradation.
- Audit Functions: Logging and monitoring of user and entrepreneur activities for security and accountability.
- Quality Requirements: High reliability and uptime to ensure a seamless user experience.
- Safety and Security Considerations: Implementation of HTTPS, encryption, and secure authentication mechanisms.
- Physical/Mental Considerations: The interface must be accessible to users with varying levels of technical expertise and physical abilities.

## 1.4. Definitions
These are some key terms and acronyms used in this document:

AI: Artificial Intelligence.

Scraping: The process of extracting data from websites.

API: Application Programming Interface.

GDPR: General Data Protection Regulation.

UI: User Interface.

UX: User Experience.

# 2. References

**REF-01: Web Scraping Documentation**
- **Description**: Documentation for Scrapy, a Python framework for extracting data from websites.
- **Source**: [Scrapy Documentation](https://docs.scrapy.org/)

**REF-02: AI Implementation**
- **Description**: Documentation for machine learning models used for personalized recommendations.
- **Source**: TensorFlow & Scikit-learn Documentation

**REF-03: Backend Development**
- **Description**: Documentation for web frameworks used in the project.
- **Source**: [Django](https://docs.djangoproject.com/) / [Node.js](https://nodejs.org/)

**REF-04: Frontend Development**
- **Description**: Documentation for the frontend frameworks used in BuyIt.
- **Source**: [React](https://react.dev/) / [Vue.js](https://vuejs.org/)

**REF-05: Security Standards**
- **Description**: Guidelines for authentication and user data protection.
- **Source**: [OAuth Authentication](https://oauth.net/) / [GDPR Compliance](https://gdpr.eu/)

**REF-06: HTTPS Encryption**
- **Description**: SSL/TLS encryption for secure communication.
- **Source**: [Let’s Encrypt](https://letsencrypt.org/)

# 3. Specific Requirements
## 3.1. External Interfaces

| **Code** | **Item**  | **Description** |
|---------|-----------|----------------------------------|
| EI-01   | System Interfaces | BuyIt integrates with e-commerce APIs for product data retrieval and authentication. |
| EI-02   | User Interfaces | A responsive web UI with filters, recommendations, and authentication. |
| EI-03   | Data Formats | Uses JSON for API data exchange and PostgreSQL/MongoDB for storage. |
| EI-04   | Security Protocols | Implements HTTPS encryption and OAuth authentication. |


## 3.2. Functions
| **Code**   | **Functionality**                                      |
|----------|--------------------------------------------------------|
| FR-01    | In case the user want to have an account the system should provide the hability to create one.  |
| FR-02    | If the user is an entrepreneur the system should provide the ability to upload a register product information. |
| FR-03    | While the user is using the webpage the system must display the products from diferents stores. |
| FR-04    | In case the user want a product the system should compare this product with similar products from different brands. |
| FR-05    | If the user want to search the system could provide an advanced search functionality with AI. |
| FR-06    | The Webpage must provide web scraping powered by AI. |
| FR-07    | In case the user want a custumer support the webpage should create a chat with AI to help the user.  |
| FR-08    | The web application must have a data base for products and users to have a better comparison.  |
| FR-09    | If the user want to create an account shall be authenticated with a phone number. |
| FR-10    | If the user want to save favorite products in this webpage the system shall provide the user the possibility to do it.
| FR-11    | If the user search for a specific product the system should display detail information for this product |
| FR-12    | If the user is using the webpage the system should be interactive and intuitive. |
| FR-13    | The webpage should give a most similar experience like buying in a shopping mall. |
| FR-14    | The webpage should provide a product recommendation based on the user favorite products.|
| FR-15    | The webpage should provide a multi-language support.   |
| FR-16    | The webpage shall be able to use in mobile and desktop. |
| FR-17    | If the user want to write a review the system should be provide the ability to review and rating the product.|
| FR-18    | After user click on a product the system should redirect the user to the product brand web.  |
| FR-19    | The system must integrate APIs for data scrapping. |
| FR-20    | After the user closes the webpage when there is an account open the system should maintain the account open |




## 3.3. Usability Requirements

| **Code** | **Requirement** |
|---------|-------------------------------------------------|
| UR-01 | The web application must maintain a **consistent visual structure**, using a cohesive style and color palette. |
| UR-02 | The web application must **load quickly** on any device with a stable internet connection. |
| UR-03 | The web application must provide **clear feedback** when actions such as adding or deleting a habit are performed, confirming success. |
| UR-04 | The web application must **handle errors effectively**, displaying clear and useful error messages. |
| UR-05 | The web application must include a **responsive design**, ensuring adaptation to different screen sizes and devices. |


## 3.4. Performance Requirements
| **Code** | **Requirement** |
|---------|-------------------------------------------------|
| PR-01 | The homepage should load within **3 seconds** on a stable internet connection. |
| PR-02 | The system must support at least **500 concurrent users** with minimal latency. |
| PR-03 | Web scraping operations should **not exceed 5 seconds** per query. |
| PR-04 | The system should dynamically scale based on traffic demands using cloud-based infrastructure. |
| PR-05 | The platform should maintain at least **99.5% uptime** during operational hours. |


## 3.5. Logical Database Requirements

| **Code** | **Requirement** |
|---------|-------------------------------------------------|
| DR-01 | All sensitive data, including passwords and personal details, must be encrypted. |
| DR-02 | Implement **role-based access control (RBAC)** to restrict unauthorized access. |
| DR-03 | Store user data (username, email, encrypted password, role) securely. |
| DR-04 | Users must have the option to **delete their accounts** permanently. |
| DR-05 | Log **all database transactions** to monitor unauthorized access attempts. |
| DR-06 | Each product entry must be linked to a **brand** and contain attributes (name, price, size, etc.). |
| DR-07 | The database must support **AI-powered web scraping** to update product listings dynamically. |
| DR-08 | Integrate **third-party authentication** without storing plain-text passwords. |
| DR-09 | Implement indexing on frequently queried fields (e.g., product name, brand) to improve search performance. |
| DR-10 | Administrators should have **audit capabilities** to monitor entrepreneur accounts. |

## 3.6. Design Constraints

| **Code** | **Constraint** |
|---------|-------------------------------------------------|
| DC-01 | Initial focus on desktop design, with future support for mobile devices. |
| DC-02 | Must comply with **GDPR** guidelines for user data handling. |
| DC-03 | AI is limited to **data scraping and personalized recommendations**, avoiding complex ML decision-making. |
| DC-04 | The project must operate within a **minimal budget** for hosting and API usage. |
| DC-05 | Prioritize **ease of use** over excessive graphical elements. |

# 4. Video
[Introduction to BuyIt](https://youtu.be/1DWjTeLKasM?si=SqTHAeE-hWHr_WfS)

# 5. Project Management
- [Wiki del proyecto](https://github.com/maortizc2/BuyIt/wiki)
- [Requirements](https://github.com/maortizc2/BuyIt/wiki/Requirements)

