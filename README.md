# Airbnb Clone (MERN Stack)

A full-stack Airbnb Clone web application built using the MERN stack. This project allows users to browse properties, make bookings, and complete secure payments with a smooth and responsive user interface.


## Features

- 🔐 User Authentication (JWT & Google OAuth)  
- 🏠 Property Listing & Management  
- 📅 Booking System with Date Selection  
- 💳 Secure Payment Integration (Razorpay)  
- ☁️ Image Upload using Cloudinary  
- 📱 Responsive UI (React.js)  
- 🔄 RESTful API Integration  


## Tech Stack

### Frontend:
- React.js  
- JavaScript (ES6)  
- HTML, CSS  
- Axios  

### Backend:
- Node.js  
- Express.js  

### Database:
- MongoDB  

### Third-Party Services:
- Razorpay (Payment Gateway)  
- Cloudinary (Image Storage)  
- Google OAuth (Authentication)  


## Project Structure

Airbnb-Clone/
│
├── client/        # React frontend
├── api/           # Node.js backend
├── README.md


## Installation & Setup

### Clone the repository
git clone https://github.com/your-username/airbnb-clone.git
cd airbnb-clone


### Setup Backend

cd api
npm install

Create a `.env` file in `api/`:

PORT=4000
MONGO_URI=your_mongodb_url
JWT_SECRET=your_secret
CLIENT_URL=http://localhost:5173

RAZORPAY_KEY_ID=your_key
RAZORPAY_KEY_SECRET=your_secret

CLOUDINARY_NAME=your_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret

Run backend:
yarn start

### Setup Frontend

cd client
npm install

Create a `.env` file in `client/`:

VITE_BASE_URL=http://localhost:4000/api
VITE_RAZORPAY_KEY=your_key

Run frontend:
npm run dev


## Running the Project

Open two terminals:

Terminal 1 (Backend):
cd api
yarn start

Terminal 2 (Frontend):
cd client
npm run dev

Open in browser:
http://localhost:5173


## Test Payment Details

Card Number: 4111 1111 1111 1111  
Expiry: Any future date  
CVV: 123  
OTP: 1234  

## API Endpoints

- GET /api/places  
- POST /api/places  
- GET /api/bookings  
- POST /api/bookings  
- POST /api/payment/create-order  


## Security

- JWT Authentication  
- Protected Routes  
- Secure Payment Handling  

## Future Enhancements

- Advanced search & filters  
- Recommendation system  
- Real-time notifications  
- Mobile application  

## Author

Your Name  
GitHub: https://github.com/manjunathkondagadupula  


##  License

This project is for educational purposes only.

# If you like this project, give it a star!
