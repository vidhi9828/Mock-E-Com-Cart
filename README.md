# Vibe Commerce - E-Commerce Shopping Cart

A full-stack e-commerce shopping cart application built for technical screening, demonstrating modern web development practices with React, Node.js/Express, and RESTful API design.

## 🎯 Project Overview

This application showcases a complete e-commerce flow including:
- Product catalog browsing
- Shopping cart management (add, remove, update quantities)
- Checkout process with form validation
- Mock order confirmation system

## 🏗️ Tech Stack

### Frontend
- **React** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Shadcn UI** - Component library
- **React Hook Form** - Form handling
- **Wouter** - Routing
- **TanStack Query** - Data fetching

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **TypeScript** - Type safety
- **In-memory storage** - Data persistence (MVP)

## 📁 Project Structure

```
project-folder/
│
├── backend/          # Node.js/Express backend
│   ├── routes.ts     # API route handlers
│   ├── storage.ts    # Data storage layer
│   ├── shared/       # Shared types between frontend & backend
│   └── ...
│
├── frontend/         # React frontend
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page components
│   │   ├── data/         # Mock data
│   │   └── types.ts      # TypeScript definitions
│   └── index.html
│
└── README.md         # This file

Note: The build system uses symlinks (client → frontend, server → backend, 
shared → backend/shared) to maintain compatibility with the Vite configuration.
```

## 🚀 Getting Started

### Prerequisites
- Node.js 20.x or higher
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

The application will be available at the URL shown in your Replit workspace.

## 🔌 API Endpoints

### Products
- `GET /api/products` - Retrieve all products
  - Returns: Array of products with id, name, price, image, description

### Shopping Cart
- `GET /api/cart` - Get current cart with calculated total
  - Returns: Cart items and total amount

- `POST /api/cart` - Add item to cart
  - Body: `{ productId: string, quantity: number }`
  - Returns: Updated cart

- `DELETE /api/cart/:id` - Remove item from cart
  - Params: Cart item ID
  - Returns: Updated cart

### Checkout
- `POST /api/checkout` - Process mock checkout
  - Body: `{ name: string, email: string, cartItems: CartItem[] }`
  - Returns: Receipt with order number, items, total, and timestamp

## ✨ Features

### Implemented (MVP)
✅ Product catalog with 8 mock products  
✅ Responsive product grid layout  
✅ Add to cart functionality  
✅ Shopping cart with quantity controls  
✅ Remove items from cart  
✅ Real-time cart total calculation  
✅ Checkout form with validation  
✅ Mock order confirmation  
✅ Receipt display with order details  
✅ Toast notifications for user feedback  
✅ Fully responsive design (mobile/tablet/desktop)  
✅ Error handling  

### Bonus Features
✅ In-memory data persistence during session  
✅ Comprehensive error handling  
✅ Professional UI/UX with modern design  

### Future Enhancements
- PostgreSQL database integration for persistent storage
- User authentication system
- Multiple user cart management
- Real payment gateway integration (Stripe)
- Product search and filtering
- Product categories
- Order history
- External API integration (Fake Store API)
- Admin dashboard
- Inventory management

## 🎨 Design Highlights

- **Modern UI**: Clean, conversion-optimized e-commerce design
- **Responsive**: Mobile-first approach with breakpoints for all screen sizes
- **Accessible**: Semantic HTML, ARIA labels, keyboard navigation
- **Interactive**: Smooth transitions, hover effects, loading states
- **Professional**: Consistent spacing, typography, and color system

## 🧪 Testing

The application includes comprehensive test IDs (`data-testid`) for:
- All interactive elements (buttons, inputs, links)
- Dynamic content (product cards, cart items)
- Key user flows (add to cart, checkout, receipt)

## 📝 Notes

This is a demonstration project created for technical screening purposes. The checkout process is simulated and does not process real payments. Data is stored in-memory and will reset when the server restarts.

## 👨‍💻 Development

### Code Structure
- **Frontend**: Component-based architecture with reusable UI components
- **Backend**: Layered architecture with routes, storage interface, and data models
- **Shared**: TypeScript types shared between frontend and backend
- **Styling**: Utility-first CSS with Tailwind and custom design tokens

### Best Practices
- TypeScript for type safety
- Component composition and reusability
- Separation of concerns (UI, business logic, data)
- Form validation with Zod schemas
- Consistent error handling
- Clean, maintainable code

## 📄 License

This project is created for educational and demonstration purposes.

---

**Built with ❤️ for Vibe Commerce**
