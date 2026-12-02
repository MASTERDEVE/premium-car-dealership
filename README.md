# 🚗 Premium Car Dealership

A full-stack MERN web application for exploring, comparing, and purchasing premium pre-owned luxury cars in India.

The platform provides a seamless car-buying experience with advanced vehicle discovery, detailed specifications, user authentication, test-drive scheduling, enquiries, reservations, and administrative management.

## ✨ Features

### 👤 User Features
- User registration and secure authentication.
- Browse premium pre-owned luxury cars.
- Advanced search, filtering, sorting, and pagination.
- Detailed vehicle pages with image galleries and specifications.
- Compare multiple vehicles.
- Add cars to favourites.
- Manage user profiles.
- Schedule test drives.
- Submit vehicle enquiries.
- Reserve vehicles through the platform.
- Test-mode payment gateway integration.

### 🛠️ Admin Features
- Dedicated admin dashboard.
- Manage vehicle inventory.
- Manage reservations and customer enquiries.
- Monitor dealership activities.

## 🧰 Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| API | REST APIs |
| Authentication | Secure authentication and authorization |
| Testing | Automated tests |
| Payments | Payment gateway (test mode) |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

The application follows a client-server architecture.

```text
Premium-Car-Dealership/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── ...
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── package.json
│
└── README.md
```

*Directory structure is illustrative; adjust it to match the actual repository.*

## ⚙️ Installation & Setup

### Prerequisites
- Node.js
- npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/MASTERDEVE/premium-car-dealership.git

cd premium-car-dealership
```

### 2. Configure the Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Add any additional environment variables required by your implementation.

Start the backend:

```bash
npm start
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in your terminal.

## 🔄 Application Workflow

1. Users browse available premium vehicles.
2. Search and filtering help users find suitable cars.
3. Users explore detailed vehicle information.
4. Registered users can save favourites and compare vehicles.
5. Users can submit enquiries or schedule test drives.
6. Users can reserve vehicles through the platform.
7. Administrators manage inventory and customer activities through the admin dashboard.

## 🎯 Project Objectives

- Develop a scalable full-stack automotive marketplace.
- Implement RESTful APIs using Node.js and Express.js.
- Manage application data using MongoDB and Mongoose.
- Build responsive and reusable frontend components.
- Implement authentication and protected routes.
- Integrate vehicle reservation and payment workflows.

## 🚀 Future Enhancements

- Cloud deployment and hosting.
- Image storage and optimization.
- Advanced recommendation system.
- Real-time notifications.
- Production payment gateway integration.
- Enhanced analytics for administrators.

## 👩‍💻 Developer

**Vanshika Aggarwal**

B.Tech | Artificial Intelligence & Data Science

Interested in Software Development, Backend Engineering, and Cloud Technologies.

---

⭐ If you find this project interesting, consider giving the repository a star!
