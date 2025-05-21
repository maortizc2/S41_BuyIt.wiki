## Table of Contents  
1. [Ptoject Requirements](#1-project-requirements)   
2. [System Design](#2-system-design)  
   - [Deployment View](#21-deployment-view)  
   - [Implementation View](#22-implementation-view)  
   - [Data Model](#23-data-model)
3. [Usability Analysis](#3-usability-analysis)
4. [Repository](#4-repository)
5. [Video](#6-video)  
6. [Project Management](#6-project-management)  
   - [Backlog](#61-backlog)  
   - [Weekly Meetings](#62-weekly-meetings)  
   - [Sprint Retrospective](#63-retrospective)
7. [Sprint Review](#7-sprint-review)



## 1. Project Requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|------------------------|--------------------------|------------------------|--------|
|User Registration       |Allow users to create accounts  | yes   |  1   |
|Entrepreneur Registration|Allow entrepreneurs to register and upload product information. | no   |        |
|Product Browsing        |Users can browse products from multiple brands|  yes    |    2    |
|Product Comparison      |Users can compare products side-by-side, to make the best decision|  yes    |    3    |
|Search and Filtering    |Users can filter products by price, brand, size, color, etc, with AI|  yes   |   2     |
|AI-Driven Scraping      |Implement AI to scrape product data from external websites|  yes     |   3     |
|AI-Costomer Support     |Ensure the platform is easy to use for everyone|  yes      |   4    |
|Product Datasets        |Integrate a datasets for product to manage the comparison efficiently|  yes    |  1   |  
|API Integration         |Integrate with third-party APIs for data scraping.| yes | 3 |
|Favorite Products       |Allow users to save favorite products in this website| yes |  2 |
|Product Details Page    |Display detailed information for each product| yes  | 4 |
|Desing                  |The webpage will be interactive and intuitive| yes | 4 |
|Experince               |Interact with this page will be as going to a real shopping mall| yes  | 4 |
|Product recomentacion   |This website will recommed products based on the user favorite products| no | |
|Language                |Support multiple languages (e.g., Spanish, English)| no  | |
|Screen                  |This webpage is usefull in mobile and desktop| yes | |
|User Reviews            |Allow users to leave reviews for products| yes  | 4 |
|Redirect                |The webpage will redirect the user to the buying page of the product| yes  | 1 |
|Autentication Profile   |The webpage will autenticated accounts by a phone number| no | |
|Save Account            |After closed the page, the account is going to be save and always open| yes | 1 |    

---

## 2. System Design

### 2.1. Deployment View
<p align="left">
  <img src="https://github.com/user-attachments/assets/0888ac09-764f-47c3-b9cc-267b411c001d" width="1000">
</p>

### 2.2. Implementation View
<img width="566" alt="Captura de pantalla 2025-04-21 a la(s) 10 11 37 a m" src="https://github.com/user-attachments/assets/103cd65c-7e74-437f-9900-1bae608658ec" />


### 2.3. Data Model
<p align="left">
  <img src="https://github.com/user-attachments/assets/4dd05d91-5322-4048-9577-fcd0e9982c02" width="600">
</p>

---

## 3. Usability Analysis
 Comment / Observation |Possible improvement action| Improvement implementation (YES/NO)|
|--------------|--------------|--------------|
| The images do not match the product | Choose one of the pictures from the product’s source page | NO |
| The comparisons are displayed in Markdown format. | Modify the text display format | YES |
| There is no search option. | Add a search bar to the website | YES |
| There is no review section | Create a review area on the website| YES |
| It is possible to like the articles | Create a favorites section for your entrepreneur account. | YES |

---
## 4. Repository

* [BuyIt Repository](https://github.com/maortizc2/BuyIt/)
<p align="center">


* [README.md](https://github.com/maortizc2/BuyIt/blob/main/README.md)
<p align="left">
  <img src="https://github.com/user-attachments/assets/86bd1ef1-1f4a-42da-85ba-9d378d77e899" width="500">
</p>

---

## 5. Video
* [Deliverable #4](https://youtu.be/UoRkKFX9UcA?feature=shared)

---

## 6. Project Management

### 6.1. Backlog
* [Backlog](https://github.com/users/maortizc2/projects/2/views/1)
<p align="left">
  <img src="https://github.com/user-attachments/assets/0d2ffd97-986f-4273-a98d-605c979d49f1" width="500">
</p>

### 6.2. Weekly Meetings
* [Weekly 13 - Weekly 17](https://github.com/maortizc2/BuyIt/wiki/Reports)

### 6.3. Retrospective
* [Retrospective 4](https://github.com/maortizc2/BuyIt/wiki/Reports)
* [Retrospective 5](https://github.com/maortizc2/BuyIt/wiki/Reports)

---
## 7. Sprint Review

### Pitch from a single team member

As a student and developer, I often find it overwhelming to compare products from different online stores. Each brand has its own website, layout, and pricing — and going through all of them just to find one good option can take forever. That’s why we built **BuyIt**. Our platform brings together fashion products from multiple Colombian brands into a single place, making it easier for users to compare prices, styles, and features. We also use AI to help people discover products they might not have considered. It’s fast, responsive, and focused on giving users the closest thing to a smart shopping assistant — without actually selling anything.

### Requirements developed for this Sprint

| Feature / Requirement                          | Description                                                                 |
|------------------------------------------------|-----------------------------------------------------------------------------|
| Real-time product aggregation                  | We implemented web scraping to pull live data from national fashion websites. |
| Search and filter system                       | Users can search for products and apply filters like brand, price, and size. |
| Product comparison engine                      | The platform allows comparing multiple products side-by-side.               |
| AI-based recommendation system                 | We trained a basic AI model to suggest relevant alternatives to users.      |
| Mobile-responsive interface                    | The layout adapts well to both desktop and mobile screens.                  |
| User account creation with OAuth               | Users can register or log in using Google or Facebook securely.             |
| Wishlist and favorites                         | Registered users can save their favorite products for later.                |
| Entrepreneur product panel                     | We created a space where small businesses can upload and promote their items. |
| Security and compliance                        | We wrote and added the privacy policy, terms of service, and ensured GDPR alignment. |
| Post-launch feedback loop                      | We used real user feedback (from classmates and chats) to refine the UI and fix bugs. |

---

This sprint helped us finalize and polish the MVP, test the system in real conditions, and focus on performance, user onboarding, and AI recommendations. While we faced some challenges with security and filtering speed, we addressed most of them before the public release. We also started thinking ahead — about scalability, better AI models, and even post-launch improvements. Overall, I feel proud of how far we’ve come and what we achieved together as a team.

