# Next.js template

This is a Next.js template with shadcn/ui.

## Adding components

To add components to your app, run the following command:

```bash
npx shadcn@latest add button
```

This will place the ui components in the `components` directory.

## Using components

To use the components in your app, import them as follows:

```tsx
import { Button } from "@/components/ui/button";
```



# 🍕 PizzaHub

PizzaHub is a full-stack pizza ordering platform where customers can explore delicious pizzas, place orders, and manage their purchases. Vendors can manage their pizza menus and orders, while administrators can manage users, vendors, and platform activities.

## ✨ Key Features

### Customer Features
- Browse available pizzas and menu items.
- View pizza details, prices, and images.
- Place and manage orders.
- Secure authentication with email and social login.
- Secure online payments using Stripe.
- Manage customer profile information.

### Vendor Features
- Dedicated vendor dashboard.
- Add, update, and manage menu items.
- Upload menu item images.
- Manage incoming customer orders.
- View dashboard statistics.
- Manage subscription plans.

### Admin Features
- Dedicated admin dashboard.
- View platform statistics.
- Manage all registered users.
- Search and filter users by role.
- Block and unblock users.
- Manage platform activities.

### General Features
- Responsive design for mobile, tablet, and desktop.
- Role-based access control.
- Secure authentication and API authorization.
- Toast notifications for user feedback.
- Modern and user-friendly interface.

## 🛠️ Technology Stack

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Lucide React
- Better Auth
- React Hot Toast
- Next Themes (if installed)

### Backend
- Node.js
- Express.js
- MongoDB
- Better Auth
- Stripe
- ImgBB API

### Development Tools
- npm
- Git
- GitHub
- VS Code

## 📦 Installation

You need to install and run the frontend and backend separately.

### Prerequisites

Make sure you have installed:

- Node.js (LTS version recommended)
- npm
- MongoDB database
- Git

### 1. Clone the Frontend Repository

```bash
git clone YOUR_CLIENT_REPOSITORY_URL
cd pizzahub-client
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Configure Frontend Environment Variables

Create a `.env.local` file in the frontend root directory:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
```

### 4. Run the Frontend

```bash
npm run dev
```

Frontend will run at:

```text
http://localhost:3000
```

### 5. Clone the Backend Repository

Open another terminal:

```bash
git clone YOUR_SERVER_REPOSITORY_URL
cd pizzahub-server
```

### 6. Install Backend Dependencies

```bash
npm install
```

### 7. Configure Backend Environment Variables

Create a `.env` file in the backend root directory:

```env
PORT=5000

DB_USER=your_mongodb_username
DB_PASSWORD=your_mongodb_password

CLIENT_URL=http://localhost:3000

IMGBB_API_KEY=your_imgbb_api_key

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
```

Add any additional environment variables required by your backend implementation.

### 8. Run the Backend

```bash
npm run dev
```

Backend will run at:

```text
http://localhost:5000
```

## 🔐 Environment Variables

### Frontend Environment Variables

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Backend API base URL |

### Backend Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `DB_USER` | MongoDB username |
| `DB_PASSWORD` | MongoDB password |
| `CLIENT_URL` | Frontend application URL |
| `IMGBB_API_KEY` | ImgBB image hosting API key |
| `STRIPE_SECRET_KEY` | Stripe secret API key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |

**Important:** Never upload `.env` or `.env.local` files containing real credentials to GitHub. Add them to `.gitignore`.

## 🚀 Running the Project Locally

Start both applications in separate terminals.

**Frontend:**

```bash
cd pizzahub-client
npm run dev
```

**Backend:**

```bash
cd pizzahub-server
npm run dev
```

Then visit:

```text
http://localhost:3000
```

Make sure your MongoDB database and required API credentials are configured before running the application.

## 🌐 Live Website

**Live Demo:** https://pizzahub-client-bay.vercel.app

## 📂 Repository Links

- **Frontend Repository:** https://github.com/Digonto12ds/pizzahub-client
- **Backend Repository:** https://github.com/Digonto12ds/pizzahub-server

## 👨‍💻 Developer

Developed as a full-stack web development project using Next.js, Express.js, MongoDB, Better Auth, and Stripe.