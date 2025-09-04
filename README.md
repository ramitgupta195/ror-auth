## 📝 Employee CRUD APIs (With JWT Authentication)

This section explains how the **Employee CRUD functionality** was implemented in the Rails API app:

---

### 1. Generate Employee model

```bash
rails generate model Employee name:string email:string position:string
rails db:migrate
```

* This creates the `employees` table with the necessary fields.

---

### 2. Create EmployeesController

* Generated via:

```bash
rails generate controller Employees
```

* Controller handles all CRUD actions:

  * `index` → List all employees
  * `show` → Show a single employee
  * `create` → Add a new employee
  * `update` → Edit an employee
  * `destroy` → Delete an employee

* JWT authentication is enforced with:

```ruby
before_action :authenticate_user!
```

* Strong parameters are handled in:

```ruby
def employee_params
  params.require(:employee).permit(:name, :email, :position)
end
```

---

### 3. Add routes

```ruby
resources :employees
```

* This sets up RESTful routes for all CRUD actions.
* The full URL paths are plural (`/employees`).

---

### 4. Testing the API

* Used **Postman** or **curl** to test all CRUD endpoints.
* Remember to include the **JWT token** in the Authorization header:

```
Authorization: Bearer <YOUR_JWT_TOKEN>
```

* Examples:

  * **Create Employee:** `POST /employees`
  * **List Employees:** `GET /employees`
  * **Show Employee:** `GET /employees/:id`
  * **Update Employee:** `PATCH /employees/:id`
  * **Delete Employee:** `DELETE /employees/:id`

* Make sure the JSON body is valid (no trailing commas).

---

### 5. JWT Authentication Flow

1. Signup a new user: `POST /signup`
2. Login: `POST /login` → Receive JWT token
3. Use token in Authorization header to access `/employees` endpoints
4. Logout: `DELETE /logout` → Revokes JWT token

---

### 6. Git Branch

* All Employee CRUD changes are committed in a separate branch: `basic-crud`

```bash
git checkout -b basic-crud
git add .
git commit -m "Add basic Employee CRUD APIs with JWT authentication"
git push -u origin basic-crud
```
