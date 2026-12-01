# Urban Company AI Assistant

## 1. Project Overview
The Urban Company AI Assistant is an AI-powered application that helps customers find service professionals, ask questions, and create service requests through chat.

It also helps professionals manage their profiles and requests, assists with customer emails, and allows administrators to manage the AI system.

## 2. Project Objectives
- Provide AI-powered customer support.
- Find professionals based on service category and city.
- Create service requests through chat.
- Help professionals manage their profiles and requests.
- Automate customer email responses.
- Provide an admin dashboard to manage AI features.

## 3. Technology Stack
- **Frontend:** React.js, Tailwind CSS
- **Backend:** Python, FastAPI
- **Database:** MySQL
- **AI Providers:** Gemini, OpenAI, Claude, OpenRouter
- **API Testing:** Postman
- **Version Control:** Git and GitHub

## 4. Main Features
1. **Knowledge Brain:** Collect information from website pages, PDFs, Word documents, and support content.
2. **Rules and Skills:** Create and manage AI rules and workflows.
3. **AI Provider Management:** Configure multiple AI providers and fallback models.
4. **Customer Chat:** Answer questions and create service requests.
5. **Professional Chat:** Manage profiles and check request status.
6. **Email Assistant:** Generate and manage email replies.
7. **Ticket Management:** Track customer and professional conversations.
8. **Admin Console:** Manage AI responses, knowledge, tickets, and analytics.
9. **Safety:** Protect customer and professional data.

## 5. Database Design
The application uses these five main MySQL tables:
- `users_data`
- `categories`
- `membership_plans`
- `leads`
- `lead_matches`

Additional tables will be created to support knowledge management, rules, skills, AI providers, AI logs, tickets, emails, and lessons.

## 6. AI Tool Calling
The AI assistant will use backend tools to perform real operations:
- `find_professionals`
- `create_request`
- `get_my_requests`

The tools retrieve actual database information and prevent the AI from inventing professionals or requests.

## 7. Security
- Protect professional-specific information.
- Prevent professionals from accessing other professionals' data.
- Hide professional contact details from customers.
- Save customer requests only after confirmation.
- Store API keys securely.

## 8. Why I Chose This
- **React:** To build an interactive frontend.
- **FastAPI:** To create backend APIs.
- **MySQL:** To store and manage application data.
- **RAG:** To provide answers based on trusted documents.
- **Tool Calling:** To connect AI responses with real database operations.

## 9. Project Status
Planning and initial development.

## 10. Author
Developed as part of an AI application development project.
