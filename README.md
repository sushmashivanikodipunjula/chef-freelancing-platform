\# Freelancing Platform for Chefs



A MERN Stack web application that connects freelance chefs with customers looking for personalized culinary services. The platform enables chefs to showcase their skills, experience, specialties and pricing while allowing customers to discover chefs, explore dishes, place orders and share feedback.



\## 1. Project Overview



The \*\*Freelancing Platform for Chefs\*\* aims to provide a centralized platform where freelance chefs and customers can connect easily.



Traditional methods of finding and hiring chefs can be time-consuming. This application simplifies the process by allowing chefs to create professional profiles and customers to browse chefs based on their preferences, cuisine, location and budget.



The platform focuses on improving accessibility for freelance chefs and providing customers with convenient culinary service discovery and booking.



\## 2. Objectives



\- Provide chefs with an online platform to showcase their culinary skills and experience.

\- Allow customers to discover and connect with professional chefs.

\- Simplify chef searching and booking.

\- Provide order management functionality for chefs and customers.

\- Enable customers to share ratings and reviews.

\- Improve communication between chefs and customers.



\## 3. Features and Functionality

<img width="525" height="265" alt="image" src="https://github.com/user-attachments/assets/688eeb3b-880a-4fc9-9594-2ed77eb2a3a0" />


\### User Registration and Authentication

\- Registration for chefs and customers.

\- Login and logout functionality.

\- User account management.

\- Password management functionality.

![Uploading image.png…]()


\### Chef Profile Management

\- Create and update chef profiles.

\- Display chef experience and specialties.

\- Showcase dishes and culinary expertise.

\- Display pricing and contact information.

\- Manage customer orders through the chef dashboard.

<img width="505" height="244" alt="image" src="https://github.com/user-attachments/assets/dbd35275-1321-457d-b46b-2e91b64486c0" />


\### Search and Filter

\- Search chefs by name, cuisine or location.

\- Filter chefs based on cuisine type.

\- Sort based on pricing and ratings.

\- Help customers find suitable chefs.

<img width="510" height="245" alt="image" src="https://github.com/user-attachments/assets/ab1b9f2d-155f-4fb6-9634-0d0170ed1c10" />


\### Booking System

\- Submit booking requests for culinary services.

\- Select preferred dates and times.

\- Track booking and order status.

\- Booking notifications as described in the project design.



\### Order Management

\- View current and previous orders.

\- Manage incoming customer orders.

\- Update order status, including accepted, in progress and completed.

<img width="525" height="257" alt="image" src="https://github.com/user-attachments/assets/d5b33a69-06e5-4633-b04d-c48220fea993" />


\### Ratings and Reviews

\- Submit ratings for chefs.

\- Write customer reviews.

\- View reviews on chef profiles.

\- Support chef responses to customer feedback.

<img width="516" height="248" alt="image" src="https://github.com/user-attachments/assets/dfedfe32-2c66-4b13-9924-c7aaadbf3fba" />


\### Customer Support

\- Provide support functionality for chefs and customers.



\## 4. Technologies Used



| Technology | Purpose |

|---|---|

| React.js | Frontend development |

| CSS | Styling and responsive user interface |

| Node.js | Backend runtime environment |

| Express.js | Backend API development |

| MongoDB | Database management |

| React Router | Frontend navigation |



\## 5. Application Architecture



The application follows a client-server architecture using the MERN stack.



```text

&#x20;         Customer / Chef

&#x20;                |

&#x20;                v

&#x20;         React.js Frontend

&#x20;                |

&#x20;                | HTTP Requests

&#x20;                v

&#x20;         Node.js + Express.js

&#x20;                |

&#x20;                v

&#x20;            API Routes

&#x20;                |

&#x20;                v

&#x20;          MongoDB Database

```



\*\*Frontend:\*\* React.js provides the user interface for registration, chef browsing, profiles, bookings, orders and dashboards.



\*\*Backend:\*\* Node.js and Express.js handle application requests and backend operations.



\*\*Database:\*\* MongoDB stores application information, including user, chef profile, order and review data.



\## 6. Main Application Modules



| Module | Description |

|---|---|

| User Registration | Registration and login for chefs and customers |

| Chef Profile | Create and manage chef information |

| Search and Filter | Find chefs and dishes based on preferences |

| Booking System | Submit and manage chef booking requests |

| Order Management | Manage customer orders and order status |

| Reviews and Ratings | Customer feedback and ratings |

| Customer Support | Support for platform users |



\## 7. Project Setup and Installation



\### Prerequisites



Make sure the following tools are installed:



\- Node.js

\- npm

\- MongoDB or MongoDB Atlas

\- Git

\- Visual Studio Code



\### Step 1: Clone the Repository



```bash

git clone https://github.com/sushmashivanikodipunjula/chef-freelancing-platform.git

```



Navigate to the project directory:



```bash

cd chef-freelancing-platform

```



\### Step 2: Install Dependencies



Navigate to the frontend and backend directories containing their respective `package.json` files.



Install dependencies:



```bash

npm install

```



Repeat this in both directories if the project has separate frontend and backend folders.



\### Step 3: Configure Environment Variables



Create a `.env` file in the backend directory.



Example configuration:



```env

PORT=5000

MONGODB\_URI=YOUR\_MONGODB\_CONNECTION\_STRING

```



Use the actual environment variable names expected by the application source code.



Do not upload database credentials, passwords or secret keys to GitHub.



\### Step 4: Start the Backend



Navigate to the backend directory and execute the development command defined in its `package.json`.



For example:



```bash

npm start

```



\### Step 5: Start the Frontend



Open another terminal, navigate to the frontend directory and execute:



```bash

npm start

```



If the project uses a different development script, follow the command specified in its `package.json`.



Open the frontend URL displayed in the terminal.



\## 8. Testing



The project documentation includes functional testing scenarios for different application modules.



The following workflows are important to verify:



\- User registration and login.

\- Chef profile creation and updates.

\- Searching and filtering chefs.

\- Booking and order management.

\- Updating order status.

\- Submitting customer reviews.

\- Viewing chef reviews.

\- Customer dashboard and profile information.



\### Documented Test Results



The academic project report records successful test cases for:



| Test scenario | Expected result | Reported result |

|---|---|---|

| Submit a review | Review submitted with success message | Pass |

| View reviews | Reviews displayed | Pass |

| View customer orders | Orders displayed | Pass |

| View profile information | Profile information displayed | Pass |

| Update profile | Updated profile displayed | Pass |



These are results recorded in the project report. They should be rechecked against the current repository before final submission.



\## 9. AI Development Experience – Code0



\*\*AI Development Tool:\*\* Code0 VS Code Extension



Extension link:



https://marketplace.visualstudio.com/items?itemName=frigga.code0



Code0 is an AI-powered development assistant available in Visual Studio Code. It can assist developers in understanding existing code, improving components, reviewing APIs, identifying bugs and preparing test scenarios.



During the project review and development process, Code0 can be used for the following activities:



\### Activity 1: Understanding Application Architecture



\*\*Task:\*\* Understand the existing MERN application structure.



\*\*Code0 Prompt:\*\*



```text

Analyze my MERN stack project structure.

Explain how React components communicate

with Express APIs and how MongoDB is

integrated into the backend.

```



\*\*Independent Verification:\*\* Review the frontend components, backend routes and database operations to understand the request flow.



\### Activity 2: React Component Development and Review



\*\*Task:\*\* Review React components and improve code readability.



\*\*Code0 Prompt:\*\*



```text

Review the React components used for

chef registration, chef profiles and

customer dashboards.



Identify possible improvements in

component structure, state management

and form validation.

```



\*\*Independent Verification:\*\* Run the frontend and check the relevant screens, navigation and form functionality.



\### Activity 3: Backend API and Database Integration



\*\*Task:\*\* Understand and review Express APIs and MongoDB operations.



\*\*Code0 Prompt:\*\*



```text

Review my Express backend APIs and

MongoDB database operations.



Check request handling, validation,

error handling and database integration.

Suggest improvements where necessary.

```



\*\*Independent Verification:\*\* Review the actual backend implementation and test the relevant API requests.



\### Activity 4: Debugging and Refactoring



\*\*Task:\*\* Investigate development errors and improve code maintainability.



\*\*Code0 Prompt:\*\*



```text

Analyze the error in my application.

Identify the root cause and suggest

a minimal solution.



Explain why the issue occurred and

how I can verify the fix.

```



\*\*Independent Verification:\*\* Reproduce the issue, review the suggested changes and test the affected functionality again.



\### Activity 5: Testing and Validation



\*\*Task:\*\* Prepare functional test scenarios for the application.



\*\*Code0 Prompt:\*\*



```text

Prepare positive and negative test cases

for chef registration, profile management,

search, booking, order management and

customer reviews.



Include expected API responses and

validation scenarios.

```



\*\*Independent Verification:\*\* Execute the applicable test scenarios and compare the actual results with the expected results.



\*\*Code0 Usage Note:\*\* Document the actual prompts used, development activities performed, files reviewed and test results. Only report activities that were genuinely completed using Code0.



\## 10. Known Limitations



\- Advanced features such as community forums and networking can be considered future enhancements.

\- Payment gateway functionality should be verified against the actual implementation.

\- Real-time messaging and notification capabilities should be verified in the current application.

\- Additional automated testing can improve application reliability.



\## 11. Future Enhancements



\- Develop a mobile application for chefs and customers.

\- Introduce geolocation-based chef discovery.

\- Improve booking and scheduling functionality.

\- Add advanced payment options and subscription packages.

\- Implement enhanced communication and notification features.

\- Introduce intelligent chef recommendations based on customer preferences and reviews.



\## 12. Conclusion



The Freelancing Platform for Chefs provides a dedicated online solution for connecting freelance chefs with customers.



The platform focuses on chef profile management, searching and filtering, booking, order management, and customer feedback.



By using React.js, Node.js, Express.js and MongoDB, the project demonstrates the development of a full-stack web application that addresses the requirements of a specialized culinary freelancing marketplace.



\## 13. Author



\*\*Sushma Shivani Kodipunjula\*\*



Software Developer Intern – Practical Assessment



\---



\*\*Project:\*\* Freelancing Platform for Chefs  

\*\*Technology:\*\* MERN Stack  

\*\*AI Development Assistant:\*\* Code0 VS Code Extension

