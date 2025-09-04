# Super Employee API Documentation

## Overview
Complete API documentation for Super Employee management including registration, authentication, admin approval workflow, and permission management.

## Base URL
```
http://localhost:3000/api
```

## Authentication
- Super Employee endpoints require JWT token in Authorization header
- Admin endpoints require admin JWT token
- Format: `Authorization: Bearer <your-jwt-token>`

---

## 🔐 Super Employee Authentication

### Super Employee Signup
**POST** `/auth/super-employee-signup`

Register a new super employee with admin approval workflow.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@company.com",
  "password": "SecurePass123!",
  "phone": "9876543210",
  "employeeId": "EMP001",
  "department": "operations",
  "designation": "Operations Manager",
  "reportingManager": "507f1f77bcf86cd799439011",
  "permissions": ["dashboard", "vendors", "kyc"],
  "accessLevel": "limited"
}
```

**Field Specifications:**

**Required Fields:**
- `name` (string): Full name of the employee (2-50 characters)
- `email` (string): Company email address (valid email format)
- `password` (string): Strong password with:
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - At least one special character (@$!%*?&)
- `phone` (string): Phone number (Indian format: 10 digits starting with 6-9)
- `employeeId` (string): Unique employee ID
- `department` (string): Department from predefined list
- `designation` (string): Job title/position

**Optional Fields:**
- `reportingManager` (string): ObjectId of reporting manager (24-character hex)
- `permissions` (array): Array of permissions (default: ["dashboard"])
- `accessLevel` (string): Access level (default: "limited")

**Department Options:**
- `operations` - Operations department
- `support` - Customer support
- `sales` - Sales team
- `marketing` - Marketing department
- `technical` - Technical team
- `finance` - Finance department
- `hr` - Human resources

**Employee Role Options:**
- `junior` - Junior level employee
- `senior` - Senior level employee
- `lead` - Team lead
- `manager` - Manager level
- `director` - Director level
- `executive` - Executive level

**Permission Options:**
- `dashboard` - Access to dashboard
- `vendors` - Vendor management
- `kyc` - KYC verification
- `withdrawals` - Withdrawal management
- `categories` - Category management
- `subscriptions` - Subscription management
- `referrals` - Referral management
- `settings` - System settings
- `super_employees` - Super employee management
- `all` - Full access

**Access Levels:**
- `full` - Complete access
- `limited` - Restricted access (default)
- `readonly` - Read-only access

**Response:**
```json
{
  "success": true,
  "message": "Super employee registration successful. Account is pending admin approval.",
  "data": {
    "superEmployee": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com",
      "phone": "9876543210",
      "role": "super_employee",
      "isActive": false,
      "superEmployeeDetails": {
        "employeeId": "EMP001",
        "department": "operations",
        "designation": "Operations Manager",
        "approvalStatus": "pending",
        "isActive": false
      },
      "createdAt": "2024-01-15T10:30:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Responses:**

**Duplicate User (400):**
```json
{
  "success": false,
  "message": "User with this email, phone, or employee ID already exists"
}
```

**Validation Error (400):**
```json
{
  "success": false,
  "message": "Validation error",
  "errors": [
    {
      "field": "password",
      "message": "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character"
    }
  ]
}
```

### Super Employee Login
**POST** `/auth/login`

Login for super employees with approval status checks.

**Request Body:**
```json
{
  "email": "john.doe@company.com",
  "password": "SecurePass123!"
}
```

**Response (Pending Approval):**
```json
{
  "success": false,
  "message": "Account is pending admin approval"
}
```

**Response (Rejected):**
```json
{
  "success": false,
  "message": "Account has been rejected. Reason: Invalid employee ID or missing documentation"
}
```

**Response (Approved - Success):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com",
      "phone": "9876543210",
      "role": "super_employee",
      "isActive": true,
      "superEmployeeDetails": {
        "employeeId": "EMP001",
        "department": "operations",
        "designation": "Operations Manager",
        "approvalStatus": "approved",
        "isActive": true,
        "permissions": ["dashboard", "vendors", "kyc"],
        "accessLevel": "limited",
        "lastLogin": "2024-01-15T10:30:00.000Z"
      },
      "lastLogin": "2024-01-15T10:30:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

## 👨‍💼 Admin Panel - Super Employee Management

### Get All Super Employees
**GET** `/admin/super-employees?page=1&limit=10&status=all&department=all`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `status` (optional): Filter by approval status (all, pending, approved, rejected)
- `department` (optional): Filter by department (all, operations, support, sales, marketing, technical, finance, hr)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com",
      "phone": "9876543210",
      "role": "super_employee",
      "isActive": true,
      "superEmployeeDetails": {
        "employeeId": "EMP001",
        "department": "operations",
        "designation": "Operations Manager",
        "permissions": ["dashboard", "vendors", "kyc"],
        "accessLevel": "limited",
        "approvalStatus": "approved",
        "isActive": true,
        "approvedBy": {
          "_id": "507f1f77bcf86cd799439012",
          "name": "Admin User",
          "email": "admin@company.com"
        },
        "approvedAt": "2024-01-15T10:30:00.000Z",
        "lastLogin": "2024-01-15T10:30:00.000Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 5,
    "totalItems": 50,
    "itemsPerPage": 10
  }
}
```

### Get Super Employee Details
**GET** `/admin/super-employees/507f1f77bcf86cd799439011`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "phone": "9876543210",
    "role": "super_employee",
    "isActive": true,
    "superEmployeeDetails": {
      "employeeId": "EMP001",
      "department": "operations",
      "designation": "Operations Manager",
      "reportingManager": {
        "_id": "507f1f77bcf86cd799439013",
        "name": "Manager Name",
        "email": "manager@company.com"
      },
      "permissions": ["dashboard", "vendors", "kyc"],
      "accessLevel": "limited",
      "approvalStatus": "approved",
      "isActive": true,
      "approvedBy": {
        "_id": "507f1f77bcf86cd799439012",
        "name": "Admin User",
        "email": "admin@company.com"
      },
      "approvedAt": "2024-01-15T10:30:00.000Z",
      "adminNotes": "Employee credentials verified and approved",
      "lastLogin": "2024-01-15T10:30:00.000Z"
    },
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

### Get Pending Super Employee Approvals
**GET** `/admin/super-employees/pending?page=1&limit=10`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com",
      "phone": "9876543210",
      "role": "super_employee",
      "isActive": false,
      "superEmployeeDetails": {
        "employeeId": "EMP001",
        "department": "operations",
        "designation": "Operations Manager",
        "reportingManager": {
          "_id": "507f1f77bcf86cd799439013",
          "name": "Manager Name",
          "email": "manager@company.com"
        },
        "permissions": ["dashboard", "vendors", "kyc"],
        "accessLevel": "limited",
        "approvalStatus": "pending",
        "isActive": false
      },
      "createdAt": "2024-01-15T10:30:00.000Z"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 3,
    "totalItems": 25,
    "itemsPerPage": 10
  }
}
```

### Approve or Reject Super Employee
**POST** `/admin/super-employees/approve`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body (Approve):**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "status": "approved",
  "adminNotes": "Employee credentials verified and approved"
}
```

**Request Body (Reject):**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "status": "rejected",
  "rejectionReason": "Invalid employee ID or missing documentation"
}
```

**Response (Approve):**
```json
{
  "success": true,
  "message": "Super employee approved successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "role": "super_employee",
    "isActive": true,
    "superEmployeeDetails": {
      "employeeId": "EMP001",
      "department": "operations",
      "designation": "Operations Manager",
      "approvalStatus": "approved",
      "isActive": true,
      "approvedBy": {
        "_id": "507f1f77bcf86cd799439012",
        "name": "Admin User",
        "email": "admin@company.com"
      },
      "approvedAt": "2024-01-15T10:30:00.000Z",
      "adminNotes": "Employee credentials verified and approved"
    }
  }
}
```

**Response (Reject):**
```json
{
  "success": true,
  "message": "Super employee rejected successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "role": "super_employee",
    "isActive": false,
    "superEmployeeDetails": {
      "employeeId": "EMP001",
      "department": "operations",
      "designation": "Operations Manager",
      "approvalStatus": "rejected",
      "isActive": false,
      "rejectedBy": {
        "_id": "507f1f77bcf86cd799439012",
        "name": "Admin User",
        "email": "admin@company.com"
      },
      "rejectedAt": "2024-01-15T10:30:00.000Z",
      "rejectionReason": "Invalid employee ID or missing documentation"
    }
  }
}
```

### Update Super Employee Permissions
**POST** `/admin/super-employees/permissions`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body:**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "permissions": ["dashboard", "vendors", "kyc", "withdrawals"],
  "accessLevel": "limited"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Super employee permissions updated successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "role": "super_employee",
    "superEmployeeDetails": {
      "employeeId": "EMP001",
      "department": "operations",
      "designation": "Operations Manager",
      "permissions": ["dashboard", "vendors", "kyc", "withdrawals"],
      "accessLevel": "limited",
      "updatedBy": "507f1f77bcf86cd799439012",
      "updatedAt": "2024-01-15T10:30:00.000Z"
    }
  }
}
```

### Deactivate Super Employee
**POST** `/admin/super-employees/deactivate`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body:**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "reason": "Policy violation"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Super employee deactivated successfully"
}
```

### Get Super Employee Statistics
**GET** `/admin/super-employees/statistics`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "summary": {
      "total": 50,
      "pending": 5,
      "approved": 40,
      "rejected": 5
    },
    "departmentDistribution": [
      {
        "_id": "operations",
        "count": 15
      },
      {
        "_id": "support",
        "count": 12
      },
      {
        "_id": "sales",
        "count": 10
      },
      {
        "_id": "marketing",
        "count": 8
      },
      {
        "_id": "technical",
        "count": 5
      }
    ],
    "approvalStatusDistribution": [
      {
        "_id": "approved",
        "count": 40
      },
      {
        "_id": "pending",
        "count": 5
      },
      {
        "_id": "rejected",
        "count": 5
      }
    ]
  }
}
```

---

## 🗺️ Super Employee Area Management

### Assign Area to Super Employee
**POST** `/admin/super-employees/assign-area`

Assign a geographical area to a super employee for better coverage and management.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body:**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "areaId": "MH_MUM_001",
  "areaName": "Mumbai Central",
  "areaType": "city",
  "areaCode": ["MUM_001","723145"],
  "notes": "Primary coverage area for Mumbai Central region"
}
```

**Area Types:**
- `state` - State level assignment
- `city` - City level assignment
- `district` - District level assignment
- `pincode` - Pincode level assignment
- `zone` - Custom zone assignment

**Response:**
```json
{
  "success": true,
  "message": "Area assigned successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "role": "super_employee",
    "superEmployeeDetails": {
      "assignedAreas": [
        {
          "areaId": "MH_MUM_001",
          "areaName": "Mumbai Central",
          "areaType": "city",
          "areaCode": "MUM_001",
          "assignedBy": {
            "_id": "507f1f77bcf86cd799439012",
            "name": "Admin User",
            "email": "admin@company.com"
          },
          "assignedAt": "2024-01-15T10:30:00.000Z",
          "isActive": true,
          "notes": "Primary coverage area for Mumbai Central region"
        }
      ]
    }
  }
}
```

### Remove Area from Super Employee
**POST** `/admin/super-employees/remove-area`

Remove an assigned area from a super employee.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body:**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "areaId": "MH_MUM_001"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Area removed successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "superEmployeeDetails": {
      "assignedAreas": []
    }
  }
}
```

### Update Area Permissions
**POST** `/admin/super-employees/area-permissions`

Update area management permissions for a super employee.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Request Body:**
```json
{
  "superEmployeeId": "507f1f77bcf86cd799439011",
  "areaPermissions": {
    "canAssignAreas": false,
    "canViewAllAreas": true,
    "canManageAreaVendors": true,
    "canManageAreaCustomers": true
  }
}
```

**Area Permission Options:**
- `canAssignAreas` - Can assign areas to other employees
- `canViewAllAreas` - Can view all areas (not just assigned ones)
- `canManageAreaVendors` - Can manage vendors in assigned areas
- `canManageAreaCustomers` - Can manage customers in assigned areas

**Response:**
```json
{
  "success": true,
  "message": "Area permissions updated successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john.doe@company.com",
    "superEmployeeDetails": {
      "areaPermissions": {
        "canAssignAreas": false,
        "canViewAllAreas": true,
        "canManageAreaVendors": true,
        "canManageAreaCustomers": true
      }
    }
  }
}
```

### Get Super Employees by Area
**GET** `/admin/super-employees/by-area?areaType=city&areaCode=MUM_001&page=1&limit=10`

Get all super employees assigned to a specific area.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Query Parameters:**
- `areaType` (required): Type of area (state, city, district, pincode, zone)
- `areaCode` (required): Area code
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com",
      "role": "super_employee",
      "superEmployeeDetails": {
        "department": "operations",
        "designation": "Operations Manager",
        "assignedAreas": [
          {
            "areaId": "MH_MUM_001",
            "areaName": "Mumbai Central",
            "areaType": "city",
            "areaCode": "MUM_001",
            "isActive": true
          }
        ]
      }
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 1,
    "totalItems": 1,
    "itemsPerPage": 10
  }
}
```

### Get Area Assignment Statistics
**GET** `/admin/super-employees/area-statistics`

Get comprehensive statistics about area assignments.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "areaDistribution": [
      {
        "_id": {
          "areaType": "city",
          "areaCode": "MUM_001",
          "areaName": "Mumbai Central"
        },
        "employeeCount": 3,
        "employees": [
          { "name": "John Doe", "email": "john.doe@company.com" },
          { "name": "Jane Smith", "email": "jane.smith@company.com" }
        ]
      }
    ],
    "topEmployees": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "name": "John Doe",
        "email": "john.doe@company.com",
        "department": "operations",
        "areaCount": 5
      }
    ],
    "areaTypeDistribution": [
      { "_id": "city", "count": 15 },
      { "_id": "district", "count": 8 },
      { "_id": "pincode", "count": 25 }
    ]
  }
}
```

### Get Super Employee's Assigned Areas
**GET** `/admin/super-employees/507f1f77bcf86cd799439011/areas`

Get all areas assigned to a specific super employee.

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "superEmployee": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "assignedAreas": [
      {
        "areaId": "MH_MUM_001",
        "areaName": "Mumbai Central",
        "areaType": "city",
        "areaCode": "MUM_001",
        "assignedBy": {
          "_id": "507f1f77bcf86cd799439012",
          "name": "Admin User",
          "email": "admin@company.com"
        },
        "assignedAt": "2024-01-15T10:30:00.000Z",
        "isActive": true,
        "notes": "Primary coverage area"
      }
    ],
    "areaPermissions": {
      "canAssignAreas": false,
      "canViewAllAreas": true,
      "canManageAreaVendors": true,
      "canManageAreaCustomers": true
    }
  }
}
```

---

## 👥 Super Employee Employee Management

### Create Employee
**POST** `/auth/super-employee/create-employee`

Super employees can create regular employees who require super employee approval to login.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Request Body:**
```json
{
  "name": "Jane Smith",
  "email": "jane.smith@company.com",
  "password": "SecurePass123!",
  "phone": "9876543211",
  "employeeId": "EMP002",
  "department": "support",
  "designation": "Support Executive",
  "employeeRole": "senior",
  "reportingManager": "507f1f77bcf86cd799439011",
  "permissions": ["dashboard", "vendors"],
  "accessLevel": "limited"
}
```

**Required Fields:**
- `name` (string): Full name of the employee
- `email` (string): Company email address
- `password` (string): Strong password (same requirements as super employee)
- `phone` (string): 10-digit phone number
- `employeeId` (string): Unique employee ID
- `department` (string): Department from enum
- `designation` (string): Job designation
- `employeeRole` (string): Employee role level from enum
- `reportingManager` (string): ObjectId of reporting manager (super employee or admin)

**Optional Fields:**
- `permissions` (array): Array of permission strings
- `accessLevel` (string): Access level (full/limited/readonly)

**Response:**
```json
{
  "success": true,
  "message": "Employee created successfully. Awaiting admin approval.",
  "data": {
    "employee": {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "email": "jane.smith@company.com",
      "phone": "9876543211",
      "role": "employee",
      "isActive": false,
      "employeeDetails": {
        "employeeId": "EMP002",
        "department": "support",
        "designation": "Support Executive",
        "employeeRole": "senior",
        "reportingManager": {
          "_id": "507f1f77bcf86cd799439011",
          "name": "John Doe",
          "email": "john.doe@company.com",
          "role": "super_employee"
        },
        "createdBy": {
          "_id": "507f1f77bcf86cd799439010",
          "name": "Super Employee",
          "email": "super@company.com"
        },
        "permissions": ["dashboard", "vendors"],
        "accessLevel": "limited",
        "approvalStatus": "pending",
        "assignedAreas": [],
        "areaPermissions": {
          "canAssignAreas": false,
          "canViewAllAreas": false,
          "canManageAreaVendors": true,
          "canManageAreaCustomers": true
        }
      },
      "createdAt": "2024-01-15T10:30:00.000Z"
    }
  }
}
```

### Assign Area to Employee
**POST** `/admin/super-employee/assign-area-to-employee`

Super employees can assign geographical areas to approved employees.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Request Body:**
```json
{
  "employeeId": "507f1f77bcf86cd799439012",
  "areaId": "DL_ND_003",
  "areaName": "New Delhi East",
  "areaType": "city",
  "areaCode": ["MUM_001","723145"],
  "notes": "Covers East Delhi zone including Laxmi Nagar and Preet Vihar"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Area assigned to employee successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Jane Smith",
    "email": "jane.smith@company.com",
    "role": "employee",
    "employeeDetails": {
      "assignedAreas": [
        {
          "areaId": "DL_ND_003",
          "areaName": "New Delhi East",
          "areaType": "city",
          "areaCode": "NDL_003",
          "assignedBy": {
            "_id": "507f1f77bcf86cd799439010",
            "name": "Super Employee",
            "email": "super@company.com"
          },
          "assignedAt": "2024-01-15T10:30:00.000Z",
          "isActive": true,
          "notes": "Covers East Delhi zone including Laxmi Nagar and Preet Vihar"
        }
      ]
    }
  }
}
```

### Remove Area from Employee
**POST** `/admin/super-employee/remove-area-from-employee`

Remove an assigned area from an employee.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Request Body:**
```json
{
  "employeeId": "507f1f77bcf86cd799439012",
  "areaId": "DL_ND_003"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Area removed from employee successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Jane Smith",
    "email": "jane.smith@company.com",
    "employeeDetails": {
      "assignedAreas": []
    }
  }
}
```

### Get Employees by Area
**GET** `/admin/super-employee/employees-by-area?areaType=city&areaCode=NDL_003&page=1&limit=10`

Get all employees assigned to a specific area.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Query Parameters:**
- `areaType` (required): Type of area (state, city, district, pincode, zone)
- `areaCode` (required): Area code
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "email": "jane.smith@company.com",
      "role": "employee",
      "employeeDetails": {
        "department": "support",
        "designation": "Support Executive",
        "assignedAreas": [
          {
            "areaId": "DL_ND_003",
            "areaName": "New Delhi East",
            "areaType": "city",
            "areaCode": "NDL_003",
            "isActive": true
          }
        ]
      }
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 1,
    "totalItems": 1,
    "itemsPerPage": 10
  }
}
```

### Get Employee's Assigned Areas
**GET** `/admin/super-employee/employee/507f1f77bcf86cd799439012/areas`

Get all areas assigned to a specific employee.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "employee": {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "email": "jane.smith@company.com"
    },
    "assignedAreas": [
      {
        "areaId": "DL_ND_003",
        "areaName": "New Delhi East",
        "areaType": "city",
        "areaCode": "NDL_003",
        "assignedBy": {
          "_id": "507f1f77bcf86cd799439010",
          "name": "Super Employee",
          "email": "super@company.com"
        },
        "assignedAt": "2024-01-15T10:30:00.000Z",
        "isActive": true,
        "notes": "Covers East Delhi zone"
      }
    ],
    "areaPermissions": {
      "canAssignAreas": false,
      "canViewAllAreas": false,
      "canManageAreaVendors": true,
      "canManageAreaCustomers": true
    }
  }
}
```

---

## ✅ Super Employee Employee Approval Management

### Approve or Reject Employee
**POST** `/admin/super-employee/approve-employee`

Super employees can approve or reject regular employees created by other super employees.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Request Body:**
```json
{
  "employeeId": "507f1f77bcf86cd799439012",
  "status": "approved",
  "adminNotes": "Employee profile looks good, approved for operations role"
}
```

**For Rejection:**
```json
{
  "employeeId": "507f1f77bcf86cd799439012",
  "status": "rejected",
  "adminNotes": "Incomplete documentation provided",
  "rejectionReason": "Missing required documents and references"
}
```

**Required Fields:**
- `employeeId` (string): ObjectId of the employee
- `status` (string): Either "approved" or "rejected"
- `rejectionReason` (string): Required if status is "rejected"

**Optional Fields:**
- `adminNotes` (string): Additional notes from super employee

**Response:**
```json
{
  "success": true,
  "message": "Employee approved successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Jane Smith",
    "email": "jane.smith@company.com",
    "role": "employee",
    "isActive": true,
    "employeeDetails": {
      "employeeId": "EMP002",
      "department": "support",
      "designation": "Support Executive",
      "approvalStatus": "approved",
      "approvedBy": {
        "_id": "507f1f77bcf86cd799439010",
        "name": "Super Employee",
        "email": "super@company.com"
      },
      "approvedAt": "2024-01-15T10:30:00.000Z",
      "adminNotes": "Employee profile looks good, approved for operations role"
    }
  }
}
```

### Get Pending Employees
**GET** `/admin/super-employee/pending-employees?page=1&limit=10&department=all`

Get all employees waiting for approval.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `department` (optional): Filter by department (default: all)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "email": "jane.smith@company.com",
      "role": "employee",
      "employeeDetails": {
        "employeeId": "EMP002",
        "department": "support",
        "designation": "Support Executive",
        "approvalStatus": "pending",
        "reportingManager": {
          "_id": "507f1f77bcf86cd799439011",
          "name": "John Doe",
          "email": "john.doe@company.com",
          "role": "super_employee"
        },
        "createdBy": {
          "_id": "507f1f77bcf86cd799439010",
          "name": "Super Employee",
          "email": "super@company.com"
        }
      },
      "createdAt": "2024-01-15T10:30:00.000Z"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 1,
    "totalItems": 1,
    "itemsPerPage": 10
  }
}
```

### Get All Employees
**GET** `/admin/super-employee/employees?page=1&limit=10&status=all&department=all`

Get all employees with filtering options.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `status` (optional): Filter by approval status (pending/approved/rejected/all)
- `department` (optional): Filter by department (default: all)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "email": "jane.smith@company.com",
      "role": "employee",
      "employeeDetails": {
        "employeeId": "EMP002",
        "department": "support",
        "designation": "Support Executive",
        "approvalStatus": "approved",
        "approvedBy": {
          "_id": "507f1f77bcf86cd799439010",
          "name": "Super Employee",
          "email": "super@company.com"
        },
        "approvedAt": "2024-01-15T10:30:00.000Z"
      }
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 1,
    "totalItems": 1,
    "itemsPerPage": 10
  }
}
```

### Get Employee Details
**GET** `/admin/super-employee/employee/507f1f77bcf86cd799439012`

Get detailed information about a specific employee.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Jane Smith",
    "email": "jane.smith@company.com",
    "phone": "9876543211",
    "role": "employee",
    "isActive": true,
    "employeeDetails": {
      "employeeId": "EMP002",
      "department": "support",
      "designation": "Support Executive",
      "reportingManager": {
        "_id": "507f1f77bcf86cd799439011",
        "name": "John Doe",
        "email": "john.doe@company.com",
        "role": "super_employee"
      },
      "createdBy": {
        "_id": "507f1f77bcf86cd799439010",
        "name": "Super Employee",
        "email": "super@company.com"
      },
      "approvedBy": {
        "_id": "507f1f77bcf86cd799439010",
        "name": "Super Employee",
        "email": "super@company.com"
      },
      "approvedAt": "2024-01-15T10:30:00.000Z",
      "permissions": ["dashboard", "vendors"],
      "accessLevel": "limited",
      "approvalStatus": "approved",
      "assignedAreas": [
        {
          "areaId": "DL_ND_003",
          "areaName": "New Delhi East",
          "areaType": "city",
          "areaCode": "NDL_003",
          "assignedBy": {
            "_id": "507f1f77bcf86cd799439010",
            "name": "Super Employee",
            "email": "super@company.com"
          },
          "assignedAt": "2024-01-15T10:30:00.000Z",
          "isActive": true
        }
      ]
    }
  }
}
```

### Get Employee Statistics
**GET** `/admin/super-employee/employee-statistics`

Get comprehensive statistics about employees.

**Headers:**
```
Authorization: Bearer <super-employee-jwt-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalEmployees": 25,
    "pendingEmployees": 3,
    "approvedEmployees": 20,
    "rejectedEmployees": 2,
    "departmentDistribution": [
      { "_id": "support", "count": 8 },
      { "_id": "operations", "count": 7 },
      { "_id": "sales", "count": 5 },
      { "_id": "marketing", "count": 3 },
      { "_id": "technical", "count": 2 }
    ],
    "approvalDistribution": [
      { "_id": "approved", "count": 20 },
      { "_id": "pending", "count": 3 },
      { "_id": "rejected", "count": 2 }
    ]
  }
}
```

---

## 📊 Super Employee Workflow

### Registration to Activation Process

1. **Super Employee Registration**
   - Employee submits registration form
   - Account created with `approvalStatus: "pending"`
   - Account remains `isActive: false`

2. **Admin Review**
   - Admin receives notification of new request
   - Admin reviews employee details in admin panel
   - Admin can approve or reject with notes

3. **Approval Process**
   - **If Approved**: Account becomes active, login enabled
   - **If Rejected**: Account remains inactive with rejection reason

4. **Permission Management**
   - Admin can modify permissions after approval
   - Admin can change access levels
   - Admin can deactivate accounts when needed

### Login Status Messages

- **Pending Approval**: "Account is pending admin approval"
- **Rejected**: "Account has been rejected. Reason: [reason]"
- **Inactive**: "Super employee account is not active"
- **Success**: Full user data with permissions

---

## 🔒 Security Features

### Authentication & Authorization
- **JWT Token**: Secure token-based authentication
- **Role-based Access**: Super employee role with specific permissions
- **Approval Workflow**: Admin approval required for account activation
- **Password Security**: Strong password requirements with bcrypt hashing

### Permission System
- **Granular Permissions**: Specific access to different modules
- **Access Levels**: Full, limited, or readonly access
- **Admin Control**: Admins can modify permissions anytime
- **Audit Trail**: Complete history of approvals and changes

### Data Validation
- **Input Validation**: Comprehensive validation using Joi
- **Unique Constraints**: Email, phone, and employee ID must be unique
- **Format Validation**: Phone numbers, emails, and ObjectIds validated
- **Required Fields**: All mandatory fields properly validated

---

## ⚠️ Error Responses

### Validation Error
```json
{
  "success": false,
  "message": "Validation error",
  "errors": [
    {
      "field": "email",
      "message": "Email must be a valid email address"
    }
  ]
}
```

### Authentication Error
```json
{
  "success": false,
  "message": "Access token required"
}
```

### Authorization Error
```json
{
  "success": false,
  "message": "Access denied. Admin role required."
}
```

### Not Found Error
```json
{
  "success": false,
  "message": "Super employee not found"
}
```

### Duplicate Error
```json
{
  "success": false,
  "message": "User with this email, phone, or employee ID already exists"
}
```

### Server Error
```json
{
  "success": false,
  "message": "Internal server error"
}
```

---

## 🧪 Testing Examples

### Test Environment Setup
```bash
# Base URL
http://localhost:3000/api

# Test super employee credentials
{
  "email": "test.employee@company.com",
  "password": "TestPass123!"
}
```

### Sample Test Data
```json
{
  "superEmployee": {
    "name": "Test Employee",
    "email": "test.employee@company.com",
    "password": "TestPass123!",
    "phone": "9876543210",
    "employeeId": "TEST001",
    "department": "operations",
    "designation": "Test Manager"
  },
  "admin": {
    "email": "admin@company.com",
    "password": "AdminPass123!"
  }
}
```

### cURL Examples

#### Super Employee Signup
```bash
curl -X POST http://localhost:3000/api/auth/super-employee-signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Employee",
    "email": "test.employee@company.com",
    "password": "TestPass123!",
    "phone": "9876543210",
    "employeeId": "TEST001",
    "department": "operations",
    "designation": "Test Manager"
  }'
```

#### Super Employee Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test.employee@company.com",
    "password": "TestPass123!"
  }'
```

#### Admin Approve Super Employee
```bash
curl -X POST http://localhost:3000/api/admin/super-employees/approve \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <admin-token>" \
  -d '{
    "superEmployeeId": "507f1f77bcf86cd799439011",
    "status": "approved",
    "adminNotes": "Test approval"
  }'
```

---

## 📞 Support

For technical support or questions:
- Email: admin@company.com
- Phone: +91-9876543210
- Priority support available 24/7

---

*Last updated: January 2024*
*Version: 1.0*
