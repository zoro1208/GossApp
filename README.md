# GossApp 💬

GossApp is a real-time chat application that allows users to communicate through private one-to-one conversations and group chats. Users can create groups, manage group members, and share images, providing a simple platform for seamless communication.

## 🚀 Features

- **User Authentication:** Secure user registration and login using JWT authentication.
- **One-to-One Chat:** Real-time private messaging between users.
- **Group Chat:** Create and participate in group conversations.
- **Group Management:** Add and remove members from existing groups.
- **Image Sharing:** Share images within conversations.
- **Real-Time Communication:** Send and receive messages using Socket.IO.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| Socket.IO | Real-time communication |
| JWT | Authentication |
| CSS | Styling |
| Postman | API testing |

## 📂 Project Structure

The application follows a client-server architecture:

- **Frontend:** React-based user interface.
- **Backend:** Node.js and Express.js server handling APIs, authentication, and application logic.
- **Database:** MongoDB for storing application data.
- **Real-Time Layer:** Socket.IO for real-time messaging.

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd GossApp
   ```

3. Install backend dependencies:

   ```bash
   cd backend
   npm install
   ```

4. Install frontend dependencies:

   ```bash
   cd ../frontend
   npm install
   ```

### Environment Variables

Create a `.env` file in the backend directory and configure the required environment variables.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Use the variable names expected by your application configuration.

### Run the Application

Start the backend server:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Open the local frontend URL displayed in the terminal.

## 🔮 Future Improvements

- Improve the chat experience with additional messaging features.
- Add support for sharing different file types.
- Enhance group chat management.
- Improve the overall user interface and experience.

## 👨‍💻 Author

**Rehan Sikandar Shaikh**

- GitHub: [zoro1208](https://github.com/zoro1208)
- LinkedIn: [Rehan Shaikh](https://www.linkedin.com/in/rehan-shaikh-5434262b7/)

---

*GossApp – Connect, Chat, and Share.*
