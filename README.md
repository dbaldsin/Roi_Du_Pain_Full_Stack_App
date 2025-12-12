# Roi du Pain  
### Full-Stack Bakery E-Commerce Application (Ruby on Rails)

## Project Summary

**Roi du Pain** is a full-stack e-commerce web application designed and built to simulate a real-world bakery ordering platform. The system enables customers to browse products, manage carts, and place orders, while providing staff and administrators with secure tools for inventory, pricing, and order management.

The application was developed end-to-end using **Ruby on Rails**, covering **backend logic, frontend views, database design, authorization, APIs, and automated testing**. The project emphasizes production-style architecture, clean code, and test-driven development practices.

---

## Key Highlights

- End-to-end **full-stack development** (frontend + backend)
- Realistic **business logic** for ordering, pricing, and availability
- **Role-based authorization** (customers, staff, admins)
- RESTful API design with JSON responses
- Extensive automated testing with high coverage
- Production-style Rails architecture following best practices

---

## Core Features

### Customer Experience
- Browse bakery items and categories
- View detailed product information and pricing
- Add, update, and remove items from cart
- Place and review orders
- Manage delivery addresses

### Staff & Admin Tools
- Create, update, and manage bakery products
- Control pricing and availability
- View and process customer orders
- Access restricted functionality via role-based permissions

### Platform Capabilities
- Secure authentication and authorization
- Input validation and error handling
- RESTful routing and clean MVC separation
- JSON API endpoints for select resources

---

## Technical Stack

- **Framework:** Ruby on Rails  
- **Languages:** Ruby, HTML, CSS  
- **Database:** SQLite (development & testing)  
- **Authorization:** CanCanCan  
- **Testing:** Minitest, FactoryBot  
- **APIs:** RESTful JSON endpoints  
- **Version Control:** Git, GitHub  

---

## Engineering & Design Decisions

- Followed **MVC architecture** to ensure maintainability and scalability  
- Encapsulated business logic within models to prevent controller bloat  
- Used factories and contexts to create clean, reusable test data  
- Designed permissions using a centralized authorization strategy  
- Ensured all critical logic paths were covered by automated tests  

---

## Testing & Quality Assurance

- Comprehensive unit and controller tests
- Validation of edge cases and authorization rules
- High line and branch coverage
- Test data managed using FactoryBot

Run the test suite with:
```bash
rails test
```

For local Setup:
```bash
git clone https://github.com/your-username/roi-du-pain.git
cd roi-du-pain
bundle install
rails db:create db:migrate db:seed
rails server
```
Access the app at:
```
http://localhost:3000
```


