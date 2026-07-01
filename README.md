# Secure Routing Framework - Protected Routes & Data Isolation

A multi-user enterprise-grade Node.js & Express backend architecture built as part of the MERN Stack specialization. This iteration (Update 4) establishes strict route protection boundaries via custom authorization middleware, relational document mapping in MongoDB, and rigorous resource ownership validation constraints.

---

## 🚀 Features

- **Route Guard Middleware:** Intercepts HTTP requests to extract, parse, and mathematically validate incoming JSON Web Tokens (JWT) from the `Authorization: Bearer <token>` header.
- **Relational Data Mapping:** Upgraded the Mongoose Task Schema to maintain strict structural references to the `users` collection using `mongoose.Schema.Types.ObjectId` and document population referencing (`ref`).
- **Complete Data Isolation:** Filtered read streams dynamically (`taskModel.find({ user: req.userId })`) to guarantee users can only query records bound to their private unique identifier.
- **Resource Ownership Audit:** Enforced security evaluation points inside update and delete controller pipelines to block cross-user data manipulation via parameterized ID injections.
- **Chronological Sorting:** Implemented query optimization via descending order index sorting (`.sort({ createdAt: -1 })`) for rapid data rendering.

---

## 🛠️ Tech Stack

- **Runtime & Framework:** Node.js & Express.js (v5.2.1)
- **Database Architecture:** MongoDB & Mongoose ODM (v9.7.3)
- **Security Engineering:** JsonWebToken (v9.0.3) & Bcryptjs (v3.0.3)

---

## 📁 Project Directory Layout

```text
├── config/
│   └── dbconnection.config.js   # Secure connection engine for MongoDB Atlas layers
├── controllers/
│   └── tasks.controller.js      # Relational task CRUD managers with identity filters
├── middleware/
│   └── authz.middleware.js      # Custom route guard and token verification filter
├── models/
│   ├── tasks.model.js           # Schema establishing user-task relational linkage
│   └── users.model.js           # Schema managing hashed identity profiles
├── routes/
│   ├── task.route.js            # Fully protected API endpoints
│   └── user.route.js            # Authentication entry gateways
├── main.js                      # Central driver with tailored DNS configuration
└── package.json                 # Dependency configuration manifests