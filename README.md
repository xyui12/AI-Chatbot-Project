# AI-Chatbot-Project
A full-stack AI-powered chatbot application built with the MERN stack

This project was developed as part of an internship assignment to build a full-stack AI chatbot capable of providing helpful and meaningful responses while maintaining conversation history.

The application allows users to interact with an AI model, save previous conversations, and search through past chats. Throughout the development process, I focused on creating a smooth user experience and ensuring that the chatbot delivers consistent, genuine, and valuable responses.

Features
Ask questions and receive AI-generated responses.
Persistent chat history using MongoDB.
Search functionality for previous conversations.
Automatic loading of saved chats.
Dark mode and light mode support.
Cleanly formatted responses with support for code blocks and bullet points.
Responsive and user-friendly interface.
Tech Stack
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB
AI Integration: OpenRouter API
Deliverables
Built a full-stack AI chatbot using the MERN stack.
Integrated OpenRouter API to enable AI-powered conversations.
Implemented persistent storage of chat history using MongoDB.
Added conversation search and theme-switching functionality.
Focused on maintaining response consistency and providing genuine, valuable interactions.
Designed a simple and intuitive interface for a better user experience.
Running the Project
Backend
cd backend
npm install
npm run dev

Create a .env file inside the backend folder:

PORT=5000
MONGODB_URI=mongodb://localhost:27017/ai-chatbot
OPENROUTER_API_KEY=your-api-key
Frontend
cd frontend
npm install
npm start
