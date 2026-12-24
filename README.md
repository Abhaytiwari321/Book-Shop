# 📚 BookShop

A full-stack MERN bookstore website. Visitors can browse free books on the home page, sign up and log in, see the full book catalogue, and send a message through the contact form.

## Features

- **Sign up / log in**: user accounts stored in MongoDB, passwords hashed with bcrypt; the logged-in user is kept in React Context and localStorage
- **Protected page**: the full book catalogue (`/books`) is only available after login; visitors are redirected to sign up
- **Book catalogue**: books (name, title, category, price, image) are loaded from MongoDB through a REST API
- **Free books slider**: the home page shows books from the "Free" category in a carousel (React Slick)
- **Contact form**: form validation with React Hook Form; messages are saved in MongoDB
- **Toast notifications** for login, sign-up and form results (React Hot Toast)
- **Responsive UI** with Tailwind CSS and DaisyUI, including dark mode

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS, DaisyUI, Axios, React Hook Form, React Slick, React Hot Toast |
| Backend | Node.js, Express 5, Mongoose, bcrypt, CORS, dotenv |
| Database | MongoDB (User, Books, Contact models) |

## API

| Method | Route | What it does |
|---|---|---|
| `POST` | `/user/signup` | Create an account |
| `POST` | `/user/login` | Log in |
| `GET` | `/book` | List all books |
| `POST` | `/contact` | Save a contact-form message |

## Run locally

**Backend**

```bash
cd backend
npm install
# create backend/.env with:
#   PORT=3000
#   MONGODB_URI=<your MongoDB connection string (without database name)>
npm start                 # http://localhost:3000
```

**Frontend**

```bash
cd Frontend
npm install
npm run dev               # http://localhost:5173
```

## Project structure

```
backend/src/
  index.js / app.js     Express server
  routers/              user, book, contact routes
  controllers/          request handlers
  models/               User, Books, Contact (Mongoose)
  db/                   MongoDB connection
Frontend/src/
  Pages/                Home, Books, About, Contact
  components/           Navbar, Cards, Free books slider, Login, Sign up, Footer
  Context/              Auth provider
```

## Roadmap

- Shopping cart and checkout
- Admin page to add, edit and delete books and read contact messages
- Payment gateway
- Forgot-password flow

## Author

**Abhay Tiwari** – [GitHub](https://github.com/Abhaytiwari321) · [LinkedIn](https://www.linkedin.com/in/abhay-tiwari-89a507256)
